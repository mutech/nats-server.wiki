This UDS implementation supports all standard NATS authentication and
authorization mechanisms and adds UDS peer credentials, which are used as a
fallback if no other auth mechanism is used. This means you can use UDS as a
custom transport OR as an authentication method.

*(TODO: Clarify the semantics of authentication_required in cli/srv protocol.)*

The UDS permission model answers the questions:
- What is the NATS identity of a connecting process (`Username`)?
- Is the connecting process allowed to use the NATS server at all?
- What PUB/SUB/RESP permissions and limits are assigned to a connecting client (once per connect)

## Configuration

The UDS permission model is configured in the NATS server configuration,
together with TLS, NKEY and user/pass user configuration files and separately in
the programmatic configuration in the `opts.udsRules` property.

UDS entries are distinguished from entries of other types by the presence of
`uds` properties.

See [[UNIX domain sockets]] for an example configuration.

### Rule Matching

A rule *pattern* consists of one or more *alternatives*. The rule matches if at least one alternative matches. An *alternative* is a set of *expressions* which in turn consist of a *query* (possibly negated) and a *value*. An alternative matches if all expressions evaluate to true (AND semantics).

A *query* is identified by name. Query names are `uid`, `gid`, `pid`, `groups` or one of the above followed by `.<suffix>`. UDS has a set of predefined queries such as `uid.name`, or `gid.name`. Queries without `.<suffix>` directly access the peer credential values obtained from the connection. Other queries obtain auxiliary information from the system based on these, e.g. the user name defined in `/etc/passwd`. Custom queries can be defined using a public API (mainly for embedded NATS servers).

### Predefined Queries

| Name        | Source                | Description                                        | Value Relation | Multiple Values Relation |
|-------------|-----------------------|----------------------------------------------------|----------------|--------------------------|
| uid         | PC.UID                | The user ID in Peer Creds                          | equals         | values contains uid      |
| gid         | PC.GID                | The (primary) group ID in Peer Creds               | equals         | values contains gid      |
| pid         | PC.PID                | The process ID in Peer Creds                       | equals         | values contains pid      |
| uid.name    | uid, /etc/passwd      | Lookup uid in user DB                              | equals         | values contains name     |
| gid.name    | gid, /etc/group       | Lookup gid in group DB                             | equals         | values contains name     |
| groups      | pid, /proc/pid/status | Primary and supplementary group IDs (includes gid) | contains       | intersection not empty   |
| groups.name | groups, /etc/group    | Lookup groups in group DB                          | contains       | intersection not empty   |

This can be easily extended to support things like:
- Status: `{!uid.status: "locked"}`
- Type: `{uid.type: "system"}`
- Service member: `{pid.systemd-unit: "some.service"}`
- Crazy: `{gid.name: "yubikey-users", uid.request-yubikey: true}` (sending out a NATS request to a user requesting interactive 2-factor auth if available)

### NATS/system User Mapping, Authentication

UDS rules have to be configured such that a connection is uniquely mapped to a NATS user.

A rule maps a connection to a NATS user, if it defines a user name (user rule)

Rules defining a `uds.role` add permission settings (role rule).

For convenience, rules can define both a `user` and a `uds.role`. Such mixed
rules have a lower priority. If both a user rule and one or more mixed rules
match a connection, the connection will be authenticated by the user rule.

If no user rule matched a connection, only a single mixed rule may authenticate the connection.

### Pub/Sub Permissions

All pub/sub permissions defined in rules matching given peer credentials are merged. This works because DENY permissions are absolute.

### Response Settings

Response settings allow a connection to publish to inboxes with optional timeouts and maximum number of responses to a request.

Here a specific limit beats an undefined limit, and a greater (more permissive) limit beats a smaller one.

### Uniqueness Constraints

NATS user names need to be unique across all authentication schemes configuring users in authorization and account users.

Role names are only used in UDS. They need to be unique across all UDS rules.

### Identities

In preparation of [[Peer authorization]] support, UDS generates **identities** for an authorized connection.

A UDS identity has the format "<username>:<role1>,<role2>,...:<additional information>".

An identity will probably look like: "<nats-server ID>:uds:<UDS identity>"
