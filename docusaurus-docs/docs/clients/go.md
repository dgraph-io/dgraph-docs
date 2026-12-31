---
title: Go
---

[![GoDoc](https://pkg.go.dev/badge/github.com/dgraph-io/dgo)](https://pkg.go.dev/github.com/dgraph-io/dgo/v250)

The official Dgraph Go client communicates with the server using [gRPC](https://grpc.io/).

## Installation

```sh
go get github.com/dgraph-io/dgo/v250
```

## Supported Versions

| Dgraph version | dgo version | Import path                     |
| -------------- | ----------- | ------------------------------- |
| dgraph 23.X.Y  | dgo 230.X.Y | `github.com/dgraph-io/dgo/v230` |
| dgraph 24.X.Y  | dgo 240.X.Y | `github.com/dgraph-io/dgo/v240` |
| dgraph 25.X.Y  | dgo 250.X.Y | `github.com/dgraph-io/dgo/v250` |

## Quick Start

### Using Connection Strings (v25+)

The simplest way to connect is using a connection string:

```go
client, err := dgo.Open("dgraph://localhost:9080")
if err != nil {
    log.Fatal(err)
}
defer client.Close()
```

With ACL authentication:

```go
client, err := dgo.Open("dgraph://groot:password@localhost:9080")
```


### Running Queries and Mutations

```go
// Set schema
err := client.SetSchema(ctx, `name: string @index(exact) .`)

// Run a mutation
resp, err := client.RunDQL(ctx, `{
  set {
    _:alice <name> "Alice" .
  }
}`)

// Run a query
resp, err := client.RunDQL(ctx, `{
  alice(func: eq(name, "Alice")) {
    name
  }
}`)
fmt.Printf("%s\n", resp.Json)
```

## Multi-tenancy

In multi-tenant environments, use `LoginIntoNamespace()` to authenticate to a specific namespace:

```go
conn, err := grpc.Dial("127.0.0.1:9080", grpc.WithInsecure())
if err != nil {
    log.Fatal(err)
}
dc := dgo.NewDgraphClient(api.NewDgraphClient(conn))
ctx := context.Background()

// Login to namespace 123
if err := dc.LoginIntoNamespace(ctx, "groot", "password", 123); err != nil {
    log.Fatal(err)
}
```

Once logged in, the client can perform all operations allowed for that user in the specified namespace.

## Handling aborted transactions

When a commit aborts, `Txn.Commit` (and `Txn.Mutate` or `Txn.Do` with mutations) returns
`dgo.ErrAborted`. The transaction then reports the [abort reason](./index.md#abort-reasons) as a
typed `dgo.AbortReason`, so you can branch on *why* the commit aborted:

```go
txn := dc.NewTxn()
// ... mutations ...
err := txn.Commit(ctx)

if errors.Is(err, dgo.ErrAborted) {
    switch txn.AbortReason() {
    case dgo.AbortReasonConflict, dgo.AbortReasonStaleStartTs:
        // Safe to retry with a fresh transaction.
    case dgo.AbortReasonPredicateMove:
        // A predicate is being moved between groups; retry after a short backoff.
    default: // dgo.AbortReasonUnknown
        // No category reported. txn.AbortMessage() still explains what happened. Reached
        // against an older server, and also when a current server declines to categorize a cause.
    }
}
```

Both `errors.Is(err, dgo.ErrAborted)` and `err == dgo.ErrAborted` detect an abort.

Read the reason from the transaction that returned `dgo.ErrAborted`. Keep that transaction in a
variable: a chained call such as `dc.NewTxn().Mutate(ctx, mu)` leaves no transaction to ask.

`AbortReason()` is `dgo.AbortReasonUnknown` whenever the server reports no category or one this
client doesn't recognize, so the code above works unchanged against older Dgraph servers and newer
ones that add categories. `AbortMessage()` returns the server's full message.

The client reads the category from the structured error detail when the server sends one, and from
the prefix on the message otherwise, so the code above needs no change between server versions.

## Documentation

For complete API documentation, examples, and advanced usage:

- **[GitHub Repository](https://github.com/dgraph-io/dgo)** — Full README with all APIs and examples
- **[GoDoc Reference](https://pkg.go.dev/github.com/dgraph-io/dgo/v250)** — Complete API documentation

The GitHub README covers:
- Connection strings and advanced client creation
- Transactions (read-only, best-effort)
- Mutations (JSON and RDF formats)
- Queries with variables
- Upserts and conditional upserts
- Namespace management
- And more
