This is a temporary fork of the [nats-server](https://github.com/nats-io/nats-server).

I am planning to use NATS as basis for a couple of side-projects I am working on as communication platform. NATS seems to be the by far best fit, but it lacks a couple of features I need, most importantly:
- [[UNIX domain sockets]] (to support zero-config authentication of local clients)
- [[Peer authorization]] (allow RPC style services to authorize clients)

I don't want to wait for upstream to implement these features. I opened a discussion about these features in:
- [[UNIX sockets] Extending NATS to become a backbone communication channel for Unix system and user session scope](https://github.com/nats-io/nats-server/discussions/7677).

This Wiki serves as a space to document my changes in preparation to merge them upstream if they're interested.