# Upgrade the Redis instance of gundeck

wire-server `5.39.0` and later declare Redis `>= 7.0.0` as a dependency. This page tells you how to move gundeck from an older Redis instance (for example `6.2.x`) to Redis `7.x`.

## What gundeck keeps in Redis

gundeck is the only wire-server service that uses Redis. It keeps only the presence store there: a list of the open websocket connections of each user, and the cannon pod that holds each connection. gundeck uses this list to send notifications to connected clients through cannon.

The presence store is temporary data:

- Each entry has a time-to-live of 7 days.
- cannon writes the entry again each time a client opens a websocket connection.
- gundeck reads presences only from the main Redis instance (`gundeck.config.redis`).

The effect of a missing entry depends on how the client gets notifications:

- **Clients that use consumable notifications (RabbitMQ):** gundeck sends their notifications through RabbitMQ and does not read presences for them. A missing entry has no effect.
- **Other clients:** gundeck stores each notification in the notification stream before it delivers it, independent of Redis. If the entry is missing, gundeck does not send the notification through the open websocket connection. It sends a native push notification instead, if the client has a push token. The client gets the stored notifications from the notification stream when it reconnects. Transient events, for example typing indicators, are not stored. The client does not get these events until it reconnects.

Thus you do not have to copy data from the old Redis instance to the new one. You only have to make sure that all connected clients register their presence in the new instance.

## Check your Redis version

Connect to your Redis instance and run:

```sh
redis-cli -h <redis-host> -p 6379 INFO server | grep redis_version
```

If the version is `7.0.0` or later, you do not have to do more.

The `redis-ephemeral` chart that wire-server publishes contains Redis `7.4.6`. If you use this chart, upgrade it together with wire-server. gundeck then reconnects to the new Redis pod. Do step 4 of [Procedure A](#procedure-a-change-to-a-new-redis-instance-with-no-interruption) to register all presences again.

## Choose a procedure

| Procedure | Use it if | Effect on clients |
|---|---|---|
| [A: new instance, dual write](#procedure-a-change-to-a-new-redis-instance-with-no-interruption) | You can operate a second Redis instance for some time. | Clients reconnect once (cannon restart). No missed real-time notifications. |
| [B: upgrade in place](#procedure-b-upgrade-the-existing-redis-instance-in-place) | You cannot operate a second Redis instance, for example with a managed Redis service that you upgrade in place. | Clients reconnect once (cannon restart). If Redis starts empty, some clients get notifications late until the restart is complete. |

We recommend procedure A.

## Procedure A: change to a new Redis instance with no interruption

gundeck can write all presence changes to a second Redis instance (`redisAdditionalWrite`). It writes to both instances, but it reads only from the main instance.

### 1. Deploy the new Redis instance

Deploy Redis `7.x`. We recommend Redis `7.4`. Use the same connection mode as the current instance: `master` (one primary) or `cluster` (Redis Cluster).

### 2. Write to both instances

Add the new instance as `redisAdditionalWrite`. Do not change `redis`:

```yaml
gundeck:
  config:
    redis:
      host: <old-redis-host>          # unchanged
      port: 6379
      connectionMode: master
    redisAdditionalWrite:
      host: <new-redis-host>
      port: 6379
      connectionMode: master          # master or cluster
      enableTls: false
      insecureSkipVerifyTls: false
      # tlsCa: <CA in PEM format>     # only if the new instance uses TLS with a private CA
      # or:
      # tlsCaSecretRef:
      #   name: <secret-name>
      #   key: <ca-attribute>
```

If the new instance needs authentication, add its credentials:

```yaml
gundeck:
  secrets:
    redisAdditionalWriteUsername: <username>   # do not set it for password-only (legacy) authentication
    redisAdditionalWritePassword: <password>
```

Deploy the `wire-server` chart. Make sure that all gundeck pods restart and become ready.

!!! note
    gundeck does not wait for the result of the write to the additional instance. If this write fails, the request does not fail. Before you continue, make sure that each gundeck pod logs `Established connection to additional-write-redis.`

### 3. Fill the new instance

From now on, gundeck writes each new presence to both instances. Presences of connections that were open before step 2 are only in the old instance.

To register all presences in the new instance, restart cannon. This closes all websocket connections, and the clients reconnect:

```sh
kubectl -n <namespace> rollout restart statefulset cannon
kubectl -n <namespace> rollout status statefulset cannon
```

cannon closes the connections gradually, as set in `cannon.drainOpts`.

As an alternative, wait 7 days. After this time, all presences that are only in the old instance have expired.

### 4. Make the new instance the main instance

Set `redis` to the new instance and remove `redisAdditionalWrite`:

```yaml
gundeck:
  config:
    redis:
      host: <new-redis-host>
      port: 6379
      connectionMode: master          # master or cluster
      enableTls: false
      insecureSkipVerifyTls: false
```

Move the credentials too. Set `redisUsername` and `redisPassword` to the values of the new instance, and remove `redisAdditionalWriteUsername` and `redisAdditionalWritePassword`:

```yaml
gundeck:
  secrets:
    redisUsername: <username>   # do not set it for password-only (legacy) authentication
    redisPassword: <password>
```

Deploy the `wire-server` chart.

### 5. Remove the old instance

Make sure that no service connects to the old instance. Then remove it.

## Procedure B: upgrade the existing Redis instance in place

Use the upgrade procedure of your Redis distribution or service provider.

If the upgrade keeps the data, no more steps are necessary.

If the upgrade starts with an empty instance (for example, a Redis instance with no persistence), gundeck does not know the open connections. Clients that do not use consumable notifications and stay connected do not get notifications through their websocket connection until they reconnect. See [What gundeck keeps in Redis](#what-gundeck-keeps-in-redis). To make all clients reconnect, restart cannon after the upgrade:

```sh
kubectl -n <namespace> rollout restart statefulset cannon
kubectl -n <namespace> rollout status statefulset cannon
```

If the host, port, connection mode, TLS settings or credentials change, update `gundeck.config.redis` and `gundeck.secrets` and deploy the `wire-server` chart before you restart cannon.

## Authentication with Redis 6 and later

Redis `6` and later support users (ACL). gundeck uses these values:

- With a Redis user: set `redisUsername` and `redisPassword`.
- With password-only (legacy) authentication: set only `redisPassword`. Do not set `redisUsername`, or set it to `"default"`.

The same rules apply to `redisAdditionalWriteUsername` and `redisAdditionalWritePassword`.

## Verify the result

1. Make sure that the gundeck pods are ready, and that each pod logs `Established connection to main-redis.`
2. Make sure that the new instance contains presence entries:

    ```sh
    redis-cli -h <new-redis-host> -p 6379 --scan --pattern 'user:*' | head
    ```

    In `cluster` mode, `--scan` reads only one node. Run the command on each primary node.

3. Log in with two clients of the same user. Send a message from a different user, and make sure that both clients get it immediately.
