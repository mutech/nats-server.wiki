This page describes how the UDS implementation decides **who** a connecting
process is and **what** it is allowed to do.

UDS supports all standard NATS authentication mechanisms and adds peer
credentials (uid/gid/pid) as a *fallback*: peer-credential authentication runs
only when the client presents no other credentials (user/pass, token, NKEY,
JWT). So UDS can be used purely as a transport with normal auth, or as an
authentication method in its own right.

The model resolves three things, once per connection:

- Which NATS user is the connecting process? (its `Username`)
- Which account does it belong to?
- Which publish/subscribe/response permissions does it get?

## How a connection is resolved

When a process connects (and sends no other credentials), the server, once:

1. **Matches** — finds every rule whose `match` pattern fits the peer's
   credentials.
2. **Authenticates** — exactly one of those rules must supply a user name; it
   authenticates the connection and sets both the user and the **account**
   (its *scope*).
3. **Authorizes** — merges the permissions of the matching rules **in that
   scope**.

If no matching rule supplies a user name, or the result has no permissions, the
connection is rejected. The rest of this page expands on each step.

## Rules

UDS authorization is configured next to the other mechanisms: in an
`authorization { }` block, inside `accounts { }`, or programmatically via
`opts.UDSRules`. A user entry is a UDS rule when it contains a `uds { }` block.

A UDS rule has:

- an optional `user` name — a rule with a user name can *authenticate* a
  connection (a **user rule**);
- an optional `uds.role` — a rule with a role contributes permissions under that
  role name (a **role rule**); a rule may have both, which makes it a **mixed
  rule**;
