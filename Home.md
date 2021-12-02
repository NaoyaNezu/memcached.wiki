Welcome to the memcached wiki!

# スレッド関連
memcachedのスレッドがどのように生成され，どう動いているかをgdbでプログラムの動作を追いながら調査した．　　　
コマンドは以下のものである．
```
$ gdb memcached
```
とりあえずmain関数の先頭にbreak pointを設置し、動作しているプロセスを調べてみる。  
稼働しているプロセスを調べるには`i threads`コマンドを使用する。
```
(gdb) i threads 
  Id   Target Id                                    Frame 
* 1    Thread 0x7ffff7d47740 (LWP 4592) "memcached" main (argc=1, argv=0x7fffffffe0a8)
    at memcached.c:4491
```
この時点で動作しているのは、メインスレッドの１つのみである。ちなみに、IDの欄に書いてある番号によってスレッドは識別できるらしい。

その後順に実行していくと、logger_init()内（logger.c)でスレッドが一つ生成されたのが確認できた。
```
(gdb) i threads
  Id   Target Id                                    Frame
* 1    Thread 0x7ffff7d47740 (LWP 4660) "memcached" main (argc=<optimized out>,argv=<optimized out>) at memcached.c:5666
  2    Thread 0x7ffff7d46700 (LWP 4670) "memcached" 0x00007ffff7e2a3bf in __GI___clock_nanoslee
p (clock_id=clock_id@entry=0, flags=flags@entry=0, req=req@entry=0x7ffff7d45e70,
    rem=rem@entry=0x0) at ../sysdeps/unix/sysv/linux/clock_nanosleep.c:78
```
 名前から察するに恐らくログを記録しておくためのスレッドだと思われる。

ーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーー

引き続き、main関数内の処理を実行していくと、memcached_threads_init()関数の実行後に新たなスレッドが４つ生成されているのが確認できた。
```
(gdb) i threads 
  Id   Target Id                                    Frame 
* 1    Thread 0x7ffff7d47740 (LWP 4995) "memcached" main (argc=<optimized out>, 
    argv=<optimized out>) at memcached.c:5742
  2    Thread 0x7ffff7d46700 (LWP 4999) "memcached" 0x00007ffff7e2a3bf in __GI___clock_nanosleep (clock_id=clock_id@entry=0, flags=flags@entry=0, req=req@entry=0x7ffff7d45e70, 
    rem=rem@entry=0x0) at ../sysdeps/unix/sysv/linux/clock_nanosleep.c:78
  3    Thread 0x7ffff749b700 (LWP 5024) "memcached" 0x00007ffff7e6c5ce in epoll_wait (epfd=8, 
    events=0x5555555b83e0, maxevents=32, timeout=-1)
    at ../sysdeps/unix/sysv/linux/epoll_wait.c:30
  4    Thread 0x7ffff6c79700 (LWP 5051) "memcached" 0x00007ffff7e6c5ce in epoll_wait (
    epfd=13, events=0x5555555b8f00, maxevents=32, timeout=-1)
    at ../sysdeps/unix/sysv/linux/epoll_wait.c:30
  5    Thread 0x7ffff6457700 (LWP 5082) "memcached" 0x00007ffff7e6c5ce in epoll_wait (
    epfd=18, events=0x5555555b9a20, maxevents=32, timeout=-1)
    at ../sysdeps/unix/sysv/linux/epoll_wait.c:30
  6    Thread 0x7ffff5c35700 (LWP 5083) "memcached" 0x00007ffff7e6c5ce in epoll_wait (
    epfd=23, events=0x5555555ba540, maxevents=32, timeout=-1)
    at ../sysdeps/unix/sysv/linux/epoll_wait.c:30
```

実際に何が行われているかを調べるために、thread.c内で定義されているmemcached_threads_init()関数内の処理を見ていくと、lru_lockやitem_lockなどの初期化処理をまず行っており、その後nthread分（デフォルトは４）のスレッド領域を確保し、それらの初期化を行っている。(各スレッドはLIBEVENT＿THREAD構造体で管理される。)そして最後に、`create_worker()`によってスレッドを実際に生成し走らせている。  
実際にスレッドを呼び出す処理は以下のようなコードである。
```
for (i = 0; i < nthreads; i++) {
        create_worker(worker_libevent, &threads[i]);
    }
```
スレッドは生成された後、同じthread.c内で定義された、worker_libevent()関数の先頭から処理を開始することが読み取れる。

