(This page is work in progress, I plan to keep working on this when I'm tired of coding, don't judge)

## What UNIX domain sockets are

UNIX domain sockets (UDS) are files that, when opened, provide a bidirectional IO stream (connection) between the process that created the socket (service) and the connecting process (client). The stream can be used like a TCP connection. Additionally, UDS also provide peer credentials (user, group and process ID on Linux) and allow the connected processes to exchange file descriptors.

A UDS can be protected by file permissions to limit which processes can connect to the service.

Connections are private, unprivileged processes cannot observe the traffic. The connection itself does not grant the peers any special privileges (unlike Windows named pipes), but through the exchange of file descriptors, several controlled privilege escalation methods are available.

UDS are generally faster than local TCP connections. I said generally, because when the CPU is under heavy load, local TCP seems to perform better.

## How to use UDS with NATS

You would need to build this fork. I'm not making releases until I know if there is interest by upstream to merge these changes.

- TODO: document how to build, configure and run NATS with UDS
- TODO: verify which client APIs support UDS via URLs already (if any), document, ...

### Example Configuration

See [[UDS permission model]] for an explanation of settings in authorization.

(This config is not tested, just for illustration, still working on it)

```
  # /etc/nats/nats.conf

  uds_path: /var/run/nats/nats.sock

  accounts: {
    SYS: { users: [] }  # system account
    APP: { users: [] }  # application account
  }

  authorization: {
    users: [
      # Rule 1: Deny privileged.> to non-root users not in wheel
      {
        user: "uid!=0,pid:gid:name!=wheel"
        permissions: {
          publish:   { deny: ["privileged.>"] }
          subscribe: { deny: ["privileged.>"] }
        }
      }

      # Rule 2: Allow apps.myapp.> for myapp group members
      {
        user: "pid:gid:name=myapp"
        permissions: {
          publish:   { allow: ["apps.myapp.>"] }
          subscribe: { allow: ["apps.myapp.>"] }
        }
      }

      # Rule 3: Base connectivity for UID with /etc/passwd entry (pw-lookup not empty)
      {
        user: "uid:name!="
        permissions: {
          publish:   { allow: ["public.>"] }
          subscribe: { allow: ["public.>", "_INBOX.>"] }
        }
        # explicit setting of allowed_connection_types means: match of this user entry authenticates client
        # setting account has the same effect. Connections not matching either are unauthenticated.
        allowed_connection_types: ["UNIXSOCKET"]
      }
    ]
  }
```

## When to use UDS, TCP or InProcess connections in NATS

The hard criteria are where the client is located:
- InProcess is only available if the client is running in the NATS server itself.
- UDS is only available if the client is running on the same host as the server and when the UDS' file permissions grant access to the client. It's not a standard NATS feature.
- TCP works everywhere

### Operational aspects:
- UDS provides secure information channels (no TLS needed). If you use TCP for local and remote connections, you cannot (to my knowlege) configure multiple listeners, one with and the other without TLS. So local TCP would then incur the TLS penalty with little benefit locally, compounded if remote TLS uses mandatory client auth, adding configuration complexity for local connections.
- UDS bridges the UNIX security boundaries (availability of UID/GID/PID) to NATS, no need for custom authentication (user/password, JWT, NKEY, TLS certificates). That means you don't need to provision credentials to users or services connecting via UDS.

### Performance:
- UDS is faster then even InProcess connections (in my benches), at least if there is some CPU capacity left. InProcess and TCP scale better under heavy load (though as soon as a server is under such heavy load, you would have to do something about it). A single client flooding the server with messages via UDS is about 30% faster than InProcess and 3-4 times faster than TCP. Between 3-4 clients doing the same, InProcess catches up with UDS. TCP catches up at about 50 concurrent flooding clients. 

# Appendix

## Benchmark Results

