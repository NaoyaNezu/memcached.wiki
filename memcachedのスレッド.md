Welcome to the memcached wiki!

# gdbによるスレッドの探索
memcachedのスレッドがどのように生成され，どう動いているかをgdbでプログラムの動作を追いながら調査した．　　　
コマンドは以下のものである．
```
$ gdb memcached
```
とりあえずmain関数の先頭にbreak pointを設置し、動作しているスレッドを調べてみる。  
稼働しているスレッドを調べるには`i threads`コマンドを使用する。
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
____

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
接続依頼があったらこれらのスレッドが稼働して,thread_libevent_processを呼び出している様子．  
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

____

その後も実行を続けていくと以下の４つの関数呼び出しで新たに4つスレッドが生成されているのが確認できた。

```
start_assoc_maintenance_thread()
start_item_crawler_thread()
start_lru_maintainer_thread(storage)
start_slab_maintenance_thread()
```

調べてみると恐らく，ハッシュリストの精査，exptime切れのitemの探索、参照頻度によってLRUリストを整頓、slabの調整を行うためのバックグランドプロセスであると思われる．

# スレッドの種類

スレッド　| 役割
------|------
main thread | コマンドの受け取りなど，memcachedのメインとなる処理を行うスレッド
worker thread | 並列処理を実現するためのスレッド．イベントループ内の処理を分散して行う（デフォルトは４スレッド）
logger thread | memcached実行時のログを残しておくためのスレッド
assoc_maintenance thread | ハッシュリストを定期的に精査するスレッド
item_crawler thread | 定期的に全itemを走査し，exptimeの切れたitemを削除するスレッド？
lru_maintainer thread ｜ LRUリスト内のitemを参照頻度によって，HOT，WARM，COLDに状態分けし，リストが大きくなった際には参照頻度の低いitemを削除するスレッド
slab_maintenance thread | slabを定期的に精査するスレッド？
