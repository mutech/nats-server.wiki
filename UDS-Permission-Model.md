This UDS implementation supports all standard NATS authentication and authorization mechanisms and adds UDS peer credentials, which are used as a fallback if no other auth mechanism is used. This means you can use UDS as a custom transport OR as an authentication method.

The UDS permission model answers the questions:
- Which processes can use the NATS server (can connect at all)
- What PUB/SUB/RESP permissions and limits are assigned to a connecting client (once per connect)

These decisions are made based on the peer credentials obtained through the UDS, namely { uid, gid, pid } on Linux systems, as well as information derived from these.

UDS integrates into the standard `authorization.users` configuration of NATS, augmenting its semantics with UDS specific settings that only apply to UDS and reuse the existing configuration syntax.

UDS users entries are not 1:1 mappings between Linux and NATS users, they are *rules*. Several rules can match a given set or peer credentials and UDS merges the permissions defined in these rules to assign them to a connection.

## Permission Specification

See [[UNIX domain sockets]] for an example of a configuration file using this mechanism.

### Rule Matching

A rule *pattern* consists of one or more *expressions* which in turn consist of a *query*, an *operator* and a *value*. A rule matches if all expressions evaluate to true (AND semantics).

A *query* is identified by name. Query names are `uid`, `gid`, or `pid` or one of the above followed by `:<suffix>`. UDS has a set of predefined queries such as `uid:name`, or `gid:name`. Queries without `:<suffix>` directly access the peer credential values obtained from the connection. Other queries obtain auxiliary information from the system based on these, e.g. the user name defined in `/etc/passwd`. Custom queries can be defined using a public API (mainly for embedded NATS servers).

Currently, two operators are supported: `=` and `!=`. Queries evaluate to true or false, based on the peer credentials and the value defined in the expression. The operator compares the result with `true`.

Spaces in patterns are only allowed *after* a comma or *inside* values. This is to avoid having to define a complex syntax and ambiguous semantics leading to vulnerabilities (e.g. allow everything for "uid!=root ").

### Predefined Queries

| Name | Source | Description | Value Relation |
|------|--------|-------------|----------------|
| uid  | PC.UID | The user ID in Peer Creds | equals |
| gid  | PC.GID | The (primary) group ID in Peer Creds | equals |
| pid  | PC.PID | The process ID in Peer Creds | equals |
| uid:name | uid, /etc/passwd | Lookup uid in user DB | equals |
| gid:name | gid, /etc/group  | Lookup gid in group DB | equals |
| pid:gid  | pid, /proc/pid/status | Primary and supplementary groups (includes gid) | contains |
| pid:gid:name | pid:gid, /etc/group | Lookup pid:gids's in group DB | contains |

This can be easily extended to support things like:
- Status: `uid:status!=locked`
- Type: `uid:type=system`
- Service member: `pid:systemd-unit=some.service`
- Crazy: `gid:name=yubikey-users,uid:request-yubikey` (sending out a NATS request to a user requesting interactive 2-factor auth if available)

### Pub/Sub Permissions

All pub/sub permissions defined in rules matching given peer credentials are merged. This works because DENY permissions are absolute.

### Response Settings

Response settings allow a connection to publish to inboxes with optional timeouts and maximum number of responses to a request.

Here a specific limit beats an undefined limit, and a greater (more permissive) limit beats a smaller one.

### Connection Permissions

An UDS client is allowed to connect if:
- authentication is not required by the NATS configuration, OR
- exactly one matching rule defines an `account`, OR
- one or more matching rule defines `allowed_connection_types: ["UNIXSOCKET"]`
- AND: matching rules define permissions (no default allow policy).

The configuration syntax does not allow custom fields, I didn't want to extend it. The allowed connection types setting is useless for UDS rules (they only apply to UDS connections anyway). So I used the setting as a marker to distinguish "authenticating" rules from rules specifying NATS permissions. Rules specifying accounts are also considered authenticating.

Linux file permissions only have group/other as distinguishing feature (unless ACLs are used). Socket permissions can be configured via the `group` and `mode` options (see [[UNIX domain sockets]]), allowing restrictive setups like `mode: 0660` with a specific group. For finer-grained control, the rule-based authentication mechanism described above provides additional flexibility.

### Derived User Names, Identities

My decision to use rules makes naming a user difficult. Currently, a user name is generated as `uid=%d,gid=%d,pid=%s`, but this information is ephemeral and not really complete. A system user is not necessarily a NATS user (e.g. a service running as root is not clearly identified by root and the pid is only meaningful for some time).

## Future Work

I'm planning to use the "authenticating" rule's pattern to generate an identifier based on the expressions used to match the peer credentials. This would look like "uid=%d,gid=%d,pid:systemd-unit=my-service,pid:gid:name=my-app". This would leave out the value of pid, since it just makes it harder to locate the user. Another approach would be to merge all expressions of matching rules and leave out concrete values for uid/gid/pid and generate `<authenticating-expressions>(<authorizing-expressions>)`. This is the closest one could get to a meaningful identity.

Such a meaningful identity would be required to implement [[Peer authorization]], to provide authorizing clients a stable and more meaningful information than just uid/pid/gid, instead they would see what criteria have been used for the authentication.

Alternative:

The hackery around authenticating rules and how to identify UDS specific rules is not great. Thinking of changing this to:
- Rule syntax: `<prefix>:<user-or-role-name>:<expressions>`
- UDS rules have prefix `UDS-USER` or `UDS-ROLE`.
- Expressions same as before.

UDS-USER would have to be a unique match, or the first match would win.

Identity would follow format in Brainstorming section in [[Peer authorization]].

If other transports/auth-methods require meta data for generating identities, additional entries could be defined, e.g. JWT-OPTIONS:include-jwt-in-id.