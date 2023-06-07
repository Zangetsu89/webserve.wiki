## Summary

Chunked transfer encoding is a [streaming](https://en.wikipedia.org/wiki/Stream_(computing)) data transfer mechanism available in [Hypertext Transfer Protocol](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) (HTTP) version 1.1

Each chunk is preceded by its size in bytes. The transmission ends when a zero-length chunk is received. The chunked keyword in the [Transfer-Encoding](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields#transfer-encoding-response-header) header is used to indicate chunked transfer.

If data is transferred without "chanked transfer encoding", "Content-Length header" contains the size of data. 

[-> Chunked transfer-coding](https://www.ibm.com/docs/en/cics-ts/5.1?topic=concepts-chunked-transfer-coding)

[-> Chunked transfer encoding (Wiki)](https://en.wikipedia.org/wiki/Chunked_transfer_encoding)