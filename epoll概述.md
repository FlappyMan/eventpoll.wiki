#epoll是什么？
linux提供的一种多路I/O复用技术，所谓I/O复用，这里可以理解成多路网络I/O复用一个线程，APUE上已经分析过select/poll都是同步I/O网络模型，epoll也一样，它也是一个同步I/O模型