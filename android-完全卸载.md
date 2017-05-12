          参考博客http://www.cnblogs.com/zealotrouge/p/3157126.html，上实现的一个文件完全卸载功能。
    主要是里利用Android自API1就有的一个类FileObserver，这个类用于监听某个文件的变化状态，
　　昨天的技术方案有一个硬伤，就是每1s就需要轮询目录是否存在，对资源消耗较大，第二版将会解决这一问题。思路是今天想到了一个Android自API1就有的一个类FileObserver，这个类用于监听某个文件的变化状态，如果是目录，这个类还可以监听其子目录及子目录文件的变化状态，通过阅读FileObserver源码，发现其实现利用了Linux内核中一个重要的机制inotify，它是一个内核用于通知用户空间程序文件系统变化的机制，详情可参考http://en.wikipedia.org/wiki/Inotify，里面对inotify有比较详细的说明。

　　使用inotify的好处就在于不需要每1s的轮询，这样就不会无谓地消耗系统资源，使用inotify时会用read()方法阻塞进程，直到收到IN_DELETE通知，此时进程重新被唤醒，执行反馈处理流程。

　　由于Activity代码和Android.mk文件和第一版并无实质性区别，这里就不贴代码了，直接贴出C端进程的实现代码吧。



 
