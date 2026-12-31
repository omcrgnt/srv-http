# srv-http — developer guide

Status: draft. Generated for org-wide developer automation; review before turning this into a PR.

## Purpose

HTTP server as a pool-resource singleton for the omcrgnt ecosystem. The package builds an `http.Server` from `Config` using the materializer contract from `app`, with DI wiring (handler + Prometheus recorder + duck-typed gate), slok/Prometheus metrics, OTel tracing, and graceful shutdown.

## Core types

| Entity | Role |
| --- | --- |
| `Config[T http.Handler]` | spec config (`Label`, `Host`, `Port`); `Build() (any, error)` opens a TCP listener and returns `*Server[T]` |
| `Server[T http.Handler]` | HTTP server resource bound to handler type `T`; embeds `http.Server` |
| `BuildConfig() (app.Materializer, error)` | method on `*Server[T]`; returns `app.Materializer` carrying `New` options |
| `New[T](opts...)` | construct a `*Server[T]` with options; catalog field must be non-nil |
| `WithMiddleware[T](mw...)` | option: appends middleware run closest to the real handler |
| `Start(ctx) (func(context.Context) error, error)` | start server in goroutine; returns graceful shutdown callback |
| `HealthCheck(ctx)` | returns serve error (atomic.Error); `http.ErrServerClosed` not counted |
| `ProbeReady(ctx)` | `HealthCheck` + gate check; returns error if gate not ready |
| `DisableGate()` | permanently turn off gate-checking (call before Start only) |
| `Close()` | graceful stop via `stop(context.Background())` (shadows `http.Server.Close`) |
| `HTTPMetrics` | singleton pool resource: `MetricsContributor` + `metrics.Recorder`; registered via `unique.MustAddFixed` in init |

## Usage

Import the package (module path `srv-http` differs from package name `srvhttp`):

```go
import "github.com/omcrgnt/srv-http" // package srvhttp
```

Define a server config in the catalog with `Label`, `Host`, `Port`:

```go
type App struct {
    Config *srvhttp.Config[http.Handler]
}
```

Construct the server with options in the resources literal:

```go
srv := srvhttp.New[http.Handler](
    srvhttp.WithMiddleware[http.Handler](myMiddleware),
)
```

Build the materializer and pass to the app pipeline:

```go
mat, err := srv.BuildConfig()
// mat is now app.Materializer; app.Run uses Config.Build() to materialize *Server[T]
```

Start the server and capture the shutdown callback:

```go
stop, err := srv.Start(ctx)
if err != nil {
    return err
}
defer stop(context.Background())
```

## Rules

1. Construct server fields with `srvhttp.New[T](...)` in the catalog resources literal; options are lost if the field is left nil.
2. The listener opens at Build time (via `Config.Build()`), not at Start; ensure port/host are available when the catalog is built.
3. Call `DisableGate()` only before `Start`; after Start it is a silent no-op.
4. Prefer the shutdown callback returned by `Start` for graceful termination; `Close()` is also graceful but shadows `http.Server.Close`.
5. Wire middleware with `WithMiddleware[T](...)`; it runs closest to the handler, after the gate.
6. Check readiness with `ProbeReady(ctx)`, not just `HealthCheck(ctx)`; gate-not-ready is visible only through `ProbeReady`.
7. Serve plain HTTP; terminate TLS at the edge/reverse proxy (the package does not manage TLS certificates).

## Integration

- Depends on `omcrgnt/app` for the `Materializer` contract and `Config[T]` wiring.
- Pipeline position: resources materialize before Bootstrap; `Config.Build()` opens the listener and returns `*Server[T]`; `Start` serves in a goroutine.
- Handler pipeline: otelhttp → slok metrics (service=Label) → gate (503 if !Ready()) → extraMiddleware → handler.
- DI: `Deps()` declares handler `T`, `*metrics.Recorder`, `*gate`; `Inject` type-switches and sets `http.Server.Handler` and internal fields.
- Metrics: `HTTPMetrics` singleton registered in init via `unique.MustAddFixed`; implements both `MetricsContributor` (for registry registration) and `metrics.Recorder` (for slok).
- TLS: none; `Config` provides `Host` and `Port`, `Build` opens plain TCP via `net.Listen`.
