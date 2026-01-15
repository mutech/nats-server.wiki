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

### Command Line

```
# Basic usage - just specify the socket path
nats-server --uds /var/run/nats/nats.sock

# With socket permissions - restrict to 'nats' group with mode 0660
nats-server --uds "/var/run/nats/nats.sock;group=nats;mode=0660"
```

Options:
- `group=<name|gid>` - Set socket group ownership (name or numeric GID)
- `mode=<octal>` - Set socket file permissions (e.g., 0660)

### Example Configuration

See [[UDS permission model]] for an explanation of settings in authorization.

(This config is not tested, just for illustration, still working on it)

```
  # /etc/nats/nats.conf

  uds {
    path: /var/run/nats/nats.sock
    group: nats   # optional: set socket group ownership
    mode: 0660    # optional: set socket file permissions
  }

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

## Appendix

### Benchmark Results

Results of running [bench_transport_test.go](https://github.com/mutech/nats-server/blob/main/test/bench_transport_test.go) (and letting AI report on them).

The measurements are operations/second. "tot" is total operations on server, "cli" is operations per client connection.

  PING
  | Clients | TCP tot | UDS tot | InProc tot | TCP/cli | UDS/cli | InProc/cli |
  |---------|---------|---------|------------|---------|---------|------------|
  | 1       | 0.18M   | 0.66M   | 0.49M      | 182K    | 661K    | 488K       |
  | 2       | 0.36M   | 1.26M   | 0.98M      | 182K    | 631K    | 492K       |
  | 3       | 0.49M   | 1.69M   | 1.53M      | 163K    | 565K    | 511K       |
  | 4       | 0.53M   | 1.67M   | 1.90M      | 131K    | 417K    | 476K       |
  | 5       | 0.61M   | 1.72M   | 2.13M      | 122K    | 344K    | 425K       |
  | 8       | 0.97M   | 1.90M   | 3.17M      | 121K    | 238K    | 396K       |
  | 16      | 1.91M   | 2.24M   | 4.04M      | 119K    | 140K    | 252K       |
  | 24      | 2.17M   | 2.28M   | 3.89M      | 90K     | 95K     | 162K       |

  PUB256
  | Clients | TCP tot | UDS tot | InProc tot | TCP/cli | UDS/cli | InProc/cli |
  |---------|---------|---------|------------|---------|---------|------------|
  | 1       | 0.18M   | 0.58M   | 0.45M      | 180K    | 587K    | 450K       |
  | 4       | 0.65M   | 1.54M   | 1.65M      | 168K    | 391K    | 419K       |
  | 8       | 0.93M   | 1.71M   | 2.53M      | 121K    | 216K    | 325K       |
  | 16      | 2.34M   | 1.80M   | 2.93M      | 179K    | 117K    | 185K       |
  | 24      | 2.91M   | 1.84M   | 2.60M      | 145K    | 81K     | 110K       |

  PUB512
  | Clients | TCP tot | UDS tot | InProc tot | TCP/cli | UDS/cli | InProc/cli |
  |---------|---------|---------|------------|---------|---------|------------|
  | 1       | 0.17M   | 0.56M   | 0.44M      | 170K    | 568K    | 437K       |
  | 4       | 0.59M   | 1.42M   | 1.56M      | 154K    | 361K    | 401K       |
  | 8       | 0.92M   | 1.65M   | 2.55M      | 120K    | 209K    | 327K       |
  | 16      | 2.46M   | 1.79M   | 2.85M      | 177K    | 116K    | 180K       |
  | 24      | 2.63M   | 1.82M   | 2.75M      | 130K    | 80K     | 116K       |

  PUB1K
  | Clients | TCP tot | UDS tot | InProc tot | TCP/cli | UDS/cli | InProc/cli |
  |---------|---------|---------|------------|---------|---------|------------|
  | 1       | 0.17M   | 0.51M   | 0.43M      | 172K    | 517K    | 427K       |
  | 4       | 0.58M   | 1.23M   | 1.65M      | 149K    | 314K    | 416K       |
  | 8       | 0.97M   | 1.56M   | 2.47M      | 126K    | 200K    | 320K       |
  | 16      | 2.41M   | 1.64M   | 2.88M      | 164K    | 107K    | 183K       |
  | 24      | 2.44M   | 1.70M   | 2.71M      | 115K    | 74K     | 109K       |

The screenshot below shows the CPU usage during the benchmarks. During TCP benches, network usage showed some activity. Since package sizes in these tests are well below the MTU of ~1.4K, there is little that could impact the benchmarks in terms of configurations. There were no IO related spikes. The benchmarks stress CPU and memory transfer. I would expect different behavior on Apple silicon or server hardware with better IO tuning. If you happen to see differences, please let me know. The last three tests (here 8, 16, 24 clients) use 0.5, 1, 1.5 times the number of cores clients, aiming at producing enough load to stress the CPU.

<img width="1451" height="348" alt="image" src="https://github.com/user-attachments/assets/e17466f4-6a1e-47b7-8010-ce61eb0758d6" />

<img width="860" height="754" alt="image" src="https://github.com/user-attachments/assets/6b09ab5b-46cb-430c-8c15-34d7639b58b0" />

#### Interpretation

Running 1 client, I see ~30% CPU usage on my i7/16 cores. 4 clients almost saturate the CPU (this is where InProcess and UDS are about even).

This bench used pings. Another bench with pubs is slower but the relative performance characteristics are mostly the same. However, this is not a representative usage scenario. I'm not sure if these numbers are actually meaningful.

InProcess does not use system pipes and instead does everything in user space (except for locking). I expected this to be faster than the many kernel/user space switches involved in UDS.

Local TCP is naturally slower, because data has to traverse the network stack. However, it benefits from massive optimizations under heavy load, explaining why it eventually catches up with InProcess under extreme load.

**Strange:** In the ping benchmark, InProc is reproducibly faster in ops/s/client than for two concurrent clients than a single client. That effectively means that it's faster to double the load. I have no idea why that is.

Visually, the CPU color coding correlates to where UDS (green), InProc (yellow-orange) and TCP (red) are winning or competitive.

#### Disclaimer

Don't take these benchmarks too serious. Benchmarking is hard and this is not my area of expertise. Different hardware may flip results, the tested scenario is not representative for real world usage of NATS. That being said, I'm pretty confident that the results are not completely meaningless.

If your use case involves local clients connecting to NATS with a high frequence or volume of messages, I would love to hear how UDS performs in comparison to local TCP. 

## Design Notes

### Multiple UDS Sockets

This is probably not needed. The only valid reason I can see is if internal NATS permissions are not sufficient and different socket permissions are required. I don't see why that would be (both needed to eventually be restricted by NATS/UDS permissions).

If a use case for this pops up, I designed the options and client infos such that this would not become a breaking change.

To implement this, the following user visible changes would be required:
- Support repeated options (multiple `--uds` options)
- Add a `name=` option to `--uds` defaulting to `"default"`.
- Add `name=` to UDS client info
- Add alternative UDS config option supporting UDS = { name: { current-UDS-config } } (or add name property to an array). AFAIK, polymorphic config works.
- Socket permissions would have to be qualified by UDS name, defaulting to either "default" or any.

Internally, UDS server state would need to become an array or map.

Code handling UDS listeners would need to handle multiple sockets.

### Configuration Reload

Currently, UDS does not support hot reload. To support it, the following needs to be considered:

- Existing client connections MUST be closed if:
  - Socket permissions became more restrictive (either for all clients or based on their peer credentials, would boot clients with access based on ACLs or other mechanisms)
  - UDS/NATS permissions became more restrictive (needs reevaluation and compare of effective perms)
- Existing client connections MAY be closed if:
  - UDS/NATS permissions become more permissive (reevaluation)
- Socket permissions and ownership can be changed without affecting the listener (but: see client connections)
- Socket file can probably be renamed or moved without affecting the listener. However, the client info is then no longer valid (might not matter)
