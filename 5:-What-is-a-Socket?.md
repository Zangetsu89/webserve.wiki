<br/>

# How to make a Server with sockets
The steps involved in establishing a socket on the server side are as follows −

* Create a socket with the socket() system call.

* Bind the socket to an address using the bind() system call. For a server socket on the Internet, an address consists of a port number on the host machine.

* Listen for connections with the listen() system call.

* Accept a connection with the accept() system call. This call typically blocks the connection until a client connects with the server.

* Send and receive data using the read() and write() system calls.


[-> Unix Socket - Client Server Model](https://www.tutorialspoint.com/unix_sockets/client_server_model.htm)


 <br/> <br/>

## Various structures used in Unix Socket Programming

### Tips on Socket Structures
Socket address structures are an integral part of every network program. We allocate them, fill them in, and pass pointers to them to various socket functions. Sometimes we pass a pointer to one of these structures to a socket function and it fills in the contents.

We always pass these structures by reference (i.e., we pass a pointer to the structure, not the structure itself), and we always pass the size of the structure as another argument.

When a socket function fills in a structure, the length is also passed by reference, so that its value can be updated by the function. We call these value-result arguments.

Always, set the structure variables to NULL (i.e., '\0') by using memset() for bzero() functions, otherwise it may get unexpected junk values in your structure.

[-> Unix Socket - Structures](https://www.tutorialspoint.com/unix_sockets/socket_structures.htm)

```
struct sockaddr {　　
　　　　unsigned short   sa_family;　　
　　　　char             sa_data[14];　　　
};
```
```
struct sockaddr_in {
　　　　short int            sin_family;
　　　　unsigned short int   sin_port;
　　　　struct in_addr       sin_addr;
　　　　unsigned char        sin_zero[8];
};
```
```
struct in_addr {
　　　　unsigned long s_addr;
};
```
```
struct hostent {
　　　　char　　　　*h_name; 
　　　　char　　　　**h_aliases; 
　　　　int　　　　h_addrtype;  
　　　　int　　　　h_length;    
　　　　char　　　　**h_addr_list
	
　　　　#define h_addr  h_addr_list[0]
};
```
```
struct servent {
　　　　char  *s_name; 
　　　　char  **s_aliases; 
　　　　int   s_port;  
　　　　char  *s_proto;
};
```

<br/>

For example, `accept` function is as below

```
int accept(int sockfd, struct sockaddr *restrict addr,socklen_t *restrict addrlen);
```

<br/>

## sockaddr? sockaddr_in?

**sockaddr** -> Describes a socket address.
<br/>

**sockaddr_in** ->  Describes  an  IPv4  Internet  domain  socket  address.  
The sin_port and sin_addr members are stored in network byte order.


[-> 3 types of sockaddr](https://manpages.ubuntu.com/manpages/lunar/man3/sockaddr.3type.html)


<br/>

## socket.h

```
/* Supported address families. */
#define AF_UNSPEC	0
#define AF_UNIX		1	/* Unix domain sockets 		*/
#define AF_INET		2	/* Internet IP Protocol 	*/
#define AF_AX25		3	/* Amateur Radio AX.25 		*/
#define AF_IPX		4	/* Novell IPX 			*/
#define AF_APPLETALK	5	/* Appletalk DDP 		*/
#define	AF_NETROM	6	/* Amateur radio NetROM 	*/
#define AF_BRIDGE	7	/* Multiprotocol bridge 	*/
#define AF_AAL5		8	/* Reserved for Werner's ATM 	*/
#define AF_X25		9	/* Reserved for X.25 project 	*/
#define AF_INET6	10	/* IP version 6			*/
#define AF_MAX		12	/* For now.. */
```

[-> socket.h](https://students.mimuw.edu.pl/SO/Linux/Kod/include/linux/socket.h.html)