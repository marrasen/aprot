# aprot AI Guide

A high-performance Go library for type-safe real-time APIs with automatic TypeScript/React client generation. WebSocket transport; optional REST/OpenAPI and MCP on top.

This guide is a fast-reference for agents. The authoritative overview is `doc.go` (pkg.go.dev landing page). Before proposing new public API, read `docs/scope.md` — the transport-vs-policy rule that decides what belongs in aprot (carriers and population guarantees in; credential meaning, caching policy, and authorization decisions out) and the standing decisions already made under it.

## Core Concepts

- **Registry** — collects handler groups, push events, enums, custom errors, and a validator.
- **Handlers** — methods on a struct; one TypeScript file per group.
- **Transports** — WebSocket (`/ws`), byte streams (`server.ServeStream` — stdio/pipes/sockets, NDJSON framing), and optional REST (`NewRESTAdapter`).
- **Middleware** — `func(next) Handler` wrappers; server-level or per-handler-group.
- **Tasks** — hierarchical progress and output streaming (request-scoped or shared).
- **Subscription Refresh** — query handlers register trigger keys; mutations fire them to push fresh results.
- **Streaming** — handlers can return `iter.Seq[T]` / `iter.Seq2[K,V]`; clients consume as `AsyncIterable`.
- **Validation & Transforms** — `validate:"…"` and `transform:"…"` struct tags applied before dispatch.
- **REST + OpenAPI + Zod** — same handlers, additional surfaces opted in per registry/handler.

## Implementation Checklist

### 1. Define API (Go)
- Handler methods on a struct: `func (h *T) Method(ctx context.Context, [params]) ([res], error)`.
- Parameters are positional — each Go param becomes a separate TS argument; names come from AST.
- Return shapes supported: `error` (void), `(T, error)`, `(iter.Seq[T], error)`, `(iter.Seq2[K,V], error)`.
- Register with `registry.Register(handlers, [middleware...])`.

### 2. Server Setup
```go
server := aprot.NewServer(registry)
http.Handle("/ws", server)                            // WebSocket
http.Handle("/api/", aprot.NewRESTAdapter(registry)) // optional REST
```

