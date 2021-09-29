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

実際に何が行われているかを調べるために、memcached_threads_init()関数内の処理を詳しく見ていく。  
ちなみにmemcached_threads_init()はthread.c内で定義されている。

