---
title: Check Cluster Health
---

You can check the health of your Dgraph cluster using HTTP endpoints or the GraphQL Admin API.

## HTTP Endpoints

Alpha exposes HTTP endpoints on port `8080` for monitoring and administration:

**`/health?all`** - Returns information about the health of all servers in the cluster.

The `/health` endpoint provides basic cluster health status. Use `/health?all` to get detailed information about all nodes.

`/health` returns HTTP `503` while the Alpha isn't ready to serve requests. See [When an Alpha isn't ready](#when-an-alpha-isnt-ready). To check only that the process is up, use `/health?live`, which skips the readiness check.

## gRPC health service

Alpha serves the standard gRPC health service, `grpc.health.v1.Health`, on its gRPC port (`9080`). It reports the same readiness as `/health`:

- `SERVING` when the Alpha accepts requests.
- `NOT_SERVING` while the Alpha isn't ready to serve requests. See [When an Alpha isn't ready](#when-an-alpha-isnt-ready).

Kubernetes gRPC probes, Envoy, and client-side gRPC health checking can all use it. Query the overall server status, which is the empty service name.

Use the gRPC health service for readiness probes only. If you use it for a liveness probe, a long snapshot or restore can make Kubernetes restart the Alpha before it finishes. For liveness, use the HTTP `/health?live` endpoint.

```yaml
readinessProbe:
  grpc:
    port: 9080
```

:::note
If TLS is enabled on the Alpha, this example fails. Kubernetes' built-in `grpc` probes have no TLS or authentication options, so they can't connect to a gRPC port that requires TLS. On a TLS cluster, use an `httpGet` readiness probe on `/health` with `scheme: HTTPS` instead:

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 8080
    scheme: HTTPS
```
:::

:::note
In v25.5 and earlier, the gRPC health service always reports `SERVING`, whatever the Alpha's state.
:::

## When an Alpha isn't ready

An Alpha rejects client requests while:

- it is starting up,
- it is applying a snapshot from its group leader,
- it is in draining mode, set by the `draining` mutation or `/admin/draining`,
- it is restoring a backup, or
- it is importing an external snapshot.

During an import, a `draining(enable: false)` mutation ends draining mode and the Alpha accepts requests again, even though the import is still running. Use it to bring back an Alpha whose import has stopped.

In these states, `/health` returns `503` and the gRPC health service reports `NOT_SERVING`. gRPC requests fail with status code `Unavailable`. The error message says why, for example that the server isn't ready or is in draining mode. The Alpha rejects the request before doing any work, so the request has no effect. Clients can safely retry it, on the same Alpha or another one.

:::note
In v25.5 and earlier, these requests fail with status code `Unknown` instead of `Unavailable`. The error messages are the same.
:::

## GraphQL Admin API

You can query the `/admin` GraphQL endpoint to get detailed health information about all servers in the cluster:

```graphql
query {
  health {
    instance
    address
    version
    status
    lastEcho
    group
    uptime
    ongoing
    indexing
  }
}
```

**Response Example:**

```json
{
  "data": {
    "health": [
      {
        "instance": "zero",
        "address": "localhost:5080",
        "version": "v2.0.0-rc1",
        "status": "healthy",
        "lastEcho": 1582827418,
        "group": "0",
        "uptime": 1504
      },
      {
        "instance": "alpha",
        "address": "localhost:7080",
        "version": "v2.0.0-rc1",
        "status": "healthy",
        "lastEcho": 1582827418,
        "group": "1",
        "uptime": 1505,
        "ongoing": ["opIndexing"],
        "indexing": ["name", "age"]
      }
    ]
  }
}
```

**Response Fields:**

- **`instance`**: Name of the instance. Either `alpha` or `zero`.
- **`status`**: Health status of the instance. Either `healthy` or `unhealthy`.
- **`version`**: Version of Dgraph running the Alpha or Zero server.
- **`uptime`**: Time in nanoseconds since the Alpha or Zero server is up and running.
- **`address`**: IP_ADDRESS:PORT of the instance.
- **`group`**: Group assigned based on the replication factor.
- **`lastEcho`**: Last time, in Unix epoch, when the instance was contacted by another Alpha or Zero server.
- **`ongoing`**: List of ongoing operations in the background.
- **`indexing`**: List of predicates for which indexes are built in the background.

:::note
The same information (except `ongoing` and `indexing`) is available from the `/health` and `/health?all` HTTP endpoints.
:::