Hardening (all optional, sane defaults, `-1` disables): `aprot.ServerOptions{MaxMessageSize, WriteTimeout, PingInterval, PongTimeout, PushTimeout, MaxConcurrentRequests, MaxServerConcurrentRequests, MaxSubscriptions}` — inbound size limit (default 4 MiB; announced to clients as `maxMessageSize` in the `config` frame, omitted when disabled; on the byte stream a frame of exactly the limit is accepted with either `\n` or `\r\n`), stalled-peer write timeout (30s), WS keepalive ping (30s) and pong timeout (60s), how long a WebSocket connection may write no frame while a push waits for room in its send buffer before it is closed (`PushTimeout`, 5s), in-flight requests per connection (256) and server-wide (10000), and active subscriptions per connection (1024). Exceeding a concurrency cap rejects the frame with `CodeTooManyRequests` (-32004; client `err.isTooManyRequests()`) instead of spawning unbounded goroutines; a streaming handler holds its request slot until the stream ends. Handler panics are recovered per request and returned as internal errors on every transport and dispatch path — error frame on the socket (unary, stream end, and subscription refresh), 500 JSON on REST, `isError` tool result on MCP. Clients get a generic `handler panicked` message; the panic value and stack are logged only via `ServerOptions.Logger`. Exception: `http.ErrAbortHandler` re-panics into `net/http` on the REST/MCP adapters (stdlib abort convention). A panicking `OnAuth` hook is recovered too and reported as a plain `authentication failed` on every transport — a panic value is redacted at the auth boundary like any other non-`ProtocolError` (#341; it used to kill the process over WS, where the read-loop goroutine has no recover above it). A failed auth hook (error *or* panic) **keeps** whatever it already set — aprot never undoes `SetUserID`/`SetPrincipalProvider`, because the hook called them (#384). So **run the checks first and set the address and the provider last**: a hook that sets either and then fails leaves the connection resolving the new principal and `PushToUser` delivering to the new address after `auth_error` went out. A panicking `OnStreamComplete` hook is recovered and logged (`aprot: OnStreamComplete hook panicked`, with method, value, and stack); the stream's outcome is already decided by then, so later hooks still run and nothing reaches the client. **Scope of the guarantee**: handlers and request-path middleware. Task middleware that panics *after* calling `next()` is re-raised on the task's goroutine by design — the entry point has already returned, so there is no caller to receive it and no client to error to.

**Cookie-auth deployments must set an origin check** (default allows all origins — CSWSH risk): `server.SetCheckOrigin(aprot.SameOriginCheck())` accepts the server's own origin (Origin host == request `Host`, case-insensitive, port included) plus extra origins listed verbatim for dev proxies, e.g. `aprot.SameOriginCheck("http://localhost:5173")` (whole-origin match, case-insensitive, trailing slash tolerated). Missing/unparseable/`null` Origin is rejected and `null` cannot be allowlisted — correct for browser-facing deployments, but rejects non-browser clients that omit the header; mixed deployments keep a custom `func(*http.Request) bool`.

**CORS for REST/MCP** (plain HTTP, so origin check doesn't apply): wrap the transport with `aprot.CORS(aprot.CORSOptions{AllowedOrigins, AllowedMethods, AllowedHeaders, ExposedHeaders, AllowCredentials, MaxAge})` — a `func(http.Handler) http.Handler` closed by default. Handles `OPTIONS` preflight (204). `AllowCredentials: true` must pair with explicit (non-`*`) origins; with `*`+credentials it echoes the concrete origin. E.g. `http.Handle("/api/", http.StripPrefix("/api", cors(rest)))`, `http.Handle("/mcp", cors(mcpHandler))`.

**First-message auth** (token over the connection, not the URL): `server.OnAuth(func(ctx, conn *aprot.Conn, token string) error { ...; conn.SetUserID(id); return nil })` — return `aprot.ErrAuthFailed(msg)` (code -32005) to reject. Registering a hook makes every new connection **pending**: it must send `{"type":"auth","token":"..."}` and get `auth_ok` before any request/subscribe runs; earlier frames get `auth_error`; a connection unauthenticated within `ServerOptions.AuthTimeout` (default 10s, `-1` disables) is closed. The same auth frame on a live connection refreshes identity (a failed refresh keeps the session — no downgrade). No hook → unchanged (URL-token via `OnConnect` still works). TS client: `new ApiClient(url, {getAuthToken: () => token})` and `client.refreshAuth(token)`; `err.isAuthFailed()`. **`ServerOptions{AllowAnonymous: true}`** keeps the hook but admits unauthenticated connections (mixed public/protected apps, #283): no pending state, no auth timeout, `conn.UserID() == ""` until a later auth frame upgrades the live session in place; an offered-and-rejected token still closes the connection; anonymous conns are unreachable by `PushToUser`/`DisconnectUser`. Still gate protected handlers on the principal (`aprot.PrincipalFrom(ctx)`) in the handler or in middleware — never on `UserID` or connection presence. Replaces the old empty-token dance (`getAuthToken: () => ''` + hook treating `""` as anonymous). Full recipe: `docs/auth.md`.

**Request identity (principal)**: `aprot.WithPrincipal(ctx, p)` attaches a request-scoped principal (any value your auth resolves to); `aprot.PrincipalFrom(ctx)` reads it (nil = anonymous). Authorize on the principal — never on `Connection(ctx) != nil`, which only means "there is a socket". Population: sockets set `conn.SetPrincipalProvider(func(ctx) (any, error))` (typically in `OnAuth`, closing over the token); the provider runs once per execution — request, subscribe, and **server-driven subscription refresh** — so revocation propagates without reconnect; a provider error fails the execution before middleware (use `ErrUnauthorized` etc.; on refresh the subscriber gets an error frame and the subscription survives to re-resolve later). REST/MCP: wrapping `http.Handler` does `r.WithContext(aprot.WithPrincipal(r.Context(), user))` — no connection involved. A wrapper that *does* install a detached conn (`aprot.WithConnection` + `server.NewDetachedConn()`) may instead register a provider on it; aprot resolves it for the request, so one auth setup serves sockets and REST/MCP alike (#337). **Precedence:** explicit `WithPrincipal` upstream wins and the provider does not run; `WithPrincipal(ctx, nil)` counts as resolved (explicit anonymous is a result). A provider error fails the execution before middleware, with its own wire code. The provider runs **exactly once per execution** on every path. Memoize the provider per session/credential with a TTL to bound lookups (consumer-owned; aprot ships no session cache). `Conn.UserID` is the push-routing **address** (`PushToUser`/`DisconnectUser`); the principal is the authorization input — set both when they coincide. **Never guard on `PrincipalFrom(ctx) != nil`** — use the ok-form assertion (`user, ok := aprot.PrincipalFrom(ctx).(*User)`). A provider returning a typed nil (`(*User)(nil), nil`) yields an interface with a non-nil type and a nil value, so the `!= nil` check passes for an absent identity; the ok-form assertion also succeeds there and leaves `user` nil, so the other half of the rule is on the provider: **return a plain `nil` for anonymous, never a nil pointer of your principal type** (#341).

**Request address (`UserID(ctx)`)**: `aprot.UserID(ctx)` resolves the caller's fan-out address on every dispatch path — first non-empty of the value attached with `aprot.WithUserID(ctx, id)`, then `aprot.Connection(ctx).UserID()`, else `""`. Sockets keep using `conn.SetUserID(id)`; REST/MCP wrappers attach it beside the principal: `ctx := aprot.WithPrincipal(r.Context(), user); ctx = aprot.WithUserID(ctx, user.ID)`. `WithUserID(ctx, "")` is ignored and falls through to the connection, so a wrapper forwarding an absent header never blanks an attached conn's address. **Read-through, not snapshotted at dispatch**: a handler sees an address its own middleware just set via `SetUserID`, and a server-driven refresh after mid-session re-auth fans out to where the user is now — so the value can change mid-execution; read it once into a local when you need consistency. **Never authorize on it** — it is "where do I reach this user", not "who is asking"; use `PrincipalFrom`.

**Byte-stream transport** (Electron/desktop embedding, stdio, Unix sockets, named pipes): `server.ServeStream(ctx, rw io.ReadWriteCloser, aprot.ConnInfo{...})` serves one connection over any byte stream using newline-delimited JSON (one protocol message per line, both directions). Blocks until the connection ends; returns nil on normal close (EOF/ctx cancel/Stop), or the rejection error (connect hook / `ErrServerShutdown`). Full feature parity: hooks, first-message auth, middleware, subscriptions, streaming, push. Caller supplies `ConnInfo` (all fields optional — no HTTP request exists). `MaxMessageSize` bounds line length; `PingInterval`/`PongTimeout`/`WriteTimeout` do NOT apply (no ping frames or write deadlines on raw streams — liveness is the stream's lifetime). stdio: `server.ServeStream(ctx, struct{io.Reader; io.WriteCloser}{os.Stdin, os.Stdout}, aprot.ConnInfo{})`; listener: `go server.ServeStream(ctx, c, aprot.ConnInfo{RemoteAddr: c.RemoteAddr().String()})` per `Accept()`. TS side: `ApiClientOptions.transport` accepts a custom `ClientTransport` instance (exported interface) in addition to `'websocket'` — implement it to bridge e.g. an Electron MessagePort to the Go child's stdio.

**Observability**: set `ServerOptions.Observer` to an `aprot.Observer` (embed `aprot.NoopObserver`, override what you need) — nil disables it with zero hot-path cost. Events: `ConnectionOpened/Closed(*Conn)`, `RequestCompleted(RequestEvent{Method, Subscribe, Duration, Code})` (Code 0 = success; fires for client requests/subscribes, not server refreshes), `SubscriptionRegistered/Unregistered(*Conn, method, id)`, `RefreshFanout(key, matched)`, `SendBufferFull(*Conn)` (backpressure; the send waits), `WriteTimedOut(*Conn)`, `SlowConsumerClosed(*Conn)` (a connection held up a push for `PushTimeout` and was closed). Callbacks are synchronous on hot paths + may run concurrently — keep them fast/non-blocking. Pull-based gauges: `server.Stats()` → `ServerStats{Connections, Subscriptions, InFlightRequests, OldestRequestAge}`. Streaming handlers hold their slot until stream end; `RequestCompleted.Duration` spans the full iteration.

**In-flight requests (#374)**: `unregisterRequest` runs from a `defer` as the handler unwinds, so a handler that never returns (channel send with no receiver, mutex, syscall) keeps its entry and its goroutine forever — `Conn.close` cancels pending requests but that only helps a handler that watches its context. `ServerStats.InFlightRequests` (count) and `ServerStats.OldestRequestAge` (age of the longest-running one, 0 when idle) make it visible; a count that only grows is the symptom. `server.InFlightRequests()` → `[]InFlightRequest{ConnID, UserID, RequestID, Method, Subscribe, Age}` names *which* method, order unspecified (sort by `Age`). `conn.InFlightRequests()` is the per-connection count. Counted paths: socket unary, socket streaming, subscribe first-run, server-driven refresh — `Subscribe` is true for the last two. Request-scoped paths (REST, MCP) have no registered connection, so they are not counted — a REST-only deployment reads 0 while a handler is parked (use your HTTP server's own in-flight metric there). All three accessors walk the connections' request maps under `Conn.mu`: scrape periodically or dump on a threshold, never per request. Ages within one snapshot share a single clock read, so they are comparable, and are floored at 0 (a request registered mid-walk would otherwise report negative). aprot ships no threshold option and no slow-request observer event — "too slow" is consumer policy.

**Server-side error logging**: set `ServerOptions.Logger` (`*slog.Logger`; nil → `slog.Default()`). Currently logged at error level: response-encode failures (unmarshalable handler results), with the method name — the same failures the client sees as `CodeInternalError` — and handler panics, with method name, panic value, and stack trace (clients only get a generic message; the value and stack appear nowhere else). `server.Logger()` returns the effective logger for adapters/middleware that want the same sink.

### 3. TypeScript Generation
```go
gen := aprot.NewGenerator(registry).WithOptions(aprot.GeneratorOptions{
    OutputDir: "./client/src/api",
    Mode:      aprot.OutputReact,   // or aprot.OutputVanilla
    Naming:    aprot.DefaultNaming{FixAcronyms: true},
    Zod:       true,                // emit *.schema.ts mirrors of validate tags
})
gen.Generate()
```
Output is split: `client.ts` (base), one file per handler group, and a `{pkg}.ts` file per Go package for types/enums shared across groups. If a package's shared file would collide with a handler file (package `settings` + handler `Settings` both → `settings.ts`), the shared file is emitted as `{pkg}.types.ts` instead so neither silently overwrites the other.

`Generate()` deletes stale output: top-level `.ts` files in `OutputDir` starting with the `// Code generated by aprot. DO NOT EDIT.` marker that the current run didn't produce (leftovers from renamed/removed handler groups) are removed so they can't break the TS build. Hand-written files, non-`.ts` files, and subdirectories are untouched.

`gen.GenerateTo(w io.Writer)` emits the same client unsplit, as one file. It renders the same shared templates as `Generate()` — same `ApiClient`, same per-method functions, `subscribeX` helpers and (React) hooks — so the two layouts can't drift. Prefer `Generate()`: shared type files, Zod schemas, and stale-file cleanup all need a directory. When editing `templates/`, put client-class or per-method changes in the shared blocks of `templates/_client-common.ts.tmpl` (`api-client-class`, `handler-functions`, `react-hooks`) rather than in a single call site; `go test -run TestGeneratedClientsTypecheck .` compiles all four outputs with `tsc` and catches a block that only one mode can satisfy (it skips unless `example/react/client/node_modules` exists).

Generated output contains no `any`: Go `any`/`interface{}` fields (and anything else without a static TS shape, including Zod fallbacks) emit `unknown`. To refine a dynamic field that always carries one concrete type, use `registry.OverrideFieldType(Owner{}, "GoFieldName", Concrete{})` — codegen-only (declares `Concrete`'s interface and types the field with it; runtime serialization unchanged). Panics unless the named field is an exported interface-typed field declared directly on `Owner` (for promoted fields, register on the embedded type). Args accept values, pointers, or `reflect.Type`.

### 4. Connect the Client (TypeScript) — REQUIRED

**⚠️ The generated client NEVER connects automatically.** `new ApiClient(...)` only configures it, and React's `<ApiClientProvider>` is a plain context provider — neither opens the connection. Skipping `client.connect()` is the single most common integration mistake: every request, hook, and subscription then fails with a `ConnectionError` whose message is `'Not connected: call client.connect() first — the client never connects automatically'`.

```ts
import { ApiClient, getWebSocketUrl } from './api/client';

const client = new ApiClient(getWebSocketUrl());
client.connect(); // REQUIRED once. `await` optional: requests issued while connecting are buffered and flushed on ready.
```

React: create the client at module scope, call `client.connect()` there (or in a `useEffect`), then mount `<ApiClientProvider value={client}>`. After the first successful call, auto-reconnect handles drops, so no reconnect loop of your own is needed. The backoff is linear: attempt n waits n × `reconnectInterval`, capped at `reconnectMaxInterval` — 1s, 2s, 3s, … 10s with the defaults (server `ServerOptions` push these to clients on connect). A handshake that hangs fails after `connectTimeout` ms (default 10000, 0 disables; the built-in WebSocket transport only — a custom `ClientTransport` must bound its own `connect()`). After the channel opens, the client waits for the server's `config` frame with no time limit, because the server sends it only after its connect hooks finish; if none has arrived after `connectTimeout`, `onConnectionError` gets one `network-error` that says so, and the client keeps waiting (the error is cleared once it connects; while overdue, `reconnectNow()` or a page wake drops the socket and starts a fresh attempt). `refreshAuth()` before the `config` frame rejects.

`connect()` is cheap and idempotent — a no-op while connected/connecting, and an immediate attempt otherwise, **including while a reconnect backoff is pending** (the backoff is abandoned rather than waited out). Call it whenever the connection needs to be live (after signing in, on resume) rather than caching an "already connected" flag: such a flag skips the call exactly when the socket has since dropped, and nothing opens a new one — the symptom is a UI that waits with no `/ws` request in the network panel. `client.reconnectNow()` is the same thing without the connected/connecting no-op; reach for it only when a socket the runtime left half-open still reports `'connected'`. Neither drops subscriptions or rejects in-flight requests, unlike `disconnect()` + `connect()`.

**StrictMode rule (#283):** create + `connect()` fire-and-forget + provide the client **synchronously**. Never gate rendering on the connect promise (`connect().then(() => setClient(c))` / `setConnected(true)`) — StrictMode's double mount can leave a disconnected client in the tree and the UI waiting forever. Requests buffer while connecting, so render immediately and show a slim banner driven by `useConnection()` instead of unmounting the app.

**Short-lived tokens (Clerk etc.):** `getConnectParams: async () => ({token: await getToken({skipCache: true})})` — resolved on *every* connection attempt (initial, auto-reconnect, rejection retry, page wake) with a static base URL; a URL *function* has the same per-attempt guarantee. A plain string URL freezes the token. `reconnectOnRejected: {delayMs, maxAttempts} | true` retries a rejected connection instead of treating it as terminal. See `docs/auth.md`.

Custom transport: `new ApiClient('bridge:', { transport: myClientTransport })` — any object implementing the exported `ClientTransport` interface (`connect(url, onMessage, onClose)`, `send(message)`, `disconnect()`, `isConnected()`). Deliver inbound protocol messages to `onMessage` as JSON strings, including the server's first frame, `config`: the client sends nothing until it arrives, and reports one `network-error` if it hasn't after `connectTimeout`. `ServeStream` sends it once per stream, so a bridge that outlives client reloads must replay it on every `connect()`. Call `onClose` exactly once per established connection; instances must be reusable across reconnects. Optional `setMaxMessageSize(limit)` receives the server's `maxMessageSize`; `send()` should then throw `MessageTooLargeError` for a larger frame. A throwing `send()` fails only the call that built the frame.

### 5. Progress & Tasks
- Simple: `aprot.Progress(ctx).Update(current, total, message)`.
- Hierarchical: `tasks.SubTask(ctx, title, fn)`.
- Server-wide: `tasks.StartTask[Meta](ctx, title, tasks.Shared())`. Start it on `context.WithoutCancel(ctx)` for a fire-and-forget task that outlives the handler — then the goroutine must finish it via `task.Close()` / `task.Fail()` / `task.Err()`.
- Enable: `tasks.Enable(registry)` before generation/serving. `tasks.EnableWithMeta[MyMeta](registry)` additionally types the generated `TaskNode.meta` / `SharedTaskState.meta` fields as `MyMeta`'s TS interface (declared in `tasks-handler.ts`, re-exported from `tasks.ts`), so client code reads `task.meta?.field` without casts. With plain `Enable`, `meta` is `unknown`. Codegen-only; the wire format is identical.
- Lifecycle middleware (opt-in): `tasks.Enable(registry, tasks.WithTaskMiddleware(mw))`.
  - `TaskMiddleware = func(ctx context.Context, info TaskInfo, next func(context.Context) error) error` — same shape as `aprot.Middleware`. Decorate ctx, call next, observe err. The decorated ctx propagates to the task body and all nested subtasks.
  - `TaskInfo`: `{ID, Title, ParentID string}` (ParentID empty for root tasks).
  - For scope-based tasks (`SubTask`, `SharedSubTask`) the middleware runs synchronously around fn. For manual-lifecycle tasks (`StartTask`, `OutputWriter`, `WriterProgress`, `Task.SubTask`, `TaskSub.SubTask`) the middleware runs in a dedicated goroutine; `next()` blocks until `Close`/`Fail` is called on the returned task handle. Cancellation surfaces as `err.Error() == "canceled"`.
  - Subtasks created via `Task.SubTask` (no ctx parameter) inherit the parent's middleware ctx, so logger decorations chain through nested calls.
- Cancel is owner-only by default: `tasks.CancelSharedTask(ctx, id)` (and the generated `CancelTask` handler) cancels only the caller's own task; others get `CodeForbidden` with the same "task not found" message a missing task returns (anti-probing).
  - **Ownership is matched on the address** (`aprot.UserID(ctx)`) when the owner authenticated, and on the creating connection when it did not. So cancel rights survive a reconnect and work from REST/MCP, and this is the same rule clients see as `SharedTaskState.IsOwner` — a rendered cancel button is never refused. (Before #335 the snapshot matched by user and the cancel matched by connection, so a reconnected owner saw the button and got `CodeForbidden`.)
  - Override with `tasks.Enable(reg, tasks.WithCancelAuthorizer(fn))`, where `fn = func(ctx context.Context, t tasks.TaskCancelInfo) error` — return nil to allow, `aprot.ErrForbidden(...)` to deny. It runs on **every** transport, including connectionless ones.
  - `TaskCancelInfo`: `{ID, Title string; OwnerConnID uint64; OwnerUserID string}` (`OwnerUserID` is `""` if the owner was unauthenticated; `OwnerConnID` is `0` if it had no connection). Read the caller from `aprot.PrincipalFrom(ctx)` for authorization and `aprot.UserID(ctx)` for the address — not from `aprot.Connection(ctx)`, which is nil over REST and MCP.
- **`SharedTaskState` carries two flags, and they are not interchangeable.** `isOwner` is per user and is the authorization input the cancel policy reads. `startedHere` is per connection: true only on the connection that made the call, so a second browser window of the same user gets `isOwner: true, startedHere: false`. Use `startedHere` for UI that reacts to the call itself, such as opening a progress dialog, and `isOwner` for anything about rights. A reconnect gets a new connection ID and so clears `startedHere`; that is why it must never gate a permission. Sub-tasks report both as false.
- Clients hydrate via the generated `ListTasks` handler: `TaskStateEvent` only fires on lifecycle changes, so a client mounting mid-task sees nothing until the next one. The React `useSharedTasks` hook calls `ListTasks` on mount and every reconnect, and holds state in one store per client (not per hook instance). The server also pushes `TaskStateEvent` on connect even with zero tasks, so a reconnecting client clears stale state.
- **The task manager belongs to the `Server`, not the connection** (#335). A **shared** task started over REST/MCP registers with the manager and broadcasts to socket watchers exactly like one started over a socket; owner address comes from `aprot.UserID(ctx)`, owner conn ID is `0`. A connection decides *delivery*, never registration — no connection means no pushes, and nothing fakes one. The request-scoped caller gets the task ID back and follows it via the `ListTasks` RPC, which answers on every transport. **Lifetime trap:** a request-scoped request ends when its response is written, so a shared task meant to outlive the call must start on `context.WithoutCancel(ctx)` — otherwise it is canceled the moment the tool call returns.
- `StartTask` never returns nil. A **request-scoped** task (no `Shared()`) has no channel on REST/MCP, so it returns a no-op `*Task`: `Progress`/`Output`/`SetMeta`/`Close` are safe but undelivered. Same for any transport when the task system is not enabled.

**Cross-path invariants are tested as a matrix.** `matrix_test.go` (rows: invariants) and `matrix_paths_test.go` (columns: dispatch paths) assert every cross-path rule on every path — socket unary, socket streaming, subscribe-first-run, server-driven refresh, REST-attached, MCP, REST-serverless. If you add a dispatch path, add one `dispatchPath`; if you add a rule that must hold everywhere (middleware order, panic policy, principal, connection presence, address, tasks, refresh triggers), add one `invariant`. A cell that genuinely cannot hold returns a **reason** from `skip` — never omit it; `TestInvariantMatrixIsComplete` prints every skip and counts the cells, so a gap is a visible decision. This exists because every incident on 2026-08-19 (#321, #322, #325, #326, #335, #337) was one invariant installed at one seam and missing at another.

## Handlers

### Signatures
```go
func (h *H) CreateUser(ctx context.Context, req *CreateUserRequest) (*User, error)
func (h *H) DeleteUser(ctx context.Context, id string) error                      // void
func (h *H) ListUsers(ctx context.Context) ([]User, error)                        // no params
func (h *H) Add(ctx context.Context, a int, b int) (*SumResult, error)            // arbitrary params
```

### Streaming (`iter.Seq` → `AsyncIterable`)
```go
func (h *H) ListUsers(ctx context.Context) (iter.Seq[*User], error) {
    return func(yield func(*User) bool) {
        for cursor.Next(ctx) {
            var u User
            cursor.Scan(&u)
            if !yield(&u) { return } // client canceled
        }
    }, nil
}
```
Streaming handlers cannot be exposed via REST (panics at registration). Socket transports only. A stream started while the client is connecting/reconnecting waits for the connection (bound it with `signal`); one running when the connection drops fails and is not resumed. To observe real stream end from middleware, use `aprot.OnStreamComplete(ctx, fn)` — it fires once with `(err, items)`.

**Chunked delivery (#239):** by default each yielded item is one wire frame. `aprot.ServerOptions{StreamChunking: &aprot.StreamChunking{MaxItems: 128, MaxBytes: 64 << 10, MaxDelay: 20 * time.Millisecond}}` batches consecutive items into `stream_chunk` frames — flushed when *any* threshold is hit; `MaxDelay` bounds added latency for slow producers. `&aprot.StreamChunking{}` = all defaults; nil = disabled (per-item frames). Transparent to the generated `AsyncIterable`, but requires a client generated from the same aprot version (older clients don't know `stream_chunk`). Server-wide, applies to all streaming handlers.

### Binary Blob responses (#238)
```go
func (h *H) GetAvatar(ctx context.Context, userID string) (aprot.Blob, error) {
    return aprot.Blob{ContentType: "image/png", Data: pngBytes}, nil
}
```
Return `aprot.Blob` / `*aprot.Blob` as the **top-level result** and the generated method is typed `Promise<Blob>`, resolving a DOM `Blob` on every transport: WS sends a raw binary frame (no base64); a client that declined binary, and the byte-stream transport, fall back to a `{"$blob": {contentType, data}}` JSON envelope that the client converts back automatically. Subscription refreshes (`subscribeGetAvatar`, `useGetAvatar`) also deliver `Blob`s. Opt-in only: a plain `[]byte` result stays a base64 string, and a `Blob` nested in a struct, streamed, or used as a param travels as JSON `{ contentType?: string; data: string }`. Do not name your own generated type `Blob` — the DOM type is used verbatim.

**Non-generated WS clients must decode the binary frame** (`[4-byte BE header length][JSON header][raw payload]`, header `{version, type, id, contentType}`) — a client that handles only text frames drops `Blob` responses silently, so the call hangs forever with no server-side trace, and `Blob` subscriptions just stop refreshing. Format spec + reference decoder: `docs/binary-frames.md`.

**Opting out (#279):** dial with `?binary=0` (`wss://host/ws?binary=0`) and that connection gets `Blob` results as the JSON `$blob` envelope instead — same shape the byte-stream transport uses, costs base64 inflation. Values `1/true/yes/on` and `0/false/no/off`, case-insensitive; anything else fails the upgrade with `400` (a typo must not silently restore the hang). The `config` frame now carries `binaryFrames: bool` (always emitted, `false` on the byte-stream transport) so a client can confirm the negotiated mode before its first call; a missing field means a server predating the negotiation. Generated TS clients always take binary and need no changes.

## Input Transformation

`transform:"…"` ops run after JSON decoding, before validation. Statically checked at `Register` time.

```go
type SignupRequest struct {
    Email    string   `json:"email"    transform:"trim,lowercase" validate:"required,email"`
    Username string   `json:"username" transform:"trim"            validate:"required,min=3"`
    Slug     string   `json:"slug"     transform:"trimleft=/,lowercase"`
    Tags     []string `json:"tags"     transform:"trim,removeempty"`
}
```

Ops: `trim`, `trimleft[=cutset]`, `trimright[=cutset]`, `uppercase`, `lowercase`, `removeempty` (`[]string` only). Applies to `string`, `*string`, `[]string`, and recurses into nested structs/slices.

## Request Validation

Opt in per registry. Failures surface as `CodeValidationFailed` with structured `[]FieldError` payload — TS client exposes via `ApiError`.

```go
type CreateUserRequest struct {
    Name  string `json:"name"  validate:"required,min=2,max=100"`
    Email string `json:"email" validate:"required,email"`
    Age   int    `json:"age"   validate:"gte=13,lte=120"`
}

registry.Register(&Handlers{})
registry.SetValidator(aprot.NewPlaygroundValidator())
```

`Zod: true` in `GeneratorOptions` mirrors these rules into a `*.schema.ts` file per group.

## Middleware

```go
func MyMiddleware() aprot.Middleware {
    return func(next aprot.Handler) aprot.Handler {
        return func(ctx context.Context, req *aprot.Request) (any, error) {
            res, err := next(ctx, req)
            return res, err
        }
    }
}

server.Use(MyMiddleware())                          // all handlers
registry.Register(&AdminHandlers{}, AuthMiddleware()) // group-only
```

For streaming handlers, `next()` returns as soon as the iterator is constructed — register a completion callback for real end-of-stream observability:

```go
aprot.OnStreamComplete(ctx, func(err error, items int) {
    log.Printf("stream done: items=%d err=%v", items, err)
})
```

`OnStreamComplete` is a no-op on unary contexts, so the same middleware works for both kinds.

### Logging request params

`req.Params` is the raw JSON wire payload (`jsontext.Value`) — log it directly with `%s`. Two pitfalls:

- **Secrets leak.** Login / API-key / token handlers will dump plaintext credentials unless you redact.
- **Params are positional.** Wire format is a JSON array `[arg0, arg1, ...]` in source order. For `Login(username, password string)` the wire is `["alice","hunter2"]` — no `password` key to match on, so key-based redaction doesn't help. Use a method skip list instead.

The vanilla example ships a reference logger with both strategies — copy it as a starting point:

```go
// example/vanilla/api/middleware.go
server.Use(api.LoggingMiddleware(api.DefaultLoggingOptions()))

// or customize:
server.Use(api.LoggingMiddleware(api.LoggingOptions{
    LogParams:   true,
    RedactKeys:  []string{"password", "token", "secret", "api_key", "authorization"},
    SkipMethods: []string{"PublicHandlers.Login"}, // entire params hidden
    MaxParamLen: 1024,
}))
```

Behavior: `RedactKeys` matches object keys case-insensitively and recurses into nested objects/arrays, replacing the value with `"[REDACTED]"`. `SkipMethods` (fully-qualified `Struct.Method`) replaces the entire params field with `[REDACTED]`. `MaxParamLen` truncates over-long JSON with `...(truncated)`. The zero `LoggingOptions{}` (or no arg) keeps the original method/duration-only line.

## Connection Lifecycle

```go
server.OnConnect(func(ctx context.Context, conn *aprot.Conn) error {
    session, err := validateSession(conn.Info().Cookies)
    if err != nil {
        return aprot.ErrConnectionRejected("invalid session")
    }
    conn.SetUserID(session.UserID) // address: where to reach this user
    conn.SetPrincipalProvider(func(ctx context.Context) (any, error) {
        return lookupUser(ctx, session.UserID) // identity: who is asking
    })
    return nil
})
```

`Conn` exposes:
- `Info()` — HTTP request snapshot at connection time.
- `Set(key, val)` / `Get(key)` / `Load(key)` — per-connection state.
- `SetUserID(id)` / `UserID()` — push routing **address** (not a security boundary; authorize on `aprot.PrincipalFrom(ctx)`). Don't stash a principal via `Set(key, val)`: it's invisible to `PrincipalFrom` and freezes identity for the connection's lifetime, so revocation waits for a reconnect and server-driven refreshes re-run against the stale snapshot. Use `SetPrincipalProvider`.

Server-side eviction: `server.DisconnectUser(userID) int` gracefully closes every connection associated with a user id (close frame where supported, in-flight requests canceled with `ErrConnectionClosed`, disconnect hooks run via the normal teardown path) and returns the number closed — `0` for unknown ids, safe for concurrent use. Use it when removing a user or revoking access so an already-authenticated socket can't linger.

Inside handlers: `conn := aprot.Connection(ctx)`.

## Push Events

```go
registry.RegisterPushEventFor(&PublicHandlers{}, UserCreatedEvent{})
server.Broadcast(&UserCreatedEvent{ID: "1"})
server.PushToUser("user_123", &NotificationEvent{Message: "hello"})
```

`Broadcast`, `PushToUser` and `conn.Push` wait for room when a connection's send buffer is full. A WebSocket connection that writes no frame for `ServerOptions.PushTimeout` (default 5s, `-1` disables) during that wait is closed, and the client reconnects and re-subscribes. So a client that stops reading holds up a broadcaster once, for `PushTimeout`; a client that keeps reading stays connected and the push waits its turn. The byte-stream transport ignores `PushTimeout`.

Event name on the wire is the Go type name. Subscribed via the generated per-event hook (React) or the `onUserCreatedEvent`-style standalone (vanilla) — generated names match the Go event type name exactly.

## Subscription Refresh

Push fresh query results to subscribed clients when related data changes.

```go
// Query handler — declare the trigger keys this query depends on.
func (h *H) ListUsers(ctx context.Context) ([]User, error) {
    aprot.RegisterRefreshTrigger(ctx, "users")
    return h.db.ListUsers(ctx)
}

// Mutation handler — fire keys to refresh subscribed clients.
func (h *H) CreateUser(ctx context.Context, req *CreateReq) (*User, error) {
    user, err := h.db.CreateUser(ctx, req)
    if err != nil { return nil, err }
    aprot.TriggerRefresh(ctx, "users")
    return user, nil
}
```

- Keys passed to one call form one composite key: `TriggerRefresh(ctx, "photos", folderID)` refreshes subscriptions that registered `("photos", folderID)`, not those that registered `"photos"` alone. Fire distinct keys with one call each.
- `TriggerRefresh` batches and dedupes within a request, so a subscription matched by several calls re-runs once.
- `TriggerRefreshNow` flushes immediately (use in long-running handlers between observable state transitions).
- `Server.TriggerRefresh(keys...)` for background goroutines / cron / webhooks — flushes immediately, no request context required.
- `RegisterRefreshTrigger` is a no-op outside subscribe; package-level `TriggerRefresh` is a no-op outside a request context.
- `TriggerRefresh`/`TriggerRefreshNow` work on every transport — a REST or MCP mutation (or a direct `Server.Invoke`) refreshes subscribed socket clients, provided a `Server` was built from the same registry.
- Cost: an idle subscription is a small map entry on the server (no goroutine, no timer). Each matching trigger re-runs its handler, so the cost is fan-out × handler cost. Only the first run of a subscribe takes a request slot (`MaxConcurrentRequests`, 256 per connection); the generated client keeps about 64 subscribe frames waiting for their first answer and queues the rest, so hundreds of subscriptions (and the resubscribe after a reconnect) stay well under it (calls and streams share the limit).

### Subscription patches (#237)

`TriggerRefresh` re-sends the **full result** on every fire — O(list) per keystroke on big collections. `PatchSubscription` pushes O(patch) instead:

```go
func (h *H) SetRating(ctx context.Context, id string, rating int) error {
    h.store.SetRating(id, rating)
    return aprot.PatchSubscription(ctx, RatingPatch{ID: id, Rating: rating}, "photos") // patch first, then key parts
}
```

Client opts in by providing a reducer — that's also what declares patch support to the server (without one, the server falls back to a full refresh automatically):

```typescript
// React (cached): patch is applied to the shared cache snapshot — every component sees it.
const { data } = useListPhotos({ applyPatch: mergeByKey('id') });
// Wrapped results:
useListPhotos({ applyPatch: (data, patch) => ({ ...data, photos: mergeByKey('id')(data.photos, patch) }) });
// Vanilla: 5th arg of generated subscribe functions.
subscribeListPhotos(client, cb, onErr, { onPatch: (patch) => { /* fold into local state */ } });
```

- `mergeByKey('id')` = shallow-merge patches (`{id, ...fields}`, single or array) into a keyed array; unmatched keys ignored.
- Reducers must be pure (return a new value). Patches are delivered immediately, not batched; a patch may arrive before the mutation's own response settles.
- Patches are for in-place updates only — fire `TriggerRefresh` for structural changes (add/remove items).
- `Server.PatchSubscription(patch, keys...)` for out-of-request callers; returns error only if the patch fails to marshal.
- `useQuerySuspense` and clients without a reducer stay on the full-refresh path; `Observer.PatchFanout(key, patched, refreshed)` reports the split.

## REST + OpenAPI

```go
registry.Register(&UserHandlers{})       // WebSocket only
registry.RegisterREST(&TodoHandlers{})   // REST only
registry.RegisterMCP(&AssistantTools{})  // MCP tools only (curate with EnableMCP)
registry.Register(&BothHandlers{})       // WebSocket...
registry.EnableREST(&BothHandlers{})     //   ...and also REST

http.Handle("/api/", aprot.NewRESTAdapter(registry))

oag := aprot.NewOpenAPIGenerator(registry, "My API", "1.0.0")
spec, _ := oag.Generate()                // or oag.GenerateJSON()
```

HTTP method/path derive from method name (e.g. `CreateUser` → `POST /users/create-user`). Streaming handlers cannot be REST-exposed (panic at registration). Doc comments on handlers/structs/fields flow into OpenAPI `summary`/`description`/JSON Schema.

REST requests run the same request pipeline as the socket via `Server.Invoke` (the transport-agnostic entry point — custom transports can call it directly): `HandlerInfoFromContext`/`RequestFromContext` are populated for middleware, server middleware (`server.Use`) applies to REST too, and `TriggerRefresh` from a REST handler refreshes socket subscribers (all needs a `NewServer` built from the same registry; REST itself cannot subscribe).

On request-scoped transports (REST, MCP) `aprot.Connection(ctx)` is nil — connection presence means "socket", not "authenticated"; never gate auth on it. A wrapper that authenticates a request itself can attach a detached connection: `server.NewDetachedConn()` returns a `*Conn` with no socket (value store + `SetUserID`/`UserID` work, excluded from push fan-out, sends fail with `ErrDetachedConn`, no cleanup needed) and `aprot.WithConnection(ctx, conn)` attaches it. `conn.Detached()` reports whether a transport is behind the conn, so code that can push *or* return a payload branches up front instead of catching `ErrDetachedConn` (`conn != nil && !conn.Detached()` = live socket). Transport question only: detached conns carry no auth state and aprot exports no connection-level auth accessor — authorize on `PrincipalFrom(ctx)` (#342).

## MCP (Model Context Protocol)

> **Experimental.** The `aprot/mcp` adapter's API may change without notice and without a breaking-change entry until the first real consumer arrives; the MCP spec churns and the adapter pins revision `2025-06-18`. The handlers it serves are **not** experimental — only the adapter's own surface is. It is kept because it is the second consumer of the request-scoped dispatch seam (REST alone let that seam drift REST-shaped for releases), and the invariant matrix exercises it in CI. That coverage is the keep-condition; see `docs/scope.md`.


Per-method opt-in mirroring REST; serve with the `aprot/mcp` subpackage:

```go
registry.EnableMCP(&TodoHandlers{}, aprot.MCPOptions{Tools: map[string]aprot.MCPTool{
    "ListTodos":  {ReadOnly: true, Idempotent: true},          // hints → MCP tool annotations
    "CreateTodo": {Description: "Add a todo item."},           // else godoc is the description
    "DeleteTodo": {Name: "remove_todo", Destructive: true},    // else name is todo_handlers_delete_todo
}})
http.Handle("/mcp", mcp.NewAdapter(server, mcp.Options{ServerName: "todos"}))
```

- Adapter is a stateless `http.Handler` (Streamable HTTP POST: `initialize`, `ping`, `tools/list`, `tools/call`); dispatch goes through `Server.Invoke`, so middleware, auth and refresh triggers behave like every other transport. Tool calls carry no connection (`aprot.Connection(ctx)` is nil, as on REST) unless the caller's wrapper set one via `aprot.WithConnection`.
- Input schema: single-struct-param handlers take the struct as the arguments object; otherwise one named property per parameter. Built by `Registry.SchemaFor(reflect.Type)` (public: inline JSON Schema with enums, embedded flattening, `validate` constraints, godoc descriptions).
- Handler errors → tool result with `isError: true`; bad arguments/unknown tool → JSON-RPC `-32602`. Streaming handlers cannot be MCP tools (panic at EnableMCP).
- Works with every registration mode. `RegisterMCP(&h, mw...)` + `EnableMCP` = MCP-only group: no WS dispatch, no REST routes, no OpenAPI, no generated TS client — the mode for curated model-facing tool groups. `mcp.NewAdapter` panics if a `RegisterMCP` group has no tools enabled (it would be reachable nowhere).
- The TS generator emits socket-reachable groups only: `RegisterREST`-only and `RegisterMCP` groups are skipped (their socket calls could never succeed).
- Deployed binaries have no source for godoc extraction: `aprot.GenerateSourceDocsGo(registry, pkg)` emits a committed Go file whose `RegisterSourceDocs(r)` bakes docs in (feeds OpenAPI + REST param names + MCP).
- Generators (`GenerateSourceDocsGo`, TS `Generator`, `GoGenerator`) return an error when a handler group's source isn't on disk — never silently empty docs/`arg0` params. `-trimpath` builds work: `<module>/<dir>` paths resolve via go.mod/go.work walk-up, `<module>@<version>/<dir>` via `go list`. Runtime extraction (MCP/REST/OpenAPI without baked docs) stays best-effort; `OpenAPIGenerator` counts as runtime, so for a build-time spec call `RegisterSourceDocs(r)` first.

## Error Handling

### Server-side
```go
return aprot.ErrUnauthorized("invalid token")     // -32001
return aprot.ErrForbidden("access denied")        // -32003
return aprot.ErrInvalidParams("name required")    // -32602
return aprot.ErrInternal(err)                     // -32603

registry.RegisterError(sql.ErrNoRows, "NotFound") // → ApiError.isNotFound() in TS
```

A handler result that can't be JSON-encoded (e.g. `NaN`/`Inf` floats) becomes a `-32603` internal error response instead of a silently dropped frame; error/stream-end frames with an unencodable `Data` payload are resent without the payload.

### Client-side: `ApiError` vs `ConnectionError`
Two distinct error types on the generated TS client:

- **`ApiError`** — structured server-side error response. Has `.code`, `.message`, optional `.data`. Helpers: `err.isNotFound()`, `err.isUnauthorized()`, etc. Validation failures arrive here with `CodeValidationFailed` and `data: FieldError[]`.
- **`ConnectionError extends Error`** — connection-level failure. Has `.reason` for switching on user-facing UI:

  | reason            | meaning                                                                      |
  | ----------------- | ---------------------------------------------------------------------------- |
  | `offline`         | `navigator.onLine` was false at failure time                                 |
  | `server-rejected` | server sent `ApiError` with code `ConnectionRejected`, or first-message `auth_error`; original on `.cause` |
  | `server-closed`   | clean post-upgrade close; `.closeCode` and `.closeReason` carry CloseEvent   |
  | `network-error`   | pre-upgrade failure or close code 1006 (refused/unreachable/TLS/HTTP error); also a handshake that exceeded `connectTimeout` |
  | `connect-params-failed` | URL function / `getConnectParams` threw before any transport activity (token fetch failed); thrown error on `.cause`; reconnect backoff still applies |
  | `manual`          | caller invoked `client.disconnect()`                                         |

In-flight requests reject with a `ConnectionError` when the connection drops; calls issued while disconnected reject with the most recent one. Use:
```ts
client.onConnectionError(err => showBanner(err.reason));
const last = client.getLastConnectionError(); // or null
```
**`MessageTooLargeError extends Error`** — the client refused a request, stream, or subscription locally because its frame is larger than the `maxMessageSize` from the server's `config` frame. Has `.size` and `.limit` (bytes of UTF-8 JSON). Only that call fails; the connection stays up (sent, the frame would make the server close the socket and fail every call on it). An oversized subscription gets the error via `onError` and is dropped. The client sends nothing on a connection until its `config` frame arrives (it waits for it with no time limit), so every frame, including calls queued while reconnecting, is checked against the limit of the server it goes to (absent = no check). The check lives in the transport: `WebSocketTransport.send` serializes once and throws `MessageTooLargeError`; a custom `ClientTransport` opts in with `setMaxMessageSize(limit)`.

The `'server-rejected'` bucket is also surfaced via the older `onConnectionRejected` `ApiClientOption` callback (kept for backward compatibility). A rejection is **terminal by default** (stops auto-reconnect — correct for a real sign-out); `reconnectOnRejected: {delayMs, maxAttempts} | true` opts into retrying it (expired token / propagation lag / clock skew), and `disconnect()` cancels a pending retry. `client.getLastRejection()` returns the rejection's `ApiError` (null after the next successful connect) and, unlike `getLastConnectionError()`, is not overwritten by later transport failures — that's the "session expired" vs "server unreachable" distinction.

## TypeScript Hooks (React Output)

aprot generates one hook per handler named after the handler itself: `useXxx()` for query/subscription handlers **and** stream handlers (e.g. stream handler `Numbers` → `useNumbers()`), plus `useXxxEvent()` for push events (named after the Go event type, e.g. `UserCreatedEvent` → `useUserCreatedEvent()`). There is **no per-handler mutation hook** — call the generated async function directly, or use the query hook's `mutate(action)` helper to compose a mutation with a refetch.

All hooks require a manually connected client: `client.connect()` must have been called (see Quickstart §4 — `<ApiClientProvider>` does not connect for you).

```tsx
import {
  useListUsers, useGetUser, createUser, deleteUser,
  useUserCreatedEvent,
} from './api/handlers';
import { useNumbers } from './api/streaming-handlers';
import { useApiClient } from './api/client';

const { data, isLoading, error, refetch, mutate, cancel } = useListUsers();
const { data: user } = useGetUser(userId);                          // re-fetches when userId changes

const { items, done, error, isLoading, restart, cancel } = useNumbers(10, 100);
const { lastEvent, events, clear } = useUserCreatedEvent();
```

### How to perform a mutation

Two patterns. Pick by intent.

**Pattern 1 — query-scoped `mutate(action)` (refetch on completion).** Every `useXxx()` query hook returns a `mutate` helper that accepts either a `Promise` or a `(client: ApiClient) => Promise<unknown>` thunk. It runs the action, captures any thrown error in `error`, and refetches this query on success — sharing the query's `isLoading` / `error` state. Use this whenever a mutation should refresh the list it lives next to:

```tsx
import { addTodo } from './api/todos';

function TodoList() {
  const { data, mutate, isLoading, error } = useListTodos();

  return (
    <>
      <button
        disabled={isLoading}
        onClick={() => mutate((client) => addTodo(client, { title: 'Buy milk' }))}
      >
        Add
      </button>
      {error && <p>{error.message}</p>}
      <ul>{data?.todos.map(t => <li key={t.id}>{t.title}</li>)}</ul>
    </>
  );
}
```

`mutate` accepts the action as `(client) => Promise<unknown>` so you don't need to call `useApiClient()` separately at the call site — the hook injects its own client. A bare `Promise<unknown>` is also accepted when you've already started the work (e.g. `mutate(Promise.all([…]))`).

Server-side `aprot.TriggerRefresh(...)` already pushes refreshed data to subscribed queries, so for many flows you don't *need* the explicit refetch. Reach for Pattern 1 specifically when you want the same component's loading state to cover both the mutation and the refresh.

**Pattern 2 — raw async function via `useApiClient()`.** Generated standalone functions throw on failure (`ApiError` for protocol-level errors, `ConnectionError` for transport-level). Use them when there is no query context (no list to refetch), or when you need conditional try/catch logic:

```tsx
import { useApiClient, ApiError } from './api/client';
import { addTodo } from './api/todos';

function AddTodoButton() {
  const client = useApiClient();
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<Error | null>(null);

  const onClick = async () => {
    setIsLoading(true);
    setError(null);
    try {
      await addTodo(client, { title: 'Buy milk' });
    } catch (err) {
      setError(err as Error);
      if (err instanceof ApiError && err.isValidationFailed()) {
        // field-level UI
      }
    } finally {
      setIsLoading(false);
    }
  };

  return <button onClick={onClick} disabled={isLoading}>Add</button>;
}
```

You manage `isLoading` / `error` / `AbortController` yourself. The trade-off is honest: the generated function is a typed `Promise<TRes>` that resolves with the actual value or throws — no hidden state machine.

**Pattern 3 — global error capture with `<ApiClientErrorProvider>`.** Drop in a provider, read errors from `useApiClientError()`. The client reports its own failures — every failed `request` / `subscribe` / `requestStream` is announced through `client.onRequestError`, and the provider subscribes to that. Generated hooks (`useQuery`, `mutate`, `useStream`) surface here without per-hook wiring, and so does a module that imports the client directly and never touches React: reporting belongs to the client, not to how you obtained it.

```tsx
import {
  ApiClient, ApiClientProvider, ApiClientErrorProvider, useApiClientError,
} from './api/client';

function App() {
  return (
    <ApiClientProvider value={client}>
      <ApiClientErrorProvider>
        <ErrorBanner />
        <Page />
      </ApiClientErrorProvider>
    </ApiClientProvider>
  );
}

function ErrorBanner() {
  const { error, source, clear } = useApiClientError();
  if (!error) return null;
  const where = source ? `${source.struct}.${source.method}` : null;
  return (
    <div role="alert">
      {where ? <strong>Error in {where}: </strong> : null}
      {error.message} <button onClick={clear}>Dismiss</button>
    </div>
  );
}
```

`source: { struct, method } | null` is parsed from the wire name on the first dot — `'Todos.CreateTodo'` becomes `{ struct: 'Todos', method: 'CreateTodo' }`. It is `null` exactly when `error` is `null`. Wire names with no dot put the full string in `method` and leave `struct` as `''`.

Latest error wins (newer replaces older); `clear()` resets both `error` and `source` to `null`. The provider does **not** swallow — calls still throw, so `try/catch` and per-hook `error` fields keep working. Without an `<ApiClientErrorProvider>` above, nothing subscribes and `useApiClientError()` throws — adoption is fully opt-in.

**Pattern 3b — `client.onRequestError` (no React, works in vanilla output).** The mechanism behind the provider is public. `client.onRequestError((err, source) => ...)` fires for every failed call the client makes, receives the `{ struct, method }` source, returns an unsubscribe function, and supports multiple listeners. It is an observer, not a handler — the error is still thrown to the caller.

```ts
const stop = client.onRequestError((err, source) => {
  logger.warn(`${source.struct}.${source.method} failed: ${err.message}`);
});
```

### Migrating from `useXxxMutation()` (removed)

If your codebase still calls `useXxxMutation()`, see `MIGRATION_MUTATION_HOOKS.md` for an agent-runnable rewrite prompt. Quick summary: `useCreateUserMutation()` → either `useApiClient() + createUser(client, …)` (raw, throws) or `useListUsers().mutate((c) => createUser(c, …))` (refetch-after-mutation).

### React 19 Suspense — `useQuerySuspense`
Single generic hook; works with any generated query function. Opens a subscription, suspends until first response, swaps the promise on each push (no re-suspending).
```tsx
import { Suspense } from 'react';
import { useQuerySuspense } from './api/client';
import { listUsers, getUser } from './api/handlers';

function UsersList() {
  const data = useQuerySuspense(listUsers);   // no params
  return data.users.map(u => <li key={u.id}>{u.name}</li>);
}

function UserView({ id }: { id: string }) {
  const user = useQuerySuspense(getUser, id); // typed params
  return <h1>{user.name}</h1>;
}
```
Errors propagate to the nearest error boundary. Mutations stay on the generated async functions (or the query hook's `mutate` helper); streams stay on the generated stream hooks.

### Connection / loading hooks
```tsx
import { useConnection, useConnectionError, useConnectionRejection, useIsLoading } from './api/client';

const { isConnected, state, error, rejection } = useConnection(); // state: 'connecting' | 'connected' | 'reconnecting' | 'disconnected'
const err = useConnectionError();       // ConnectionError | null (same as client.getLastConnectionError())
const rejected = useConnectionRejection(); // ApiError | null — session expired vs server unreachable
const isLoading = useIsLoading();       // any in-flight request anywhere
```

### Generic primitives
```tsx
import { useQuery, useStream, usePushEvent } from './api/client';
```

### keepPreviousData outside hooks — `selectWithPreviousData`

`useQuery` defaults to `keepPreviousData: true` (opt out per hook with `{ keepPreviousData: false }`): on a params-keyed reload the hook keeps surfacing the previous data instead of flashing empty. The pure selector behind it is exported for hand-written stores (e.g. zustand outside React) that call the generated RPC functions imperatively:

```ts
import { selectWithPreviousData, type SubscriptionSnapshot } from './api/client';

const prev: { current: SubscriptionSnapshot<Draft> | null } = { current: null };
const effective = selectWithPreviousData(prev, { data, error, isLoading });
```

Invariant it centralizes: the returned snapshot carries the previous `data` through the null gap but the **current** `error`/`isLoading` flags — kept data never masks loading or error state. Don't re-derive this in store code; import it.

## Vanilla Output

Per-handler standalone functions plus `subscribe`/`unsubscribe` helpers for live data:

```ts
import { listUsers, subscribeListUsers, onUserCreatedEvent } from './api/handlers';

const users = await listUsers(client);
const unsub = subscribeListUsers(client, (next) => render(next));
const off = onUserCreatedEvent(client, (evt) => append(evt));
```

## Go Client (#399)

Runtime: `github.com/marrasen/aprot/client` (never imports the server package). Generator: `aprot.NewGoGenerator(registry).WithOptions(aprot.GoGeneratorOptions{OutputDir, PackageName, ImportTypes})` → one file, `client.gen.go`. The example lives in `example/react/goclient` (regenerated by `example/react/tools/generate`, drift-checked in CI).

```go
rc, err := client.Dial(ctx, "ws://host/ws", client.Options{AuthToken: tokenFn}) // or client.DialStream for ServeStream
api := goclient.New(rc)
defer api.Close()

u, err := api.Handlers.GetUser(ctx, id)                // unary
rows := api.StreamingHandlers.Numbers(ctx, 10, 0)      // *client.StreamResult[T]
for r := range rows.All() { ... }; err = rows.Err()    // early break cancels at the server
off := api.OnUserCreatedEvent(func(e goclient.UserCreatedEvent) { ... })

sub := api.Handlers.SubscribeGetUser(ctx, id)          // *client.Subscription[T]
defer sub.Close()                                      // ALWAYS: otherwise the server keeps re-running it
for v := range sub.C { ... }; err = sub.Err()          // or select over several subs
```

Rules agents get wrong:
- **Subscribe once, outside the `for`/`select`.** A `Subscribe…` call inside `select` opens a new subscription on every pass.
- **`C` holds one value; newest wins.** Each result is a full snapshot, so skipping is safe. Never assume every refresh is seen.
- **Errors.** A subscribe that fails closes `C` (`Err()` says why). A refresh error does **not** close it; see it with `client.OnError(fn)`. Server errors are `*client.Error`; test with `client.HasCode(err, code)`.
- **Reconnect.** Subscriptions resubscribe automatically onto the same `C`, about 64 waiting for their first answer at a time, so hundreds of subscriptions stay well under `MaxConcurrentRequests` (shared with calls and streams). In-flight calls and streams fail with `client.ErrConnectionLost` (not retried). Calls made while reconnecting wait, so pass a `ctx` deadline. A server rejection (connect hook error or bad token) stops the client: `Done()` closes and `Err()` reports it — unless `Options.ReconnectOnRejected` is set, which retries with a fixed delay (`Client.LastRejection()` reports the rejection meanwhile). A server requiring auth with no `AuthToken` set closes the client with `CodeAuthFailed`. Frames larger than the server's announced `MaxMessageSize` fail locally with `client.ErrMessageTooLarge`. `PingInterval` (default 30s) detects dead connections.
- **Patches.** `client.WithPatch(func(cur T, patch jsontext.Value) (T, error))` opts into `PatchSubscription`. Copy `cur`, never modify it in place.
- **Callbacks.** `OnStateChange` and push handlers run on their own goroutines and may call the client. `WithProgress`, `WithPatch` and `OnError` callbacks run on the read goroutine: keep them quick.
- **Generated types are wire-shaped copies:** same `json` tags, `sql.Null*` → pointer, `aprot.Blob` → `client.Blob`, custom-marshaler types → `string`/`bool`/`jsontext.Value`. Same type name from two packages → package-name prefix (`OtherItem`). List a third-party package in `ImportTypes` to use its types directly.
- **No gob, no second codec.** Ruled out in `docs/scope.md`; payload size is #398 (WebSocket compression).

## Cancel Causes

Inside a handler:
```go
cause := aprot.CancelCause(ctx)
switch {
case errors.Is(cause, aprot.ErrClientCanceled):    // AbortController.abort() / unmount
case errors.Is(cause, aprot.ErrConnectionClosed):  // client disconnected
case errors.Is(cause, aprot.ErrServerShutdown):    // server.Stop in progress
}
```

## SQL Nullable Types

Auto-mapped in TS generation and unwrapped at runtime:
- `sql.NullString` → `string | null`
- `sql.NullInt64`, `NullInt32`, `NullInt16` → `number | null`
- `sql.NullBool` → `boolean | null`
- `sql.NullFloat64` → `number | null`
- `sql.NullTime` → `string | null`
- `sql.Null[T]` (generic) → `T | null` — unwrapped at runtime for the common
  `T` (`string`, `int`, `int64`, `int32`, `int16`, `float64`, `bool`,
  `time.Time`); other instantiations fall back to the `{"V":…,"Valid":…}` object.

Zod schemas mirror these as `T.nullable()`.

Other type-mapping notes:
- Bare pointer `*T` (no `json:,omitempty`) → `T | null` (always sent; null when nil). `*T` with `omitempty` stays optional `?: T`.
- Fixed-size array `[N]T` → TS tuple `[T, T, ...]` for `N ≤ 16`, plain `T[]` above that. `[N]byte` (named or not) → `string` (base64 on the wire, like `[]byte`); a `json:",format:array"` tag forces the number-array shape and keeps the tuple. Zod schemas emit `z.tuple([...])` (or `z.array(...).length(N)` above the cap); OpenAPI emits `minItems`/`maxItems`.
- `map[bool]V` → `Partial<Record<"true" | "false", V>>` (boolean isn't a valid TS index type).
- `json.RawMessage` → `unknown`.
- `time.Duration` becomes `number` and is encoded as **int64 nanoseconds**, with no struct tag needed. json/v2 has no default representation for a duration, so aprot supplies one (`jsonv1.FormatDurationAsNano`) on every path it marshals. An explicit `format:` tag still wins: `sec` / `milli` / `micro` / `nano` stay `number`, and `units` ("1m30s") / `iso8601` ("PT1M30S") generate `string`. **Do not write `format:nano` by hand.** Until v0.61.0 aprot rejected a bare duration and demanded that tag; since Go 1.27, plain `encoding/json` rejects any struct holding a format-tagged field (the v1 API has no opt-in), so the tag breaks every consumer that also persists the type with `encoding/json`.
- Per-field `format:` tags work on every runtime marshal/unmarshal path (results, params, push/refresh payloads, stream items): aprot enables json/v2's format-tag support internally, so consumers don't need to. **Since v0.60.0 aprot marshals with the standard library's `encoding/json/v2` (Go 1.27+)**, not the `go-json-experiment/json` staging module — consumers writing custom marshalers import `encoding/json/v2` and `encoding/json/jsontext`. The staging module survives as a one-symbol dependency only because the `format:` tag stayed experimental and `encoding/json/v2` exports no constructor for the opt-in; the stdlib reaches it through a duck-typed interface it names after that module. Nothing about the wire format comes from it. aprot verifies at **package init** that the opt-in actually reaches the stdlib marshaler and panics with a fix hint if not — if you ever see that panic, a version of `go-json-experiment/json` resolved by your module graph no longer satisfies the stdlib's unexported marker interface; align it with aprot's required version or upgrade aprot.
- Field names and handler param names that aren't valid TS identifiers are quoted (`"my-field"`) or suffixed (`new_`) automatically. The same suffix is applied to generated function names, so a handler named `Delete` emits `export function delete_(...)` instead of the unparseable `delete`. The wire method (`Group.Delete`) is unaffected.

## Naming Plugins

Configure how generated TS names are formatted:
```go
gen.WithOptions(aprot.GeneratorOptions{
    OutputDir: "./client/api",
    Mode:      aprot.OutputReact,
    Naming:    aprot.DefaultNaming{FixAcronyms: true},
})
```

Built-in:
- `DefaultNaming{FixAcronyms: bool}` — kebab-case files, camelCase methods. `FixAcronyms` keeps acronym runs together (`BulkXML` → `bulk-xml`).
- `PreserveNaming` — keeps Go PascalCase names in TS.

Whatever a plugin returns, generated function names (methods, hooks, push handlers) are escaped with a trailing `_` if they collide with a TS reserved word — including strict-mode-only ones (`let`, `static`, `yield`, `await`), since generated modules are always strict.

Custom:
```go
type NamingPlugin interface {
    FileName(groupName string) string
    MethodName(name string) string
    HookName(name string) string
    HandlerName(eventName string) string
    ErrorMethodName(errorName string) string
}
```

## Graceful Shutdown

```go
ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()
server.Stop(ctx) // rejects new connections, waits for in-flight, runs OnDisconnect
```

Safe to call multiple times. In-flight handler contexts are canceled with `ErrServerShutdown`.

## Enums

```go
type Status string
const (
    StatusActive  Status = "active"
    StatusExpired Status = "expired"
)
func StatusValues() []Status { return []Status{StatusActive, StatusExpired} }

registry.RegisterEnumFor(&Handlers{}, StatusValues())
// or: registry.RegisterEnum(StatusValues()) for a shared enum
```

Struct fields with enum types generate as the TS union (not raw `string`/`number`).