- a `uds.match` pattern that selects which peers the rule applies to (see
  [Matching](#matching) below);
- `permissions` (publish / subscribe / response).

## Authentication: who is the connection?

Exactly one rule authenticates a connection and supplies its user name:

- **User rules** (user name, no role) have priority and must be unique — two
  matching user rules are a conflict and the connection is rejected.
- **Mixed rules** (user name + role) authenticate only as a fallback when no user
  rule matches, and then a single one must win — multiple matching mixed rules
  (with no user rule) are a conflict.
- Once a user rule authenticates, any number of mixed rules may also match; they
  then contribute only their roles/permissions.
- If no rule with a user name matches, the peer cannot authenticate via peer
  credentials.

## Accounts and scope

By default an authenticated peer lands in the global account `$G`. To place it
elsewhere — for example the system account `$SYS`, to reach `$SYS.>` monitoring
and admin subjects — put the UDS rule inside an `accounts { }` block:

```
system_account: "$SYS"
accounts {
  $SYS {
    users = [
      { user: "uds-admin"
        uds { match { uid: 0 } }
        permissions { publish { allow: [ ">" ] }, subscribe { allow: [ ">" ] } } }
    ]
  }
}
```

The authenticating rule's account is the connection's **scope**. Roles and
permissions are merged only from rules **in that same scope**; a rule defined in
another account is ignored. Rules in `authorization { }` carry no account and form
their own scope, distinct from any named account.

This keeps accounts a real boundary. NATS permissions are subjects interpreted
relative to the connection's account, so a role written for account B applied to a
peer in account A would grant A's version of those subjects — a privilege leak,
not a transport of B's access. Sharing subjects across accounts is done with
exports/imports, as usual.

A connection always belongs to exactly one account. A process that needs several
accounts uses per-service OS identities mapped to their accounts, a single account
that *imports* the needed subjects, or multiple connections.

## Permissions: what can it do?

All publish/subscribe permissions from the rules matching the peer **in its
scope** are merged. Deny always beats allow, so the merge order does not matter.

There is **no default-allow**: if no matching in-scope rule grants any permission,
the connection is rejected. So permissions are always explicit —
`subscribe { allow: [ "$SYS.SERVER.>" ] }` in `$SYS` is a read-only monitor,
`allow: [ ">" ]` is full admin. Being in an account grants access to its
namespace; permissions gate what you may do within it.

### Response permissions

Response settings let a connection reply to inboxes, with an optional timeout and
a maximum number of responses per request. When merging, a defined limit beats an
undefined one, and the larger (more permissive) limit wins.

## Worked example

```
authorization {
  users: [
    # role rule: deny priv.> to non-root peers
    { uds { role: "deny-priv", match { "!uid": 0 } }
      permissions { publish { deny: [ "priv.>" ] } } }

    # user rule: members of group myapp connect as user "app"
    { user: "app"
      uds { match { "groups.name": "myapp" } }
      permissions {
        publish   { allow: [ "app.>" ] }
        subscribe { allow: [ "app.>", "_INBOX.>" ] }
      } }
  ]
}
```

A peer connects with `uid=1000` (not root), a member of group `myapp`:

1. **Match** — both rules fit: `!uid 0` is true, and `groups.name` is `myapp`.
2. **Authenticate** — only the second rule has a `user` name, so it authenticates
   the peer as user `app` in `$G` (no `accounts{}` wrapper).
3. **Authorize** — both rules are in the same scope (`$G`), so they merge: the
   peer may pub/sub `app.>` and reply on `_INBOX.>`, but publishing `priv.>` is
   denied.

A peer running as root (`uid=0`) and not in `myapp` matches neither rule, so
nothing authenticates it — the connection is rejected.

## Matching

A `match` *pattern* is one or more *alternatives*; the pattern matches if **any**
alternative matches (OR). An alternative is a set of *expressions*; it matches if
**all** of them are true (AND). An expression is a *query* (optionally negated
with `!`) and a value:

```
match: { uid: 1000, "!groups.name": "wheel" }   # uid is 1000 AND not in group wheel
match: [ { uid: 1000 }, { uid: 1001 } ]         # uid is 1000 OR 1001
```

Dotted or negated keys must be quoted (`"uid.name"`, `"!uid"`). Unquoted, NATS
config splits a dotted key into a nested map and parsing fails.

### Predefined queries

| Name          | Source                          | Matches when                                                  |
|---------------|---------------------------------|---------------------------------------------------------------|
| `uid`         | peer uid                        | equals the value                                              |
| `gid`         | peer primary gid                | equals the value                                              |
| `pid`         | peer pid                        | equals the value                                              |
| `uid.name`    | uid → `/etc/passwd`             | the user name equals the value (empty if there is no entry)   |
| `gid.name`    | gid → `/etc/group`              | the group name equals the value                               |
| `groups`      | primary gid + `/proc/pid/status`| the value is one of the peer's groups (primary or supplementary) |
| `groups.name` | groups → `/etc/group`           | the named group is one of the peer's groups                   |

Values are scalars. Match **arrays are not yet implemented**: every builtin query
rejects a non-scalar value. A bare array is intentionally not given an implicit
meaning, because `groups: [ a, b ]` reads ambiguously as "any of" or "all of".
"Any of" is already expressible as separate alternatives; the planned form for
"all of" is an explicit query (`groups.all` / `groups.any`).

Custom queries can be registered through a public API (mainly for embedded
servers). The query name decides the source of information, so the set is open to
ideas like `{ "!uid.status": "locked" }`, `{ "uid.type": "system" }`, or
`{ "pid.systemd-unit": "some.service" }`.

## no_auth_user does not apply to UDS

`no_auth_user` gives *anonymous*, credential-less TCP connections a default
identity. A credential-less UDS connection is not anonymous — it is identified by
its kernel-verified peer credentials — so `no_auth_user` is not applied to UDS
peers; they are governed solely by UDS rules. To give unmatched UDS peers a
default, write a catch-all rule. `no_auth_user` still applies to TCP on a mixed
TCP+UDS server.

(Note: defining any `authorization` block or accounts turns on
`authentication_required`, which closes anonymous TCP `$G` access. `no_auth_user`
is the lever to keep existing anonymous TCP clients working through a migration.)

## Uniqueness

NATS user names must be unique across all authentication schemes (authorization
users and account users). Role names are not required to be unique — the same role
may be granted by several rules, whose permissions then accumulate.

## Identities

In preparation for [[Peer authorization]] support, an authorized connection is
given an **identity** of the form `<username>:<role1>,<role2>,...:<peer creds>`,
e.g. `uds-admin::uid=0,gid=0,pid=1234`. The full cross-server form will likely be
`<nats-server ID>:uds:<UDS identity>`.