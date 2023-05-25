## Summary

IO Multiplexing : The solution is to use a kernel mechanism for polling over a set of file descriptors.
There are 3 options you can use in Linux:

* select(2)
* poll(2)
* epoll

[-> LINUX – IO MULTIPLEXING – SELECT VS POLL VS EPOLL](https://devarea.com/linux-io-multiplexing-select-vs-poll-vs-epoll/#.ZG8U2-xBxqc)

[-> kqueue(2)](https://man.freebsd.org/cgi/man.cgi?query=kqueue&sektion=2)


***


Why epoll (kqueue for mac)?   -----> Because epoll (kqueue) is fast!

[-> select vs. poll vs. epoll](https://www.hackingnote.com/en/versus/select-vs-poll-vs-epoll/)