The NATS permission model is relatively static. Permissions are assigned at client connection time.

The life cycle of services is not bound by the life time of permissions. This makes it hard to handle services appearing dynamically. To handle them, you had to design static subject hierarchies matching permission models. This is ok, but hierarchies are single dimensional and you often want to structure them according to their usage domain.

Traditional request/response are typically performing authorization on the responder side and authentication in the framework connecting requester and responder. This is not easily possible in NATS, because the responder does not know the requester. This authentication had to be implemented in the application protocol.

My peer authorization model provides subscribers with the identity of the publisher, allowing them to verify the credibility of the sender (for pub/sub) or authorize the requester.

The identity is provided in a special message header, that is injected upon receiving an incoming message. This is conceptually similar to a bearer token provided by an authenticating proxy. If a message traverses multiple NATS server supporting this mechanism, each one prepends such a header. Each transition between NATS server represent a trust domain, the recipient can trace this back.

This mechanism also allows a NATS server to implement a reliable isolation of INBOXes for responders, without explicit involvement or configuration of involved clients.

This is not yet implemented.

## Brainstorming

### Identity Format

```
  system:mechanism:user-name:roles:details
    │       │          │       │      │
    │       │          │       │      └─ JWT claims, TLS CN/SAN, UDS expressions...
    │       │          │       └─ role1,role2 (from ROLE rules)
    │       │          └─ from USER rule name
    │       └─ UDS/TLS/JWT/NKEY/MQTT
    └─ cluster or server name
```
Examples:

- `prod:UDS:alice:developers,admins:uid=1000`
- `prod:TLS:bob:readonly:CN=bob@example.com,O=ACME`
- `prod:JWT:service-x:api-access:iss=auth.example.com,sub=svc123`