Results of running [bench_transport_test.go](https://github.com/mutech/nats-server/blob/main/test/bench_transport_test.go) (and letting AI report on them).

The measurements are operations/second. "tot" is total operations on server, "cli" is operations per client connection.

  PING
  | Clients | TCP tot | UDS tot | InProc tot | TCP/cli | UDS/cli | InProc/cli |
  |---------|---------|---------|------------|---------|---------|------------|
  | 1       | 0.18M   | 0.67M   | 0.45M      | 182K    | 669K    | 448K       |
  | 2       | 0.36M   | 1.27M   | 1.05M      | 179K    | 637K    | 525K       |
  | 3       | 0.49M   | 1.71M   | 1.40M      | 162K    | 572K    | 467K       |
  | 4       | 0.55M   | 1.68M   | 1.92M      | 137K    | 421K    | 479K       |
  | 5*      | 0.56M   | 1.74M   | 1.83M      | 139K    | 436K    | 457K       |
  | 8       | 0.97M   | 1.88M   | 3.19M      | 121K    | 235K    | 399K       |
  | 16      | 1.72M   | 2.24M   | 4.10M      | 108K    | 140K    | 256K       |
  | 24      | 2.17M   | 2.27M   | 3.98M      | 90K     | 95K     | 166K       |

(5 clients is actually 4, bug in bench)

  PUB256
  | Clients | TCP tot | UDS tot | InProc tot | TCP/cli | UDS/cli | InProc/cli |
  |---------|---------|---------|------------|---------|---------|------------|
  | 1       | 0.18M   | 0.58M   | 0.45M      | 180K    | 589K    | 446K       |
  | 4       | 0.66M   | 1.55M   | 1.55M      | 169K    | 394K    | 409K       |
  | 8       | 0.94M   | 1.69M   | 2.57M      | 123K    | 216K    | 333K       |
  | 16      | 2.43M   | 1.79M   | 3.06M      | 171K    | 116K    | 195K       |
  | 24      | 3.06M   | 1.83M   | 2.81M      | 153K    | 79K     | 119K       |

  PUB512
  | Clients | TCP tot | UDS tot | InProc tot | TCP/cli | UDS/cli | InProc/cli |
  |---------|---------|---------|------------|---------|---------|------------|
  | 1       | 0.17M   | 0.56M   | 0.44M      | 175K    | 570K    | 440K       |
  | 4       | 0.62M   | 1.41M   | 1.54M      | 160K    | 357K    | 414K       |
  | 8       | 0.94M   | 1.68M   | 2.52M      | 121K    | 214K    | 323K       |
  | 16      | 2.46M   | 1.76M   | 2.86M      | 169K    | 114K    | 181K       |
  | 24      | 2.74M   | 1.80M   | 2.75M      | 130K    | 79K     | 116K       |

  PUB1K
  | Clients | TCP tot | UDS tot | InProc tot | TCP/cli | UDS/cli | InProc/cli |
  |---------|---------|---------|------------|---------|---------|------------|
  | 1       | 0.17M   | 0.51M   | 0.45M      | 174K    | 512K    | 451K       |
  | 4       | 0.56M   | 1.27M   | 1.55M      | 144K    | 323K    | 407K       |
  | 8       | 0.98M   | 1.50M   | 2.42M      | 128K    | 191K    | 315K       |
  | 16      | 2.34M   | 1.62M   | 2.86M      | 164K    | 105K    | 180K       |
  | 24      | 2.56M   | 1.62M   | 2.60M      | 116K    | 72K     | 109K       |

The screenshot below shows the CPU usage during the benchmarks. During TCP benches, network usage showed some activity. Since package sizes in these tests are well below the MTU of ~1.4K, there is little that could impact the benchmarks in terms of configurations. There were no IO related spikes. The benchmarks stress CPU and memory transfer. I would expect different behavior on Apple silicon or server hardware with better IO tuning. If you happen to see differences, please let me know. The last three tests (here 8, 16, 24 clients) use 0.5, 1, 1.5 times the number of cores clients, aiming at producing enough load to stress the CPU.

<img width="1451" height="348" alt="image" src="https://github.com/user-attachments/assets/d3eeb965-59f2-4486-bbe6-cde4f0d95d50" />

### Interpretation

Running 1 client, I see ~30% CPU usage on my i7/16 cores. 4 clients almost saturate the CPU (this is where InProcess and UDS are about even).

This bench used pings. Another bench with pubs is slower but the relative performance characteristics are mostly the same. However, this is not a representative usage scenario. I'm not sure if these numbers are actually meaningful.

InProcess does not use system pipes and instead does everything in user space (except for locking). I expected this to be faster than the many kernel/user space switches involved in UDS.

Local TCP is naturally slower, because data has to traverse the network stack. However, it benefits from massive optimizations under heavy load, explaining why it eventually catches up with InProcess under extreme load.

**Strange:** In the ping benchmark, InProc is irreducibly faster in ops/s/client than for two concurrent clients. That effectively means that it's faster to double the load. I have no idea why that is.

Visually, the CPU color coding correlates to where UDS (green), InProc (yellow-orange) and TCP (red) are winning or competitive.

### Disclaimer

Don't take these benchmarks too serious. Benchmarking is hard and this is not my area of expertise. Different hardware may flip results, the tested scenario is not representative for real world usage of NATS. That being said, I'm pretty confident that the results are not completely meaningless.

If your use case involves local clients connecting to NATS with a high frequence or volume of messages, I would love to hear how UDS performs in comparison to local TCP. 