```

/*
 * Worker thread: main event loop
 */
static void *worker_libevent(void *arg) {
    LIBEVENT_THREAD *me = arg;

    /* Any per-thread setup can happen here; memcached_thread_init() will block until
     * all threads have finished initializing.
     */
    me->l = logger_create();
    me->lru_bump_buf = item_lru_bump_buf_create();
    if (me->l == NULL || me->lru_bump_buf == NULL) {
        abort();
    }

    if (settings.drop_privileges) {
        drop_worker_privileges();
    }

    register_thread_initialized();

    //イベントループの処理を開始
    event_base_loop(me->base, 0);

    // same mechanism used to watch for all threads exiting.
    register_thread_initialized();

    event_base_free(me->base);
    return NULL;
}
```

gdbで処理を追いながら実行していくと，新たなlocal hostから接続があったときに，これらのスレッド内でthread_libevent_processという関数が呼び出されて，接続の処理やらなんやらを行っている模様．
接続依頼があったらこれらのスレッドが稼働して,thread_libevent_processを呼び出している様子．（メインスレッドでは接続処理を行っていないかも？）  
thread_libevent_processの呼び出しが行われているのは，thread.c内のsetup_threadで呼び出されたevent_set()っぽい．
```
 event_set(&me->notify_event, me->notify_receive_fd,
              EV_READ | EV_PERSIST, thread_libevent_process, me);
```
event_setは第１引数（me->notify_event)が発生したときに，第４引数の関数（thread_libevent_process)を呼び出すようにセットしておく関数っぽい．

また，set や get などのコマンドをlocalhost側で実行した場合に，これらのスレッドを動かすとlocalhost側で望んだ挙動がされていることからも， これらのスレッドは，多数のアクセスに対して分散処理を行うためのスレッドなのではないかと思われる？  
ちなみにこれらのスレッドの数は、memcached実行時のオプションで`-t`オプションをつけることで変更が可能である。
```
使用例: memcached -t 8
```

ーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーー

その後も実行を続けていくと以下の４つの関数呼び出しで新たに4つスレッドが生成されているのが確認できた。

```
start_assoc_maintenance_thread()
start_item_crawler_thread()
start_lru_maintainer_thread(storage)
start_slab_maintenance_thread()
```

恐らく名前から察するに、上からそれぞれ、ハッシュリスト、item、LRUリスト、slabを精査するためのバックグランドプロセスであると予想できる。

# conn_statesの状態一覧
conn構造体はクライアントとmemcachedのconnectionを管理するための構造体．

conn_listening　：　ソケットが接続を待っている状態  
conn_new_cmd　：　次のコマンドのための接続の準備を行う  
conn_waiting　：　読み取り可能なソケットを待っている状態  
conn_read　：　コマンドラインの読み取り  
conn_parse_command ： input bufferの中身を各コマンドごとにパースする  
conn_write　：　単純なレスポンスを書き出す？  
conn_nread　：　固定されたバイト数の読み取り  
conn_shallow　：　保存せずに不要なバイトをshallowingする．  
・・・

# コマンド実行時の各関数のおおまかな挙動
## drive_machine
conn->stateの状態によって処理を分岐する． SET時の各状態における条件分岐の流れは以下の様になる．  
```
クライアント接続時：conn_listeningの処理　⇛　break;  
SETコマンドリクエスト時：conn_new_command　⇛　conn_waiting　⇛ conn_read ⇛　conn_parse_cmd ⇛　conn_nread　(valueの入力を待って）待機;  
value入力時： conn_nread内のcomplete_nread()の処理を実行；
最後：conn_new_command ⇛ conn_io_queue ⇛ conn_mwrite （TRANSMIT_COMPLETE）⇛ conn_new_cmd ⇛　conn_waiting ⇛　終了
```

