## In brief

The data transmission is done through a connection (we can say this connection as "Input/output(IO)", and also as "socket"). 
If one connection is blocked and the program has to wait for it, that makes a delay.
The "non blocking IO" doesn't wait for the data transmission, it manages several data transmissions parallelly and does the job concurrently. When the "non blocking IO" program find an access, a new connection (socket) will be made and this new socket continues to accept the data. The main program keeps watching every sockets and when the data transmission is done, the program works with that data and makes new socket to send requested data if necessary.

[-> How does non-blocking IO work under the hood?](https://medium.com/ing-blog/how-does-non-blocking-io-work-under-the-hood-6299d2953c74)

[-> Concurrency vs Parallelism](https://freecontent.manning.com/concurrency-vs-parallelism/)
