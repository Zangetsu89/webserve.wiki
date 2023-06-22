## Why kqueue? 

We can handle multiple accesses parallelly by using multiple processes (or threads), but it costs resources and sometimes makes the program slow.  
On the other hand, with built-in kernel functions that can be used to perform non-blocking I/O: such as "epoll(only linux)" and "kqueue", we can handle multiple accesses parallelly without making any other processes and threads.  
 "epoll" (or kqueue) lets each socket keep running and doesn't wait for the return from "read", "write" functions.  
  
[-> Non-Blocking Vs Blocking I/O — [Notes]](https://tarunjain07.medium.com/non-blocking-vs-blocking-i-o-notes-904559ae5b9e#1994)
## Why "fcntl"??  
But about the "write" function in mac, it's not set as non-blocking even we can set a file descriptor as non-blocking when we open it.  
It means we have to use "fcntl" before using "write", it can set the fd as non-blocking for "write" function.  
  
  
[-> Blocking and Non-Blocking I/0 Tutorial](https://www.linuxtoday.com/blog/blocking-and-non-blocking-i-0/)  
  
  
## References (thanks Colina!)
[-> Handling TCP Connections with Kqueue Event Notification](http://eradman.com/posts/kqueue-tcp.html)

[-> Kernel Queue: The Complete Guide On The Most Essential Technology For High-Performance I/O](https://habr.com/en/articles/600123/)  
  
[-> A TCP server with kqueue](https://dev.to/frevib/a-tcp-server-with-kqueue-527)  
  
[-> Scheduling Timers on OS X with Rust and Kqueue](https://nitschinger.at/Scheduling-Timers-on-OS-X-with-Rust-and-Kqueue/)


## struct kevent
```
struct kevent {
            uintptr_t ident;        /* identifier for this event */
            uint32_t  filter;       /* filter for event */
            uint32_t  flags;        /* action flags for kqueue */
            uint32_t  fflags;       /* filter flag value */
            int64_t   data;         /* filter data value */
            void     *udata;        /* opaque user data identifier */
};
```
  
