ProxySQL是多线程的daemon，每个模块使用一个或多个线程去执行，这在[ProxySQL的线程](./ProxySQL-Threads)中已经说明过了。  
其中最关键的线程是[MySQL Threads](./ProxySQL-Threads#mysql-workers)。尽管这关键的部分很少出现问题，但过去还是发生了少量的意料之外的bug。

基于此，在ProxySQL 1.4.4中引入了一个watchdog(中国人俗称看门狗)，用来监控[MySQL Threads](./ProxySQL-Threads#mysql-workers)以及[MySQL Auxiliary Threads](./ProxySQL-Threads#mysql-auxiliary-threads)(如果启用了该线程的话)。如果watchdog探测到这些线程不再心跳，watchdog将假定它们已被阻塞，于是自动做出断言(assert,译注：编程时经常会做出一些假设，断言就是捕捉这些假设的，可将其看作是异常处理的一种高级方式)，发出一次core dump，并自动从父进程重启这些故障线程。

默认情况下，Watchdog功能是开启的。因为每个线程的阻塞时长都不应该超过`mysql-poll_timeout`指定的毫秒数(默认值为2000)，watchdog每隔`mysql-poll_timeout`+1000毫秒(默认3秒，2000ms+1000ms)检查一次心跳状况：如果丢失了`restart_on_missing_heartbeats`心跳，watchdog将触发一次断言(译注：watchdog会发送`SIGABRT`信号)。

`restart_on_missing_heartbeats`只允许配置在配置文件的全局段落中(global section)，默认值为10。如果将其设置为0，watchdog仍会执行检查并生成完整的error log，但不会进行断言，也不会重启ProxySQL。


### 注意proxysql和gdb

watchdog模块设计的非常简单，它不使用锁，所以它永远不会被阻塞。尽管如此，watchdog模块还是有它自己的心跳，因此能够探测出ProxySQL是否是故意阻塞的，例如在`gdb`中发送了`SIGSTOP`或`SIGINT`信号：若如此，将不会触发断言。