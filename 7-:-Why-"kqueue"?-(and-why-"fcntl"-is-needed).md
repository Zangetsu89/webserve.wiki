## Why kqueue? 

We can handle multiple accesses parallelly by using multiple processes (or threads), but it costs resources and sometimes makes the program slow.  
On the other hand, with built-in kernel functions that can be used to perform non-blocking I/O: such as "epoll(only linux)" and "kqueue", we can handle multiple accesses parallelly without making any other processes and threads.  
 "epoll" (or kqueue) lets each socket keep running and doesn't wait for the return from "read", "write" functions.  
  
[-> Non-Blocking Vs Blocking I/O — [Notes]](https://tarunjain07.medium.com/non-blocking-vs-blocking-i-o-notes-904559ae5b9e#1994)
## Why "fcntl"??  
But about the "write" function in mac, it's not set as non-blocking even we can set a file descriptor as non-blocking when we open it.  
It means we have to use "fcntl" before using "write", it can set the fd as non-blocking for "write" function.  
  
  
[-> Blocking and Non-Blocking I/0 Tutorial](https://www.linuxtoday.com/blog/blocking-and-non-blocking-i-0/)  
  
