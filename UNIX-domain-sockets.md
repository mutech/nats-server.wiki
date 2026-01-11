## What UNIX domain sockets are

UNIX domain sockets (UDS) are files that, when opened, provide a bidirectional IO stream (connection) between the process that created the socket (service) and the connecting process (client). The stream can be used like a TCP connection. Additionally, pipes also provide peer credentials (user, group and process ID on Linux) and allow the connected processes to exchange file descriptors.

A UDS can be protected by file permissions to limit which processes can connect to the service.

Connections are private, unprivileged processes cannot observe the traffic. The connection itself does not grant the peers any special privileges, but through the exchange of file descriptors, several controlled privilege escalation methods are available.

UDS are generally faster than local TCP connections. I said generally, because when the CPU is under heavy load, local TCP seems to perform better.

## How to use UDS with NATS

You would need to build this fork. I'm not making releases until I know if there is interest by upstream to merge these changes.

- TODO: document how to build, configure and run NATS with UDS
- TODO: verify which client APIs support UDS via URLs already (if any), document, ...

## When to use UDS, TCP or InProcess connections in NATS

The hard criteria are where the client is located:
- InProcess is only available if the client is running in the NATS server itself.
- UDS is only available if the client is running on the same host as the server and when the UDS' file permissions grant access to the client. It's not a standard NATS feature.
- TCP works everywhere

### Operational aspects:
- UDS provides secure information channels (no TLS needed)
- bridges the UNIX security boundaries (availability of UID/GID/PID) to NATS, no need for custom authentication (user/password, JWT, NKEY, TLS certificates). That means you don't need to provision credentials to users or services connecting via UDS.

### Performance:
- UDS is faster then even InProcess connections (in my benches), at least if there is some CPU capacity left. InProcess and TCP scale better under heavy load (though as soon as a server is under such heavy load, you would have to do something about it). A single client flooding the server with messages is about twice as fast and 3-4 times faster than TCP. Between 3-4 clients doing the same, InProcess catches up with UDS. TCP catches up at about 50 concurrent flooding clients. 

  Total ops/s:

  | Clients | TCP   | UDS   | InProc |
  |---------|-------|-------|--------|
  | 1       | 309K  | 1.15M | 632K   |
  | 10      | 2.05M | 3.47M | 6.11M  |
  | 15      | 2.63M | 3.67M | 7.43M  |
  | 20      | 2.98M | 3.79M | 6.90M  |
  | 25      | 3.18M | 3.83M | 6.74M  |
  | 50      | 4.10M | 3.93M | 6.87M  |
  | 100     | 5.72M | 3.97M | 7.10M  |

  Per client ops/s:

  | Clients | TCP  | UDS   | InProc |
  |---------|------|-------|--------|
  | 1       | 309K | 1.15M | 632K   |
  | 10      | 205K | 347K  | 611K   |
  | 15      | 175K | 245K  | 495K   |
  | 20      | 149K | 189K  | 345K   |
  | 25      | 127K | 153K  | 270K   |
  | 50      | 82K  | 79K   | 137K   |
  | 100     | 57K  | 40K   | 71K    |

Running 1 client, I see ~30% CPU usage on my i7/16 cores. 4 clients almost saturate the CPU (this is where InProcess and UDS are about even).

This bench used pings. Another bench with pubs is slower but the relative performance characteristics are mostly the same. However, this is not a representative usage scenario. I'm not sure if these numbers are actually meaningful.

InProcess does not use system pipes and instead does everything in user space (except for locking). I expected this to be faster than the many kernel/user space switches involved in UDS.

Local TCP is naturally slower, because data has to traverse the network stack. However, it benefits from massive optimizations under heavy load.
