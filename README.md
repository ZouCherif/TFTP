# TFTP — UDP file transfer in C

Educational networking project exploring a TFTP-inspired client/server protocol using POSIX UDP sockets.

## Architecture

| Component | Purpose |
| --- | --- |
| [client.c](client.c) | File upload/download requests, DATA and ACK packet handling |
| [serveur/server.c](serveur/server.c) | Server implementation using threads and file mutexes |
| [serveur/server_select.c](serveur/server_select.c) | Alternative implementation using select for socket readiness |

The implementations explore binary file transfers, block numbering, timeouts, acknowledgements and a custom large-file option.

## Build

On a Unix-like system with a C compiler:

```sh
cc -Wall -o tftp-client client.c
cc -Wall -pthread -o tftp-server serveur/server.c
cc -Wall -o tftp-server-select serveur/server_select.c
```

These commands describe the intended build; they have not been independently tested in this documentation revision.

## Security and protocol limitations

The original code is academic, not a production TFTP implementation. It uses UDP port 69 and a custom option negotiation mechanism. Interoperability with standard TFTP clients is not established.

Before running a server outside an isolated test environment, the implementation needs bounded packet parsing, filename/path restrictions, peer and block validation, safer timeout/retransmission handling and integration tests. TFTP does not provide authentication or encryption.

Do not expose these experimental servers to untrusted networks or run them with elevated privileges.

## Skills demonstrated

C programming, UDP sockets, binary protocol handling, POSIX I/O, synchronization and network programming.