value 入力時の動作をもう少し詳しく説明する．
```
conn_read：
１．　if(!IS_UDP(c->transport))の中の処理に入る．　　
２．　res = try_read_network(c)を実行．　　
３． case READ_DATA_RECEIVEDに移動し，conn_set_state(c,conn_parse_cmd)を実行
```

```
conn_parse_cmd：　　　　
１． if(try_read_command(c) == 0 )の中の処理には入らずbreakする．
```
```
conn_nread：　　
１．　 if((((item*)c->item)->it_flags & ITEM_CHUNKED)==0)の中の処理に入る．　　
２．　 if(c->ritem,c->rcurr,tocopy）の処理に入り中の処理を一通り実行．　　
３．　　一旦breakして，またswitch文で conn_nreadの条件に入り， if(c->rlbytes==0) の処理の中に入る  
４． complete_nread(c) を実行．
```
try_read_command(c)とcomplete_nread(c)の中で，itemの割り当てなどの主要な処理が行われている．

## try_read_commnad(c)
try_read_commnadはconn構造体のフィールドの一部で，初期化の際に，try_read_command_udpかtry_read_command_negotiateのどちらかが割り当てられる模様．  
今回はtry_read_command_negotiateが呼び出される場合を考えると，実際にこれらの関数は処理を行っているわけではなく，設定された関数への橋渡しみたいな形で使われている様子．  
今回の場合だと実際に処理が行われるのは，try_read_command_asciiっぽい．　　try_read_command_asciiの中で，process_commandを呼び出し，コマンドに応じた処理を行う．  
簡潔に言うと，try_read_command_asciiの中では，スラブの割り当てや，itemのフリーリストの作成，itemの基本的なメタデータ（nkey，exptime，ndataなど）の登録とkeyの登録［do_item_alloc内］を行っていることがわかった．


　## complete_nread(c)
実際の処理を行っているのは，complete_nread_ascii.  
do_store_item内で，同一nameのitemがあるかと入力されているコマンドによって処理を振り分けている．  
初めてsetする場合には，do_item_linkが呼ばれる．その中のassoc_insertでハッシュテーブルへの登録，item_link_qでLRUリストの登録などを行っている．  
二度目以降にsetが呼ばれる場合などは，replaceコマンドが内部で呼び出されることで，結果的に同一のkeyが重複して登録されないようになっている．

 # append・prepend実行時の挙動．
基本的にはsetと一緒．do_store_item時の挙動がSETとは異なり，old_itが存在する場合の処理に入る．　　  
append時の流れとしては，まず，try_read_command時に，追加分のデータを格納するitem領域を確保しておく．  
そして，do_store_item時に，新たなiteｍ(new_it）を，すでにある同一key名のitem（old_it)と，追加分のデータが入っているitem（it)のvalueデータの合計サイズ分確保し，２つのvalueの中身を結合して格納する．  
つまり，追加分と完成分の２回item領域を確保する処理が行われることになる．  
データ格納後は，古いデータと追加分のデータ領域は，item_removeによって解放される．

# item_crawler_thread の挙動
item_crawler_threadは，一定の間隔で動作する．動作は，while文の先頭から始まり，for分で，crawler[]の中身をチェックしていく．　　
crawlerのサイズはLARGESTID（256)である（LRUリストののHOT,WARM,COLD，TEMPをあわせたものと同じ）．  
itemを保持していないインデックスの場合はcontinueによって，for文の先頭に戻る．　　
保持している場合には，

### メモ
・その他スレッド内の関数の挙動（いつ呼び出されるのか？など）
・それらを踏まえてフォールトインジェクトをするための別スレッドをどのように生成するのか？

・split_slab_page_into_freelistの処理で，確保したスラブ内の全てのデータチャンクにおいて，it->nextを参照させ，全てのitemをリストでつなぎ，slabclass_t->slotsの部分でitemのfree_listの先頭を参照．　全てのitemをつなぐ際は，アドレスの大きいitemのnextフィールドにアドレスの若いitemへのポインタが格納される．（つまりスラブの末尾のitemをslotsの先頭で参照した，後ろ⇛前のfreeリストができあがる）


