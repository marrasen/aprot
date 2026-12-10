# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This file was introduced at v0.44.0; for the history of earlier releases see the
[git tags](https://github.com/marrasen/aprot/tags) and GitHub releases.

## [Unreleased]

### Security

- **gorilla/websocket bumped to the commit that fixes GO-2026-6278.**
  v1.5.3 masked client frames with keys from `math/rand`, which are
  predictable; this affects the Go client (`aprot/client`). There is no
  tagged gorilla release with the fix, so aprot now requires
  `v1.5.4-0.20240701034025-d67f41855da4`, which also brings
  `golang.org/x/net`. That gorilla commit changes two server details: a
  request without an `Upgrade: websocket` header now gets 426 Upgrade
  Required instead of 400, and subprotocol negotiation picks the first
  match in the client's order instead of the server's. aprot uses neither
  subprotocols nor the 400 status.

## [0.67.0] - 2026-11-23

One client that stops reading no longer holds up `Server.Broadcast` for
`WriteTimeout`. A push now closes a WebSocket connection that writes no
frame for the new `PushTimeout`, 5 seconds by default (#423, #424). That is
**breaking** for `Conn.Push`, which used to wait without limit, and for an
`Observer` that implements the interface in full (see Changed).

The wire protocol and the TypeScript and Go clients are unchanged.

### Added

- **`ServerOptions.PushTimeout`.** How long a WebSocket connection may write
  no frame while a push waits for room in its send buffer. Default 5s; `-1`
  waits until `WriteTimeout` closes the connection, as before.
- **`Observer.SlowConsumerClosed`.** Fires when a connection is closed for
  reaching `PushTimeout`.

### Changed

- **Breaking: a push closes a WebSocket connection that writes no frame for
  `PushTimeout`** (#423). This covers `Server.Broadcast`,
  `Server.PushToUser` and `Conn.Push`, which used to wait without limit; the
  push returns `ErrConnectionClosed`. The client reconnects and
  re-subscribes; pushes sent while it was away are not replayed. Before, one
  client that stopped reading held up every `Broadcast` caller until
  `WriteTimeout` closed it, 30 seconds by default. A client that keeps
  reading stays connected, and the push waits its turn. Raise `PushTimeout`
  when one frame can take longer than that to send on your slowest
  link, or set `-1` for the old behaviour. The byte-stream transport ignores
  `PushTimeout`.
- **Breaking: `Observer` has a new method, `SlowConsumerClosed`.** An
  observer that embeds `NoopObserver` needs no change. One that implements
  the interface in full must add the method.

## [0.66.0] - 2026-10-28

The TypeScript client now refuses frames larger than the server's
`maxMessageSize`, so one oversized call fails on its own instead of closing
the connection and failing every call on it (#411, #413). To do this, the
client waits for the server's `config` frame before it sends anything. That
is **breaking** for a custom `ClientTransport` or test mock that never
delivers `config` (see Changed).

The Go server's behavior and the wire protocol are unchanged; Go
dependencies got minor and patch bumps. Regenerate TypeScript
clients to get the new behavior.

### Added

- **The TypeScript client enforces the server's `maxMessageSize`.** A
  request, stream, or subscription whose frame is larger than the limit in
  the server's `config` frame now fails locally with a new
  `MessageTooLargeError` (`size`, `limit`, in bytes of UTF-8 JSON). Before,
  the frame went out and the server closed the connection, failing every
  in-flight call and stream along with it. An oversized subscription reports
  the error through `onError` and is dropped instead of being retried on
  every reconnect. Servers that disable the limit, or predate the field, get
  no local check. The Go client already did this (`ErrMessageTooLarge`).
- **`ClientTransport.setMaxMessageSize`** (optional). The client passes it
  the server's `maxMessageSize`, and a transport that implements it throws
  `MessageTooLargeError` from `send()` for a larger frame. The built-in
  WebSocket transport does this, serializing each frame once. A `send()` that
  throws now fails only the call that built the frame, instead of leaving it
  pending.

### Changed

- **Breaking: the TypeScript client waits for the server's `config` frame
  before sending.** A custom `ClientTransport` or test mock that never
  delivers `config` now leaves `connect()` unresolved and every call queued.
  In v0.65.0 it worked. Forward that frame. A bridge that serves several
  client connections over one long-lived `ServeStream` must replay it to
  each of them.

  Calls, resubscribes, and streams queued while connecting or reconnecting
  go out once that connection's `config` frame has arrived, so they are
  checked against the limit of the server they go to. `connect()` resolves,
  and the state turns `connected`, at the same point: after the server's
  connect hooks have finished, not when the socket opens. Both server
  transports send `config` first on every connection they accept, after the
  connect hooks have run.

  The wait has no time limit, so a slow connect hook delays the connection
  instead of failing it. If no `config` frame has arrived after
  `connectTimeout`, `onConnectionError` gets one `network-error` that says
  so, and the client keeps waiting. That error is cleared from
  `getLastConnectionError()` when the frame arrives and the client connects.
  While the wait is overdue, `reconnectNow()`, the tab becoming visible, and
  the browser going online drop the waiting socket and start a fresh
  attempt, since that socket may have died without a close event.
  `refreshAuth()` before the `config` frame rejects; the handshake
  authenticates with `getAuthToken` once it arrives.
- **An auth failure raised on the client keeps its cause.** When
  `getAuthToken` fails, or the auth frame is larger than the server's
  `maxMessageSize`, the `AuthFailed` error reads `authentication failed:
  <cause>` instead of a bare `authentication failed`.
- **Abort listeners are removed when a call settles.** A request or stream
  that finishes, including a request buffered while connecting, no longer
  leaves its listener on the `AbortSignal`, so a signal shared by many calls
  does not collect them, and aborting it later sends no `cancel` for a
  finished request. A task request aborted or rejected while still buffered
  now removes its task-progress listeners, as a sent one does. A `cancel` or `unsubscribe` frame
  the transport refuses is dropped instead of throwing out of the abort
  listener or the unsubscribe call.

## [0.65.0] - 2026-10-03

Adds a Go client: a runtime package, `aprot/client`, and a generator,
`NewGoGenerator`, for typed calls, streams, push events, and live
subscriptions from Go. Removes the SSE transport, which is breaking (see
Removed for the migration steps, including an origin check that cookie-auth
apps need). Fixes a group of request-registration bugs in the server and
connection-lifecycle bugs in the TypeScript client.

The wire protocol only gained optional fields (`maxMessageSize` in the config
frame, `timeout` on the auth-timeout `auth_error`), so clients generated by
v0.64.0 keep working. Regenerate them to get the TypeScript fixes.

### Added

- **Go client** (#399). Go programs can now call an aprot server with typed
  calls, streams, push events, and live subscriptions, the same features the
  React hooks get. It has two parts:
  - `github.com/marrasen/aprot/client`, the runtime. It connects over a
    WebSocket (`client.Dial`) or a byte stream (`client.DialStream`, the
    `ServeStream` framing), does first-message auth, and reconnects on its
    own. It does not import the aprot server package.
  - `aprot.NewGoGenerator`, which generates a typed client package
    (`client.gen.go`) from a `Registry`. The generated types copy the wire
    shape of the server's types, so a client program never imports server
    code.

  A subscription delivers each result on a channel that holds one value,
  where the newest wins. It survives reconnects. Close it with
  `defer sub.Close()`, or the server keeps re-running the handler.

  The client also pings to detect dead connections (`PingInterval`), can
  retry a rejected reconnect (`ReconnectOnRejected`), and refuses a frame
  larger than the server accepts with `ErrMessageTooLarge` instead of losing
  the connection.

  The client speaks the existing JSON protocol. Gob was considered and ruled
  out; the reasons are in `docs/scope.md`. Smaller payloads are tracked as
  WebSocket compression (#398).

- **The config frame announces the server's `MaxMessageSize`**
  (`maxMessageSize`, in bytes), so a client can refuse an oversized frame
  locally. It is left out when the limit is disabled. Existing clients ignore
  it.

### Fixed

- **A client with hundreds of subscriptions no longer has some refused
  after a reconnect.** The server runs each subscription's first query in one
  of the connection's request slots, and refuses frames beyond
  `MaxConcurrentRequests` (256 by default) with `CodeTooManyRequests`. After a
  reconnect, the generated TypeScript client re-sent every subscription at
  once, so with slow enough queries some were refused, and their `onError`
  fired instead of data arriving. The same could happen when a page opened
  hundreds of subscriptions at once, or swapped one large set for another
  (a route change). The client now keeps about 64 subscribe frames waiting
  for their first answer and sends the rest as answers arrive. A subscription
  unsubscribed before its answer keeps its slot until the server replies (or
  10 seconds pass), because the server's slot stays busy until that handler
  returns.

- **The TypeScript client no longer sends frames before auth completes.**
  With an async `getAuthToken`, a request, subscribe or stream made while the
  token was loading went out before the auth frame. The server answered with
  an `auth_error`, which the client took as the answer to its own auth, so
  the connection was rejected. Requests and streams now wait for the
  connection to be ready, and subscriptions are sent when it is. A stream
  started while connecting or reconnecting now waits for the connection too,
  instead of failing at once. A close or `disconnect()` while the token is
  loading no longer leaves `connect()` hanging, and `disconnect()` followed by
  `connect()` in the same tick connects instead of staying disconnected.

- **A reused request ID can no longer make a request uncancellable.** The
  guard for a client reusing an in-flight request ID (#225) compared cancel
  functions by address, which is the same for every cancel function. When
  the shadowed request finished, it removed the new request's entry. The new
  request then ignored cancel and unsubscribe, was skipped on disconnect,
  was missing from `InFlightRequests`, and could stall `Server.Stop`. Through
  a refresh racing a re-subscribe, it could also leave a subscription running
  after the client unsubscribed. Entries are now matched by registration.

- **A server-driven refresh no longer cancels a re-subscribe in flight.** The
  client got a "request canceled" error for a subscription it never
  cancelled, and the re-subscribe's new params were lost. The refresh now
  waits: the re-subscribe runs it once it finishes, so a change that landed
  meanwhile still reaches the client.

- **A frame with an unknown method no longer cancels another request** that
  uses the same ID. It is rejected before it is registered.

- **A pending-auth timeout no longer reads as a rejected token.** When the
  server's `AuthTimeout` fired just as the client's auth frame arrived, the
  timeout's `auth_error` crossed it on the wire, and the client took it as
  the verdict on its token. It then stopped reconnecting for good, though the
  token was valid. The timeout's `auth_error` now carries `"timeout": true`,
  and the generated TypeScript client and the Go client treat it as a
  closing connection, not a rejection. Older clients ignore the field.

- **A client cancel is reported as `CodeCanceled`**, not as an internal
  error, when the principal provider returns the cancelled context's error.

- **The byte-stream transport enforces `MaxMessageSize` exactly.** It
  rejected a frame of exactly the limit, and a limit below 64 KiB was raised
  to 64 KiB. A frame of exactly the limit is accepted with either `\n` or
  `\r\n` line endings.

- **An unsubscribe or cancel right behind its subscribe or request is no
  longer lost.** The server registered a request inside the goroutine that
  runs it, but handled `unsubscribe` and `cancel` straight away on the read
  loop. A frame that arrived in that window found nothing to cancel. A
  cancelled request then ran to completion, and an unsubscribed subscription
  was registered anyway and re-ran on every refresh until the connection
  closed. A React component that mounts and unmounts quickly could trigger
  it. The request is now registered before its goroutine starts. Found by the
  Go client's tests (#399).

### Removed

- **Breaking: the SSE transport is gone** (#280). `Server.HTTPTransport`,
  `ConnectedMessage`, `TypeConnected`, and the generated client's
  `SSETransport` / `getSSEUrl` / `transport: 'sse'` option are all removed.
  WebSocket is the socket transport; REST, MCP, and the byte-stream transport
  are the adapters.

  No consumer ever used SSE, and it was never a free mirror of the WebSocket
  path. Being half-duplex, requests arrived on a separate `POST /rpc` keyed by
  a connection ID the stream issued — a second copy of the accept path, of
  first-message auth, and of the inbound size limit. Every protocol feature
  had to answer "and how does this behave on SSE?" before it could ship. That
  tax, not the lack of users, is what decided it. Ruling recorded in
  `docs/scope.md`.

  **Migration:**
  1. Drop the `/sse` routes, and mount the WebSocket handler if you don't
     already: `http.Handle("/ws", server)`.
  2. Construct the client without the `transport` option (or with
     `transport: 'websocket'`, the default). Point it at the WebSocket
     endpoint: replace `getSSEUrl()` with `getWebSocketUrl()`.
  3. **If you authenticate with cookies, add an origin check:**
     `server.SetCheckOrigin(aprot.SameOriginCheck())`. The SSE path was
     protected by CORS preflight and never sent cookies cross-origin. A
     WebSocket upgrade accepts any `Origin` by default, so without the check
     another site's page can open a socket with your user's cookies
     (cross-site WebSocket hijacking).

  The wire protocol, handlers, and hooks are otherwise identical over
  WebSocket.

  What stays is everything that was never SSE-specific: the internal
  `transport` interface, `SupportsBinary`, the `$blob` JSON fallback, the
  byte-stream transport, and `ApiClientOptions.transport` accepting a custom
  `ClientTransport` instance. The WebSocket binary opt-out (`?binary=0`, #279)
  is now what exercises the `$blob` fallback, in unit tests and e2e alike.

## [0.64.0] - 2026-09-22

A panicking `OnAuth` hook no longer takes the process down, closing the
panic-policy gaps left by #327. Adds `Conn.Detached()` and server-side
visibility for a handler that never returns. No wire-format change — existing
generated clients keep working without regeneration.

### Fixed

- **`InFlightRequest.Age` can no longer be negative** (#374 follow-up):
  `Server.InFlightRequests` reads the clock once and then walks the connections
  one at a time, so a request registered during the walk had `started > now` and
  reported a negative duration to whatever was scraping it. Ages are now floored
  at zero.

- **A panicking `OnAuth` hook no longer crashes the process** (#341):
  `handleAuth` runs in the WebSocket read-loop goroutine, which has no recover
  above it, so a panic in the auth hook killed the whole server. Over SSE the
  same panic ran under `net/http` and only dropped the connection — the policy
  was asymmetric across transports. The hook is now called through one recover
  shared by both. The panic is logged with its value and stack like every other
  recover site, and the client gets the generic `authentication failed`: the
  auth boundary redacts anything that is not a `ProtocolError`, and that applies
  to a panic value more than to anything else. A panicking refresh on an
  already-authenticated connection keeps the live session, and keeps whatever
  the hook set before it panicked — see the `OnAuth` note under Changed.

  This mattered more than it used to because `OnAuth` is where the principal
  provider is registered, so consumer code in it has grown.

- **`OnStreamComplete` hook panics are logged** (#341): `streamHooks.run` did a
  bare `_ = recover()` — the one recover site where a panic's value and stack
  reached nothing. It now logs `aprot: OnStreamComplete hook panicked` with the
  method, value, and stack. Behaviour is otherwise unchanged: the stream's
  outcome is already decided by the time hooks run, so later hooks still run and
  nothing new reaches the client.

- **MCP panic message matches every other path** (#341): the adapter's recover
  around argument binding and result marshaling sent `internal error` where
  every other dispatch path sends `handler panicked` — which is also what the
  README promises clients see everywhere.

### Changed

- **`OnAuth` hooks should set the address and the principal provider last**
  (#384): a hook that calls `Conn.SetUserID` or `Conn.SetPrincipalProvider` and
  then fails keeps both applied, on an error and on a recovered panic alike. The
  connection goes on resolving the new principal, and `PushToUser` goes on
  delivering to the new address, after the client was sent `auth_error`.

  aprot does not undo those calls. The hook made them, and undoing them would
  be aprot deciding what the call meant. Run every check first and set the
  address and the provider last, once success is certain — a hook written that
  way has nothing half-applied on any failure path. `README.md`, `doc.go` and
  `APROT_AI.md` now say so, and `docs/scope.md` records the ruling. No code
  change: this documents behaviour that was always there.

- **The stuck-handler guide now says which paths are counted.** `README.md`
  described `ServerStats.InFlightRequests` as the way to find a handler that
  never returns without noting that only the four socket dispatch paths are
  counted — REST and MCP are request-scoped and have no registered connection to
  hold the bookkeeping, so a REST-only deployment reads 0 while a handler is
  parked forever. `APROT_AI.md` already said so; `README.md` and `doc.go` now
  do too.

- **Documented the one place the panic guarantee stops** (#341): task middleware
  that panics *after* calling `next()` is re-raised on the task's goroutine
  rather than recovered. By then the task entry point has returned, so there is
  no caller to receive the panic and no client to send an error to; re-raising
  keeps the bug loud instead of silent. The claim in `README.md` and `doc.go`
  that "one buggy handler cannot take down the process" is now scoped to
  handlers and request-path middleware, which is what it always meant.

- **`PrincipalFrom` warns against nil comparisons** (#341): a provider returning
  a typed nil — `(*User)(nil), nil` — makes `PrincipalFrom(ctx) != nil` true for
  an identity that is not there. Documented on both `PrincipalFrom` and
  `PrincipalProvider`, with the rule for providers: return a plain `nil` for an
  anonymous caller, never a nil pointer of your principal type.

### Added

- **`Conn.Detached()`** (#342): reports whether a connection has a transport
  behind it. Code that can either push to a live client or fold the payload
  into its response had no way to ask up front — it called `Push` and handled
  `ErrDetachedConn` after the fact. It answers a transport question only;
  a detached connection carries no authentication state, and aprot still
  exposes none at the connection level. `PrincipalFrom(ctx)` is the
  authorization input.

  The paired question from #342 — whether `NewDetachedConn` should take the
  authenticated state — is answered **no**, with no code change. That flag is
  read only when a frame arrives off a transport, and a detached connection
  has no read loop and is never registered with the server, so nothing reads
  it. Both rulings are recorded in `docs/scope.md`.

- **In-flight request visibility** (#374): a handler that never returns was
  invisible. `unregisterRequest` runs from a `defer` as the handler unwinds, so
  a handler blocked forever on a channel send, a mutex, or a syscall keeps its
  request entry and its goroutine, and nothing counted it. `Conn.close` cancels
  pending requests, but that only helps a handler that watches its context, and
  on a connection held open for a working shift or for days that bound is weak.

  `ServerStats` gains `InFlightRequests` (count across all connections) and
  `OldestRequestAge` (how long the longest-running one has been running, zero
  when idle). A count that only grows, or an age past anything a handler should
  take, is the signal. `Server.InFlightRequests()` then returns a snapshot —
  `[]InFlightRequest{ConnID, UserID, RequestID, Method, Subscribe, Age}` — that
  names *which* method, and `Conn.InFlightRequests()` gives one connection's
  count. Requests, subscribe first-runs, and server-driven refreshes are all
  counted; `Subscribe` is true for the latter two.

  All three walk the connections' request maps, so they are sized for periodic
  scraping or a threshold dump, not for calling per request. aprot ships no
  threshold option and no slow-request event: how long a handler may
  legitimately run is consumer policy. Ruling recorded in `docs/scope.md`.

## [0.63.0] - 2026-09-21

Adds one field to the shared-task wire format. Regenerate your clients to
pick it up; nothing existing changes.

### Added

- **`SharedTaskState.startedHere`** (#370): reports whether this exact
  connection started the shared task, where `isOwner` reports whether the
  viewing user owns it. A user with the app open in two windows reads
  `isOwner: true` in both, so a UI that auto-opens a progress dialog on the
  `created` broadcast opened it in every window. Read `startedHere` for UI
  that reacts to the call itself, and `isOwner` for anything about rights —
  a reconnect gets a new connection ID and clears `startedHere`, which is
  why it must never gate a permission. `isOwner` and the cancel policy are
  unchanged. Regenerate your clients to pick up the field.

## [0.62.0] - 2026-08-31

Fixes rare 25–30 second connect/login stalls in the generated TypeScript
client (#361, #362). No server-side wire changes; regenerate your clients to
pick this up.

### Upgrading

- **Reconnect defaults changed.** Backoff is now linear instead of
  exponential — attempt n waits n × `reconnectInterval` (1s, 2s, 3s, …) —
  and the default `reconnectMaxInterval` dropped from 30000 to 10000, in
  both the client and `ServerOptions`. Servers that set these explicitly
  keep their values; the meaning of `reconnectInterval` is now the step
  size rather than the initial delay of a doubling series.
- **New `ConnectionErrorReason` value.** A throwing URL function or
  `getConnectParams` now classifies as `'connect-params-failed'` instead of
  `'network-error'`. An exhaustive `switch` on the reason union gets a
  compile error after regenerating — add the new case.

### Changed

- **Linear reconnect backoff** (#361): exponential backoff let attempts
  that fail with no visible network traffic (a throwing token fetch in
  `getConnectParams` or a URL function) silently climb to a 30s wait, so
  the first attempt after the token source recovered could sit a full max
  interval away. Linear growth with a 10s cap bounds that worst case.

### Added

- **`connectTimeout` client option** (#362): default 10000 ms, `0`
  disables. The built-in WebSocket and SSE transports now abandon a
  handshake that hangs, failing into the normal retry path instead of
  pinning the client in `'connecting'` — where `connect()` and
  `reconnectNow()` are no-ops — until the browser's own TCP timeout
  (often 20–30s). Custom `ClientTransport` implementations must bound
  their own `connect()`; the interface contract now says so.
- **`'connect-params-failed'` connection error reason** (#362): a throwing
  URL function or `getConnectParams` carries the thrown error on
  `err.cause` (plus an `isConnectParamsFailed()` helper), distinguishing
  "my token service is down" from "the socket dropped". `'offline'` still
  wins when `navigator.onLine` is false, and the reconnect backoff still
  applies.

### Fixed

- **SSE transport wedge** (#362): a connection error before the
  `connected` event left the transport's connect promise pending forever,
  permanently blocking all future reconnect attempts. It now rejects, like
  the WebSocket transport. A malformed `connected` frame also fails the
  attempt via the connect timeout instead of wedging.

## [0.61.0] - 2026-08-25

### Upgrading

**A `format:` struct tag breaks plain `encoding/json`.** Go 1.27 rebuilt
`encoding/json` on top of `encoding/json/v2`, and v2 rejects any struct holding
a format-tagged field unless the caller opts in to format tags. The v1 API has
no opt-in. So a type that aprot sends over the wire and you *also* read or write
with `encoding/json` now fails, in both directions:

```
json: cannot unmarshal object into Filter.ImageBanks.0 of type
filter.ImageBankData: Go struct field ScanDuration has unsupported
`format` tag option
```

aprot caused this by requiring `json:"d,format:nano"` on every `time.Duration`
field. It no longer does. **Delete those tags.** Nothing changes on the wire and
nothing changes in the generated client — aprot now encodes a bare duration as
int64 nanoseconds itself. This is the whole migration for most consumers.

If you keep a `format:` tag for another reason — a byte-slice shape override
(#240), or a duration you deliberately send as `format:sec` — that struct stays
unreadable by plain `encoding/json`. Marshal it with `encoding/json/v2` plus
`github.com/go-json-experiment/json.ExperimentalSupportFormatTag(true)`, joined
with `encoding/json.DefaultOptionsV1()` if you want v1 semantics and the exact
bytes v1 used to write.

### Changed

- **`time.Duration` no longer needs a `format:` tag.** aprot marshals a bare
  duration as int64 nanoseconds, the encoding v1 `encoding/json` has always
  used, by adding `encoding/json.FormatDurationAsNano` to the wire options.
  The codegen no longer rejects an untagged duration field; it generates
  `number`, as it did for a `format:nano` field.

  Backward compatible in every direction. json/v2 checks a field's `format:`
  tag before this option, so tags already written encode exactly as they did,
  and the wire bytes are identical either way.

  The requirement was wrong to begin with. aprot pushed a tag into consumers'
  own struct definitions to solve a problem aprot can solve once, in its own
  options — and from Go 1.27 that tag stops the standard library from reading
  the struct at all. See "Upgrading" above.

### Fixed

- A `time.Duration` under `format:units` or `format:iso8601` generated
  `number`, but those formats send a **string** (`"1m30s"`, `"PT1M30S"`). Only
  byte slices consulted the `format:` tag when deciding a shape; a duration was
  reported by its int64 kind whatever the tag said. They now generate `string`
  in the TypeScript client and the Zod schema, and `{"type": "string"}` in
  OpenAPI — with `"format": "duration"` for `iso8601`, which is the JSON Schema
  keyword for ISO 8601 durations.

## [0.60.0] - 2026-08-20

### Upgrading

Read this before upgrading; the details are in the sections below.

1. **Go 1.27 is now the minimum** and aprot marshals with the standard
   library's `encoding/json/v2`. If you implement custom marshalers or pass
   `jsontext.Value` around, rewrite `github.com/go-json-experiment/json` to
   `encoding/json/v2` and `.../json/jsontext` to `encoding/json/jsontext`.
   A pin on the staging module to match aprot's is no longer needed (#344).
2. **`aprot.Connection(ctx)` is nil over MCP.** The adapter no longer installs
   a detached connection. Middleware shaped `Connection(ctx) == nil → reject`
   used to admit every anonymous MCP request; it now rejects them. Authorize
   on `aprot.PrincipalFrom(ctx)` instead (#331, #329, #326).
3. **Panic values no longer reach clients.** Error frames say
   `handler panicked` instead of `handler panicked: <value>`, and
   `OnStreamComplete` hooks receive a generic `CodeInternalError`. Update
   anything that parsed the old message (#327).
4. **Shared-task cancel rights are matched by address**, not connection ID, so
   an authenticated caller can cancel its own task from another connection or
   transport. Install a `CancelAuthorizer` if you need a stricter policy
   (#335).

If you gate handlers on `Conn.UserID` or on connection presence, move that
check to the principal: identity is now populated the same way on every
dispatch path, and `UserID` is documented as an address rather than an
authorization input (#330, #336, #337).

### Added

- `Server.Logger()` returns the server's configured logger, so middleware and
  handlers can log through the same sink aprot does (#327).
- Startup check for the json/v2 `format:` tag opt-in (#352). aprot enables
  per-field `format:` tags by passing an option from
  `github.com/go-json-experiment/json` to the standard library's
  `encoding/json/v2`, which accepts it through an unexported interface. A
  consumer's module graph can resolve a different version of that module than
  aprot pins, and if that version stops satisfying the interface the opt-in
  silently stops applying **in that build alone** — changing the wire encoding
  of every `format:`-tagged field. aprot now marshals one probe at package
  init and panics with the cause and the fix if the encoding is not what it
  requires, so the failure is loud at startup instead of surfacing as
  client-side decode errors. It goes away with the dependency (#344).

- Request-scoped identity: a **principal** carried in the request context
  (#330). `WithPrincipal` attaches it, `PrincipalFrom` reads it back (nil
  when anonymous) — the principal is whatever your auth resolves to; aprot
  only carries it. On sockets, `Conn.SetPrincipalProvider` registers a
  resolver (typically from `OnAuth`) that runs once per execution —
  requests, subscribes, and server-driven subscription refreshes — so a
  revoked or upgraded identity takes effect without a reconnect; a provider
  error fails the execution with that error before middleware runs (on a
  refresh, the subscriber gets an error frame and the subscription stays
  registered). On REST and MCP, a wrapping `http.Handler` attaches the
  principal directly with `WithPrincipal`. `Conn.UserID` remains the push
  fan-out address; the principal is the authorization input.
- Request-scoped address seam: `WithUserID` / `UserID(ctx)` (#336). `UserID`
  resolves the caller's fan-out address on every dispatch path — the first
  non-empty of the value attached with `WithUserID` and
  `Connection(ctx).UserID()` — so a handler can name where its caller is
  reachable without knowing which transport the call arrived on. Sockets keep
  using `Conn.SetUserID`; REST and MCP wrappers attach the address beside the
  principal. `WithUserID(ctx, "")` is ignored and falls through to the
  connection, so a wrapper forwarding an absent header cannot blank an
  attached connection's address. The address is read through rather than
  snapshotted at dispatch, so it can change while a handler runs: a handler
  sees an address its own middleware just set, and a server-driven
  subscription refresh after a mid-session re-authentication fans out to
  where the user is now. It is an address, never an authorization input —
  authorize on `PrincipalFrom`.

### Changed

- The `aprot/mcp` adapter is now marked **experimental** (#340). Its API may
  change without notice, and without a breaking-change entry, until the first
  real consumer arrives; the MCP specification churns and the adapter pins
  revision 2025-06-18. The handlers it serves are not experimental — only the
  adapter's own surface is. The ruling for keeping it, and the CI coverage
  that is its keep-condition, are recorded in `docs/scope.md`.
- Handler panics no longer put the panic value on the wire (#327). Unary
  socket, stream-end, and refresh error frames changed from
  `handler panicked: <value>` to a generic `handler panicked`; the value and
  the stack now go only to the server log. **This is security-relevant** — a
  panic value can embed a token or a DSN, and REST and MCP endpoints are often
  reachable anonymously. `OnStreamComplete` hooks now receive the generic
  `CodeInternalError` instead of the raw value, so a hook that parsed the old
  message needs updating.
- **Breaking:** aprot now marshals with the standard library's
  `encoding/json/v2` and `encoding/json/jsontext` instead of the
  `github.com/go-json-experiment/json` staging module, which raises the
  minimum Go version to **1.27** (#344). Consumers that implement custom
  marshalers, or that pass `jsontext.Value` around, change their imports the
  same way: `github.com/go-json-experiment/json` becomes `encoding/json/v2`
  and `.../json/jsontext` becomes `encoding/json/jsontext`. Consumers that
  pinned the staging module to match aprot's version no longer need to.

  The wire format is unchanged. Verified before merge: the full test suite,
  the e2e suite, and byte-identical regeneration of both example clients and
  the e2e client.

  The staging module remains a single-symbol dependency. Per-field `format:`
  tags — which aprot requires for `time.Duration` (#174) and for the
  byte-slice wire shapes (#240) — stayed experimental when json/v2 landed in
  Go 1.27, and `encoding/json/v2` exports no constructor for the opt-in; the
  standard library reaches the feature through a duck-typed interface it
  documents by name as being for
  `github.com/go-json-experiment/json.ExperimentalSupportFormatTag`. aprot
  passes that option to the stdlib marshaler. Nothing about the encoding
  comes from the staging module, and the import goes away once the standard
  library exports its own opt-in.


- **Breaking:** the MCP adapter no longer installs a detached connection on
  tool calls. `aprot.Connection(ctx)` is now nil over MCP, exactly as over
  REST, so connection presence consistently means "there is a socket here"
  on every transport — it was never evidence of authentication, and the
  auto-installed connection made middleware of the shape
  `Connection(ctx) == nil → reject` admit every anonymous MCP request
  (#329, #326). Wrappers that authenticate and install their own connection
  via `aprot.WithConnection` are unaffected. It also fixes silent task-update
  loss: over MCP, the tasks middleware previously took the socket delivery
  path against the detached connection and dropped every `Push` on the
  floor; it now skips delivery cleanly, as on REST.

### Fixed

- Handler panics on REST and MCP became a dropped connection instead of a
  response (#327). They are now recovered at the shared dispatch seam and
  returned as a 500 JSON error or a JSON-RPC `-32603`, including panics raised
  from a custom `MarshalJSON` on a result type. `panic(http.ErrAbortHandler)`
  still propagates to net/http, which is the stdlib's abort-this-response
  contract.
- Handler panics are now logged server-side with the method, the panic value,
  and the stack (#327). Previously the value reached the client and nothing
  reached the log.
- Codegen typed a `json.RawMessage` field as `number[]` instead of `unknown`
  on Go 1.27 (#344). Since Go 1.27 `encoding/json.RawMessage` is an alias for
  `jsontext.Value`, so reflection reports the `jsontext` identity and the
  codegen check for `encoding/json.RawMessage` silently stopped matching. Both
  identities are now matched, which also fixes the same mistyping for fields
  declared directly as `jsontext.Value`.

- `Server.Invoke` now resolves the principal provider registered on a
  connection carried in the request context, so REST and MCP executions are no
  longer silently anonymous when a consumer reuses their socket auth by
  installing a detached connection (#337). `resolvePrincipal` ran only at the
  three socket dispatch sites, so identical middleware saw identity over
  WebSocket and `PrincipalFrom(ctx) == nil` over REST and MCP — silent
  anonymity, or an auth bypass for middleware that reads a nil principal as
  "auth not configured". Precedence is defined and documented: an explicit
  `WithPrincipal` upstream wins and the provider does not run, since the
  wrapper that authenticated the request is the authority on that execution.
  `WithPrincipal(ctx, nil)` now counts as resolved, so an explicit anonymous
  result is never overwritten. Provider errors fail the execution before
  middleware runs, with the error's own wire code, exactly as on the socket
  paths. The provider still runs exactly once per execution on every path.
- `Broadcast`, `ForEachConn` and `PushToUser` could silently miss a client
  that had just connected, on WebSocket, SSE and the byte-stream transport
  (#347). A connection became usable by the client — config frame sent, and
  on WebSocket its read pump about to start — before it entered the server's
  connection set, because registration was handed to the `run()` goroutine
  over a channel and the insert landed there afterwards. A client that
  connected and immediately triggered work could therefore miss every
  broadcast in that window; a probe measured the gap on roughly 275 of 300
  connections. Registration now completes in the accepting goroutine, before
  the client can see the connection, through one `registerConn` helper shared
  by all three accept paths. This is a released bug: it affects v0.59.0 and
  earlier.
- The `tasks.WithCancelAuthorizer` doc example read
  `aprot.Connection(ctx).UserID()` without a nil check and panicked when a
  cancel arrived over REST (where the connection is nil) (#329). The example
  now reads the request-scoped principal instead, which is populated the same
  way on every transport, and the `CancelAuthorizer` docs state the transport
  difference.
- Tasks: the task manager belongs to the `Server`, not the connection (#335).
  A shared task started over MCP or REST now registers with the manager and
  broadcasts to socket watchers exactly like one started over a socket. It
  previously degraded to a detached no-op — `FindSharedTask` found nothing and
  `CancelSharedTask` failed with `CodeInternalError "tasks not enabled"` before
  any authorizer ran. This was an unreleased regression against v0.59.0,
  introduced when the MCP adapter stopped installing a detached connection
  (#331): the tasks middleware keyed all of its setup off connection presence.
  A connection now decides *delivery* only — with one, per-request task updates
  are pushed as before; without one, nothing is pushed and nothing fakes a
  connection. Owner identity comes from the execution: `UserID(ctx)` for the
  fan-out address, the principal for authorization. `SharedSubTask` follows the
  same rule, and `ListTasks` answers on every transport, so a caller that
  started a task over MCP can poll it.
- Tasks: the default cancel policy now matches ownership the same way the
  `IsOwner` flag does — on the caller's address when the owner authenticated,
  falling back to the creating connection when it did not (#335). The snapshot
  had matched by user ID while the cancel matched by connection ID, so a user
  who reconnected saw `IsOwner: true` on their own task, rendered a cancel
  button, and got `CodeForbidden`. Both now read one helper, so the button and
  the permission cannot disagree. Refusals keep returning the same error a
  missing task returns, so ownership is not probeable. A `CancelAuthorizer`,
  when installed, still decides everything and now runs on connectionless
  paths too.

  Note for consumers relying on the old behavior: cancel rights are now
  reachable by address, so an authenticated caller can cancel its own task from
  a different connection or transport. Install a `CancelAuthorizer` for a
  stricter policy.

## [0.59.0] - 2026-08-19

### Added

- `Registry.RegisterMCP` — registers a handler group whose only surface is
  MCP: no WebSocket dispatch, no REST routes, no OpenAPI entry, and no
  generated TypeScript client functions. Curate tools with `EnableMCP` as
  usual; `mcp.NewAdapter` panics at construction if a `RegisterMCP` group
  has no tools enabled, since such a group would be reachable nowhere.
  `Registry.IsMCPOnly` reports the mode.

### Changed

- The TypeScript client generator emits socket-reachable groups only:
  `RegisterREST`-only and `RegisterMCP` groups are skipped. Previously
  REST-only groups got generated `client.request`/`subscribe` functions
  that could never succeed, because their methods are deliberately absent
  from the WebSocket dispatch map. Regenerating a client whose registry
  uses `RegisterREST` removes those files (stale-file cleanup deletes them).

### Fixed

- Group middleware registered via `RegisterREST(handler, mw...)` ran only
  while no `Server` was attached to the registry; with one attached, the
  0.58.0 `Server.invoke` dispatch seam silently skipped it — auth included,
  turning guarded endpoints from 401 to 200 (#321).
- MCP tools enabled on a `RegisterREST`-only group appeared in `tools/list`
  but every `tools/call` failed with `method not found` (#322). Both fixes
  share one change: `Server.Invoke`, `Registry.GetMiddleware` and
  `Registry.MCPTools` now resolve wire methods through the group table when
  a method is absent from the WebSocket dispatch map, while socket dispatch
  (`Registry.Get`) still deliberately excludes non-socket groups.

## [0.58.0] - 2026-08-19

### Added

- **MCP support** (#316). Selected handlers can be served as MCP (Model
  Context Protocol) tools, so an AI assistant calls the same handlers the
  browser does — through the same pipeline, middleware and auth. Exposure is
  per-method opt-in via `Registry.EnableMCP` with model-facing names,
  descriptions and behavior hints (`MCPTool`); the new `aprot/mcp` subpackage
  serves them as a stateless `http.Handler` implementing the MCP Streamable
  HTTP tool-serving subset (`initialize`, `ping`, `tools/list`,
  `tools/call`). Tool descriptions come from handler godoc, input schemas
  from the same generator as OpenAPI; handler errors become tool results
  with `isError`, argument problems become JSON-RPC protocol errors.

- `Server.Invoke(ctx, method, params)` — the transport-agnostic pipeline
  entry point: handler info and request context, refresh queue, server +
  group middleware, refresh flush on success. The WS/SSE dispatch, the REST
  adapter and the MCP adapter all execute through it; custom request-scoped
  transports can call it directly.

- `Server.NewDetachedConn` + `aprot.WithConnection` — a connection bound to
  no transport, so connection-shaped auth middleware (`aprot.Connection`)
  works on request-scoped transports. Value store and `SetUserID`/`UserID`
  work; push fan-out never sees it; sends fail with `ErrDetachedConn`; no
  cleanup needed. `aprot.WithHTTPRequest` is exported for custom HTTP
  transports to expose the request the way the REST adapter does.

- `Registry.SchemaFor(reflect.Type)` — the OpenAPI generator's JSON Schema
  builder as a standalone API, producing self-contained schemas (registered
  enums, embedded-struct flattening, `validate` constraints, godoc
  descriptions, recursion broken safely). OpenAPI output is unchanged.

- `GenerateSourceDocsGo` / `Registry.SetSourceDocs` — bake godoc metadata
  (handler docs, parameter names, type and field docs) into a committed,
  regenerable Go file, so OpenAPI descriptions, REST parameter names and MCP
  tool descriptions work in deployed binaries that have no source on disk.

- `aprot.MarshalWire` — the wire encoding (sql.Null flattening, `format:`
  tags) as a public function, for adapters outside the aprot package.

- `aprot.NewTestSubscriber` — test helper: a recorded, transport-less
  subscriber for asserting that mutations on other transports refresh
  subscribed clients.

### Changed

- With a `Server` built from the same registry, REST requests now also run
  server middleware (`Server.Use`), matching socket requests — previously
  they ran only adapter and group middleware. Middleware that assumes a live
  socket can use the detached-connection API; REST adapters without a server
  keep the old adapter + group chain.

## [0.57.0] - 2026-08-19

### Added

- CI now fails when the committed generated example clients are stale. The
  `typescript-compile` job regenerated the clients before compiling them, so
  it validated what the generator produces — never what is committed. A PR
  that changed `templates/` without running the generators passed every
  check; master carried 296 lines of drift that way. Both generate steps now
  run up front, followed by a `git diff` gate over the tracked generated
  artifacts (with intent-to-add, so a generated file that was never committed
  fails as a diff rather than passing as untracked). (#312, fixes #310)

### Fixed

- REST requests now run through the same request pipeline as WebSocket/SSE.
  The REST adapter built its own middleware chain without the request context
  the socket transports install, with two silent consequences: `TriggerRefresh`
  from a handler invoked over REST was a no-op — a REST mutation never
  refreshed subscribed WebSocket/SSE clients, who quietly held stale data —
  and `HandlerInfoFromContext` / `RequestFromContext` returned nil in REST
  middleware. REST handlers now get handler info, the request, and the refresh
  queue in context; triggers are batched, deduplicated, and flushed after a
  successful response, and `TriggerRefreshNow` flushes mid-handler, exactly as
  over a socket. Requires no API change: `NewServer` records itself on its
  `Registry`, and the REST adapter picks the server up from there — with no
  server built from the registry there are no subscribers and `TriggerRefresh`
  remains a no-op. `RegisterRefreshTrigger` is unchanged: it declares a
  subscription's dependencies, and REST cannot subscribe. (#317, from #316)

- Generated TypeScript function names are now escaped when they collide with
  reserved words. A handler named `Delete` generated `export function
  delete(...)` — a syntax error that surfaced only as a broken TypeScript
  build in the consumer. The reserved-word table and trailing-underscore
  escape already applied to parameter names now also cover method names, hook
  names, and push-event handler names, applied after the `NamingPlugin` runs
  so a custom plugin cannot reintroduce a reserved name. The escape is
  cosmetic: parameters are positional and methods dispatch by their qualified
  wire name, so nothing on the wire changes. (#311, fixes #309)

## [0.56.0] - 2026-08-14

### Added

- `ApiClient.onRequestError(listener)` on the generated TypeScript client
  observes every failed call the client makes — a rejected request, a
  subscription error, or a stream that throws — passing the error and the
  `{ struct, method }` source parsed from the wire name. Returns an
  unsubscribe function; multiple listeners are supported. It is an observer,
  not a handler: the error is still thrown to the caller, so per-call
  `try/catch` and per-hook `error` fields keep working. Available in vanilla
  output too, where the React provider is not. (#304)

- `TestGeneratedClientsTypecheck` compiles the generated TypeScript of every
  output mode — single-file and multi-file, vanilla and React — with `tsc`.
  Nothing compiled the generated output before, which is why the drift below
  survived. The test skips unless the React example's dependencies are
  installed (`cd example/react/client && npm ci`); CI installs them and runs
  it in the `typescript-compile` job. (#307)

### Changed

- `<ApiClientErrorProvider>` now subscribes to the client's `onRequestError`
  instead of handing components a `Proxy`-wrapped client through
  `useApiClient()`. A wrapper only covered callers who asked React for the
  client; a module that imported the client directly reported nothing. An
  observer on the client itself cannot be sidestepped that way. Visible
  difference: `useApiClient()` now returns the client itself in all cases,
  identity-stable, so code comparing it by reference or reaching past it no
  longer sees a Proxy. (#304)

### Fixed

- `Generator.GenerateTo` (single-file output) emitted a client that did not
  compile whenever the registry had a streaming handler: the generated
  functions called `client.requestStream`, and the client written by the
  single-file templates had no such method. React single-file output was worse
  — its generic `useQuery` hook called `client.subscribe`, also absent, so no
  hook worked at all. `ApiClient` existed in three hand-maintained copies; the
  two behind `GenerateTo` were reduced older versions that had drifted from the
  one behind `Generate`. Both single-file templates now render the shared
  `api-client-class` block, so the two layouts emit the same client and cannot
  drift again.

  Single-file output consequently gains what the multi-file client already had:
  `subscribe()` and `requestStream()`, the generated `subscribeX()` helpers,
  binary/Blob frames, first-message auth (`getAuthToken` / `refreshAuth`),
  `onConnectionRejected` / `reconnectOnRejected` / `getLastRejection` (accepted
  as options before but never implemented), and a function-valued client URL.
  Single-file React hooks now wire `_subscribe` and carry the `.method` tag, so
  auto-refetch and `useQuerySuspense` work there too. (#307)

## [0.55.0] - 2026-08-12

### Added

- `EnumNamer` lets a string enum say what its generated members should be
  called. `RegisterEnum` receives only the values, so a member's name is the
  value with its first letter capitalised — which reads well for `"pending"`
  and says nothing at all when the values are one character each. An enum
  stored as `"F"`, `"O"` and `"B"` generated as `DrawOption.F`, `.O` and `.B`
  while the Go constants it came from were `DrawOptionFilled`,
  `DrawOptionOutline` and `DrawOptionBoundingRect`; the names existed but not
  in the slice, so the type has to carry them. Implementing
  `EnumMemberName() string` on the enum type names the members after the
  constants. The wire value is untouched — this renames the member, not the
  data.

  Opt-in, and deliberately not `fmt.Stringer`: int enums already use that to
  name their members, but a string enum may well implement `String()` to
  return its own value, and honouring it there would rename the members of
  every such enum without anyone asking. Registration now also panics when two
  values ask for the same member name, which would otherwise generate an
  object literal with a duplicate key and make one value unreachable from the
  client. (#301)

## [0.54.0] - 2026-08-11

### Added

- `SameOriginCheck(extraOrigins ...string)` returns a ready-made origin check
  for `Server.SetCheckOrigin`, so cookie-authenticated deployments no longer
  have to hand-roll one. It accepts the server's own origin — the `Origin`
  header's host equals the request's `Host`, compared case-insensitively with
  the port included — plus any extra origins matched verbatim (also
  case-insensitive, trailing slash tolerated) for dev proxies such as Vite's
  `changeOrigin: true`, which rewrites `Host` to the backend while forwarding
  the browser's `:5173` origin. Without that escape hatch consumers tend to
  give up on the check entirely. The hand-written version is easier to get
  quietly wrong than it looks: substring or suffix matching admits
  `https://app.example.com.evil.com` against host `app.example.com`,
  `https://host:9999` must not match host `host` while `https://host:8443`
  must match `host:8443`, and `Origin: null` from a sandboxed iframe is not
  same-origin. Each of those is a place where the result is "cookies accepted
  from any origin". A missing, unparseable, or `null` Origin is rejected, and
  `null` cannot be allowlisted through `extraOrigins`. Rejecting a missing
  header is correct for browsers (they always send `Origin` on a WebSocket
  handshake) but excludes non-browser clients, so the helper is opt-in and the
  server default stays allow-all — nothing changes for existing users, and
  endpoints serving both client kinds should keep a custom func. (#298)

### Changed

- The e2e and example TypeScript packages moved to TypeScript 7 and replaced
  ESLint with oxlint. `typescript-eslint@8` declares a peer range excluding
  TS7, which held the e2e package on TS6; oxlint uses its own Rust parser and
  has no TypeScript peer dependency. Existing rules were ported to per-package
  `.oxlintrc.json`, generated client output stays excluded from linting, and
  CI now lints both example clients. Repo tooling only — the generated client
  and the library API are unaffected. (#265)

## [0.53.0] - 2026-08-08

### Added

- Per-connection opt-out from WebSocket binary frames. A client that does not
  decode binary can dial with `?binary=0` on the upgrade URL and receive `Blob`
  results as the JSON `{"$blob": {contentType, data}}` envelope instead — the
  same representation SSE and byte-stream already use — at the cost of base64
  inflation. Accepted values are `1`/`true`/`yes`/`on` and `0`/`false`/`no`/
  `off` (case-insensitive); an unrecognized value fails the upgrade with
  `400 Bad Request` rather than silently defaulting to binary, since a typo
  that re-enabled binary frames would reinstate the hang the parameter exists
  to prevent. Omitting the parameter keeps the existing behavior, so generated
  TypeScript clients are unaffected. (#279)
- `ConfigMessage.BinaryFrames` (`binaryFrames` on the wire) reports whether
  `Blob` results will arrive as binary frames on this connection. Always
  emitted, including when false, and always false on SSE and byte-stream. It
  reaches the client before any request can be made, which makes it the one
  point at which a client that cannot decode binary frames can fail loudly
  instead of hanging on the first `Blob` response — aprot cannot detect a
  dropped frame server-side. A missing field means a server predating the
  negotiation. (#279)

- `ServerOptions.AllowAnonymous` admits unauthenticated connections while an
  `OnAuth` hook is registered, for apps that mix public and protected APIs on
  one endpoint. Registering a hook otherwise puts *every* connection into the
  pending-auth state, so anonymous viewers on a public page are closed by
  `AuthTimeout` — the workaround was an empty-token dance (`getAuthToken: () =>
  ''` plus a hook treating `""` as anonymous), which is no longer needed.
  Anonymous connections skip the pending state and the auth timeout and run
  with `Conn.UserID()` `""`; a client that authenticates later upgrades the
  live session in place, and a token that is offered and rejected still closes
  an unauthenticated connection, so a bad credential never degrades into a
  working anonymous session. Admitting a connection is not authorizing the
  call — keep gating protected handlers on the user ID or middleware. (#283)
- `reconnectOnRejected` (`boolean | {delayMs, maxAttempts}`) on the generated
  TypeScript client retries a rejected connection instead of treating the
  rejection as terminal. Terminal remains the default because it is the right
  answer to a real sign-out, but with short-lived JWTs (Clerk and friends) a
  rejection is usually an expired token, session propagation lag just after
  sign-in, or clock skew — cases where retrying with a freshly minted token is
  correct. Every consumer was hand-rolling `onConnectionRejected` plus
  `setTimeout(connect, 2000)`, which is easy to get subtly wrong: the timer has
  to die on `disconnect()` or a torn-down client resurrects itself. The delay
  is fixed rather than backed off (a rejection means the server is reachable
  and answered), `maxAttempts` bounds consecutive rejections, and a retry that
  fails at the network level falls through to the normal reconnect backoff.
  (#283)
- `getConnectParams` on the generated TypeScript client returns query
  parameters merged into the connection URL, resolved fresh on every connection
  attempt — the initial connect, every auto-reconnect, every rejection retry,
  and page-wake reconnects. Carrying a short-lived token previously meant
  passing a URL *function* and hand-encoding the query, which conflates
  addressing with credentials; the base URL can now stay static. A thrown error
  fails the attempt like a transport error, so a token-service blip goes
  through the normal reconnect path instead of silently halting reconnection —
  which is what a throwing URL function used to do. (#283)
- `client.getLastRejection()` returns the `ApiError` from the most recent
  connection rejection (server rejection or failed first-message auth), or null
  after the next successful connect. Unlike `getLastConnectionError()` it is not
  overwritten by later transport failures, so a UI can keep rendering "session
  expired, sign in again" distinctly from "server unreachable" while retries
  run. React gains `useConnectionRejection()` and `useConnectionError()`, and
  `useConnection()` now also returns `error` and `rejection`. (#283)
- `client.reconnectNow()` on the generated TypeScript client: abandon a pending
  reconnect backoff and attempt a connection immediately, keeping subscriptions
  and in-flight requests. `connect()` already does this; `reconnectNow()` adds
  only the case `connect()` reads as "nothing to do" — a socket the runtime
  left half-open still reports `'connected'` until its close event lands. Until
  now the only way to cut a backoff short was `disconnect()` + `connect()`,
  which drops every subscription and rejects in-flight requests. (#287)

### Fixed

- `connect()` called during a reconnect backoff left the pending timer armed.
  It connected immediately, as intended, but up to `reconnectMaxInterval` later
  (30 s by default) the timer fired and replaced the live socket. The transport
  detaches the replaced socket's handlers, so its close was never reported and
  any request in flight at that moment never settled — it neither resolved nor
  rejected. A manual `connect()` now cancels the backoff, and connection
  attempts are serialized: at most one runs at a time, and a live socket is
  never replaced. Requests bound to a socket that *is* replaced (the page-wake
  path, where the runtime left it half-open) now reject with a
  `ConnectionError` instead of hanging. (#287)
- `useConnectionState` (and `useConnection`, which wraps it) could report a
  stale state forever. It seeded `useState` from the client at first render and
  only subscribed in an effect, so a connection that completed in between was
  missed — and because connection state is sticky, nothing later corrected it.
  The recommended wiring makes this the common case rather than a rare race:
  the client is created and connected outside React, so it is frequently
  already `connected` before the effect runs, leaving the UI permanently
  showing "Disconnected". Both hooks (and `useIsLoading`, which had the same
  subscribe-after-render gap and could strand a spinner) now read through
  `useSyncExternalStore`, which re-reads the snapshot after subscribing. (#283)

### Documentation

- The `connect()` docs said it is called "once after constructing the client"
  and "never needs to be called again". True for keeping a connection alive,
  misleading for "make sure we are connected now" — it led a consumer app to
  wrap it in a module-level `if (connected) return` cache, which no-ops exactly
  when the socket has dropped and the client is in a backoff. The symptom was a
  ~30 s sign-in with no `/ws` request in the network panel at all. `README.md`,
  `doc.go`, `APROT_AI.md`, `docs/auth.md` and the generated client's own doc
  comments now state that `connect()` is cheap and idempotent and should be
  called whenever the connection needs to be live. (#287)
- `docs/auth.md` is the recipe for authenticating the generated TypeScript
  client with short-lived JWTs (Clerk, Auth0, Firebase). Two consumer apps
  independently hit the same three traps and one shipped the broken version:
  a static URL freezes the token so every reconnect after expiry is rejected;
  a rejection is terminal, so one network blip permanently kills the session;
  and awaiting `connect()` before providing the client races React StrictMode's
  double mount into a zombie the UI waits on forever. It documents the
  per-attempt resolution of `getConnectParams` and URL functions as a
  guarantee, when terminal-on-rejection is right versus wrong, the
  StrictMode-safe provider wiring, and first-message auth including
  `AllowAnonymous` for mixed public/protected apps. Linked from README,
  `doc.go` and `APROT_AI.md`. The React example is rewired to the recommended
  pattern — it previously demonstrated the racy one — and the superseded
  internal design note `docs/issue-websocket-auth.md` is removed. (#283)
- `docs/binary-frames.md` documents the WebSocket binary frame format used for
  `Blob` results — layout, header fields, reference decoders (JS and Python),
  and the JSON `$blob` fallback — for anyone writing a WebSocket client other
  than the generated TypeScript one. A client that handles only text frames
  drops `Blob` responses silently: the call never settles, and because the
  server considers the request complete there is no error and no server-side
  trace, which is easily mistaken for a server deadlock. Subscriptions to a
  `Blob`-returning method have the same failure with no hang at all — the
  refreshes just never arrive. (#279)

## [0.52.0] - 2026-07-16

### Added

- `ServerOptions.Logger` (`*slog.Logger`; nil uses `slog.Default()`) — receives
  server-side error logs. Currently logged at error level: response-encode
  failures, with the method name and error. These were previously reported to
  the client as `CodeInternalError` but left no server-side trace, so an
  incident could produce zero log lines.

### Fixed

- Compatibility with go-json-experiment/json snapshots from 2026-06 onward,
  which made per-field `format:` struct tags opt-in. aprot's codegen requires
  such tags on some types (e.g. `json:"d,format:nano"` on `time.Duration`),
  so any consumer that resolved a newer snapshot via MVS had every response
  containing a format-tagged struct fail with ``Go struct field … has
  unsupported `format` tag option``. aprot now opts in on every path that
  marshals or unmarshals user data (response results, request params,
  push/refresh payloads, stream items, the `$blob` JSON fallback, and the
  codegen's zero-value probes) and requires the 2026-06-23 snapshot or newer.
  Consumers that pinned go-json-experiment/json back to aprot's previous
  version as a workaround can drop the pin.

## [0.51.0] - 2026-07-15

### Added

- `Registry.ReserveClientFile(base)` — marks a generated client file base name
  (without the `.ts`) as owned by a runtime's `OnGenerate` hook, so the shared
  per-package type file namer avoids it (emitting `{pkg}.types.ts` on a
  collision, the same alternate base already used for handler-file clashes).
  `tasks.Enable` and `tasks.EnableWithMeta` reserve `tasks`.

### Fixed

- A shared type returned from the `tasks` package by two or more handler groups
  (e.g. a handler returning `*tasks.TaskRef`) is no longer dropped from the
  generated client. Such a type was promoted to the shared `tasks.ts` file and
  then overwritten wholesale by the task runtime's convenience code, leaving
  every consumer importing a type nobody exported (`Module './tasks' has no
  exported member 'TaskRef'`). It is now emitted as `tasks.types.ts` and
  imported from `./tasks.types`, clear of the runtime file — the same collision
  class as the handler-file fix in #206.

## [0.50.0] - 2026-07-15

### Added

- `Registry.OverrideFieldType(owner, goFieldName, concrete)` — refine a
  dynamic (`any`/`interface{}`) struct field to a concrete type in the
  generated TypeScript. Codegen-only: the field is emitted with the concrete
  type's interface (declared and import-resolved like any other referenced
  type) while runtime serialization is untouched. Panics unless the named
  field is an exported interface-typed field declared directly on the owner
  struct.
- `tasks.EnableWithMeta[M]` now wires `M` into the generated task types:
  `TaskNode.meta` and `SharedTaskState.meta` are typed as `M`'s TypeScript
  interface instead of `any`, so client code can read `task.meta?.field`
  without casting. The meta interface moves from `tasks.ts` into
  `tasks-handler.ts` (next to the types that reference it); `tasks.ts`
  re-exports it, so existing imports keep resolving.
- `Server.DisconnectUser(userID) int` — gracefully closes every connection
  currently associated with a user id (the identity set via `Conn.SetUserID`)
  and returns the number of connections closed. Each connection gets a close
  frame where the transport supports one, its in-flight requests are canceled
  with `ErrConnectionClosed`, and disconnect hooks run through the normal
  teardown path. A no-op returning `0` for unknown ids; safe for concurrent
  use; never closes a connection that has since re-authenticated as a
  different user. Use it to evict removed users whose authenticated sockets
  would otherwise linger.

### Changed

- **Generated TypeScript contains no `any`.** Every mapping that previously
  fell back to `any` now emits `unknown`: `any`/`interface{}` fields and
  params, anonymous structs, marshaler-inferred `any[]` /
  `Record<string, any>`, and the Zod fallbacks `z.any()` (now `z.unknown()`).
  Zod validation behavior is unchanged (both schemas accept every value); the
  wire format is unchanged. Hand-written client code that dot-accessed a
  value typed `any` no longer compiles until it casts or narrows — with
  `tasks.EnableWithMeta` the task meta fields get a precise type instead, so
  no cast is needed there.

## [0.49.1] - 2026-07-14

### Fixed

- TypeScript generation no longer collects types that are only reachable
  through unexported or `json:"-"` struct fields. A registered struct with an
  unexported `mu sync.Mutex` field produced a stray `sync.ts` containing empty
  `Mutex`/`noCopy` interfaces (duplicated, since Go 1.24's `sync.Mutex` embeds
  `internal/sync.Mutex` and both package paths shorten to `sync`). `collectType`
  now applies the same exported + non-skipped field filter as interface
  emission, so only types that can actually appear in generated interfaces are
  collected (#260).

## [0.49.0] - 2026-07-13

### Added

- The generated React client now exports `selectWithPreviousData` and its
  `SubscriptionSnapshot<T>` type — the pure selector behind `useQuery`'s
  `keepPreviousData` option — so hand-written stores that call the generated
  RPC functions imperatively can reuse it instead of re-deriving the pattern.
  The invariant it centralizes: the returned snapshot carries the previous
  `data` through a params-keyed reload's null gap but always the current
  `error`/`isLoading` flags, so kept data never masks loading or error state
  (#254).

### Fixed

- WebSocket frames enqueued just before a server-side close could be dropped:
  `writePump` selects over the shutdown signal and the send queue, and when
  both were ready it sometimes exited without flushing. In practice a client
  rejected by the auth hook (or the auth timeout) could see an abnormal close
  (1006) without ever receiving its `auth_error` frame. The pump now drains
  frames queued before `Close` onto the wire during teardown (#257).

## [0.48.0] - 2026-07-09

### Added

- Pluggable shared-task cancel authorization: `tasks.WithCancelAuthorizer(fn)`
  replaces the built-in owner-only policy, receiving a `TaskCancelInfo`
  (`{ID, Title, OwnerConnID, OwnerUserID}`) and returning nil to allow or
  `aprot.ErrForbidden(...)` to deny. The default policy is keyed by connection
  ID, so a client silently loses the right to cancel its own task across a
  reconnect; an authorizer comparing `aprot.Connection(ctx).UserID()` against
  `OwnerUserID` survives one.
- `ListTasks` handler, registered by `tasks.Enable` / `tasks.EnableWithMeta`,
  returning the current shared-task snapshot with `IsOwner` evaluated against
  the calling connection.

### Fixed

- Shared-task state was empty for any client that mounted while a task was
  already running. `TaskStateEvent` is broadcast only at lifecycle boundaries
  (create/finish), so a late-joining consumer saw nothing until the next one.
  The generated React `useSharedTasks` hook now seeds itself from `ListTasks`
  on mount and on every reconnect, guarding against an in-flight seed
  clobbering a fresher snapshot.
- Shared-task state was also kept per hook instance, so a second `useSharedTasks`
  consumer mounting later started empty. State now lives in one store per
  client, attached once and shared by every hook instance via
  `useSyncExternalStore`.
- A reconnecting client whose task finished while it was away kept showing the
  stale task: the on-connect `TaskStateEvent` push was skipped when the task
  list was empty. It now fires unconditionally so the client clears its state.

## [0.47.1] - 2026-07-06

### Fixed

- Live task progress in the generated React `useSharedTasks` hook: the hook
  only folded in full `TaskStateEvent` snapshots, which the server broadcasts
  only at task lifecycle boundaries (create/finish), so the per-node
  `TaskUpdateEvent` progress ticks emitted during execution were dropped and
  progress bars showed an initial `0/N` then vanished. The hook now also
  subscribes to `TaskUpdateEvent` and folds `current`/`total` into the task
  list — recursing through nested subtasks — so consumers see live progress
  between snapshots (#246).

## [0.47.0] - 2026-07-05

### Added

- Subscription patches: `aprot.PatchSubscription(ctx, patch, keys...)` (and
  `Server.PatchSubscription` for out-of-request callers) lets a mutation push
  a small typed payload to subscribed queries instead of re-running them and
  re-sending the full result — O(patch) on the wire instead of O(list) for
  in-place updates to large subscribed collections. Clients opt in per
  subscription by registering a reducer: React hooks take
  `applyPatch(data, patch)`, applied to the shared query-cache snapshot so
  every component using the hook re-renders (patches racing ahead of the
  initial response are queued and replayed); vanilla clients pass
  `{ onPatch }` to the generated subscribe functions. The exported
  `mergeByKey(key)` helper builds the common keyed-array reducer. Subscribers
  without a reducer — older generated clients, `useQuerySuspense` — fall back
  to a full refresh automatically, and the new `Observer.PatchFanout(key,
  patched, refreshed)` event reports the split (embed `NoopObserver` to stay
  forward-compatible; direct `Observer` implementors must add the method).
  Patches deliver immediately (not batched with the request) and are meant
  for in-place updates; keep `TriggerRefresh` for structural changes (#237).
- Binary `Blob` responses: returning `aprot.Blob` (or `*aprot.Blob`) from a
  unary handler opts the result into binary delivery. Over WebSocket the
  payload is sent as a binary frame (4-byte header length + JSON header + raw
  payload — no base64 inflation); transports without binary frames (SSE,
  byte-stream) fall back to a `{"$blob": {contentType, data}}` JSON envelope.
  Generated TypeScript clients resolve a DOM `Blob` on every transport —
  methods are typed `Promise<Blob>`, and subscription refreshes deliver
  `Blob`s the same way. Only the explicit `Blob` type opts in, and only as a
  top-level result: plain `[]byte` results keep their base64 string encoding,
  and nested/streamed/parameter `Blob`s travel as ordinary JSON (#238).
- `ServerOptions.StreamChunking`: opt-in batching of streamed items. Instead
  of one wire frame per yielded item, consecutive items are batched into
  `stream_chunk` frames, flushed when any of three thresholds is reached —
  `MaxItems` (default 128), `MaxBytes` of marshaled items (default 64 KiB),
  or `MaxDelay` after the first buffered item (default 20ms), so a slow
  producer never holds delivered items back. This makes streaming viable for
  large collections (thousands of small records) where per-item framing and
  syscall overhead dominate. Batching is transparent to the generated
  TypeScript client's `AsyncIterable`, which still yields one item at a time,
  but enabling it requires a client generated from this aprot version — older
  generated clients do not understand `stream_chunk` frames. Nil (the
  default) keeps the existing per-item `stream_item` frames (#239).

### Fixed

- Fixed-size array fields (`[N]T`) no longer degrade to `any` in the generated
  TypeScript client. They map to a tuple type (`[4]float64` →
  `[number, number, number, number]`) for lengths up to 16 and to plain `T[]`
  above that; nested arrays and arrays of structs are mapped recursively, and
  struct element types get their own generated interface. Zod schemas emit
  `z.tuple([...])` (or `z.array(...).length(N)` above the cap) and OpenAPI
  schemas carry `minItems`/`maxItems`. `[N]byte` — named or not — maps to
  `string`, matching the base64 encoding go-json-experiment/json uses on the
  wire, and a `json:",format:array"` tag forces the fixed-length number-array
  shape (#240).

## [0.46.0] - 2026-07-04

### Added

- `Server.ServeStream(ctx, rw io.ReadWriteCloser, info ConnInfo)`: a
  transport-agnostic entry point that serves one connection over any byte
  stream using newline-delimited JSON framing — the stdio pipes of a child
  process (e.g. a Go backend embedded in an Electron app), a Unix domain
  socket, or a Windows named pipe. Stream connections participate fully in
  connect/disconnect hooks, first-message auth, middleware, subscriptions,
  streaming, and push. `MaxMessageSize` bounds inbound line length; the
  WebSocket keepalive/write-timeout options do not apply to raw streams (#234).
- The generated TypeScript client's `ClientTransport` interface (and
  `TransportCloseInfo`) is now exported, and `ApiClientOptions.transport`
  accepts a custom `ClientTransport` instance in addition to
  `'websocket' | 'sse'` — so the protocol can ride any message channel, such
  as an Electron preload/MessagePort bridge to a Go child process (#234).

### Changed

- `Generator.Generate()` now removes stale generated files: top-level `.ts`
  files in `OutputDir` that start with the `// Code generated by aprot. DO NOT
  EDIT.` marker but were not produced by the current run (leftovers from
  renamed or removed handler groups) are deleted so they cannot break the
  TypeScript build. Hand-written files, non-`.ts` files, and subdirectories
  are never touched (#233).
- The generated client's "never connected" rejection message now explains the
  fix: `Not connected: call client.connect() first — the client never connects
  automatically` (the `ConnectionError.reason` is unchanged). Docs and
  generated-code comments now state explicitly that `new ApiClient(...)` and
  `<ApiClientProvider>` do not open a connection — `client.connect()` is a
  required manual step (#233).

### Fixed

- A handler result that could not be marshaled (e.g. a `NaN` float, rejected
  by JSON) was silently dropped — the client received neither a response nor
  an error frame and the request hung forever. `sendResponse` now marshals up
  front and falls back to a `CodeInternalError` error frame on failure;
  `sendProtocolError` and `sendStreamEnd` resend without their `Data` payload
  when the payload is what fails to marshal, so terminal frames always reach
  the client (#235).

## [0.45.0] - 2026-07-01

### Added

- First-message authentication: `Server.OnAuth` validates a token the client
  sends over the connection — a WebSocket `auth` frame or the SSE `POST /rpc`
  body — instead of the URL, so secrets stay out of access/proxy/CDN logs.
  Includes a pending-auth state, a configurable `ServerOptions.AuthTimeout`
  (default 10s), and mid-session token refresh; the generated TS client gains a
  `getAuthToken` option and a `refreshAuth()` method (#153).
- Observability: an opt-in `Observer` (via `ServerOptions.Observer`) reporting
  connection open/close, request completion (method, duration, error code),
  subscription register/unregister, refresh fan-out, send-buffer pressure, and
  write timeouts, plus a pull-based `Server.Stats()` snapshot. No hot-path cost
  when unset; embed `NoopObserver` for forward-compatibility (#223).
- CORS support for the SSE and REST HTTP transports: `aprot.CORS(CORSOptions)`
  returns a closed-by-default `func(http.Handler) http.Handler` wrapper with
  `OPTIONS` preflight handling and credentials-safe origin echoing (#224).
- Per-connection and server-wide concurrency caps on `ServerOptions` —
  `MaxConcurrentRequests` (256), `MaxServerConcurrentRequests` (10000), and
  `MaxSubscriptions` (1024); a frame over a cap is rejected with the new
  `CodeTooManyRequests` (`-32004`) rather than spawning unbounded goroutines,
  each `-1` to disable (#222).
- Task lifecycle middleware: `tasks.Enable(registry, tasks.WithTaskMiddleware(mw))`,
  with `TaskMiddleware` / `TaskInfo` and ctx propagation through nested subtasks (#205, #211).
- Configurable request-param logging in the vanilla `LoggingMiddleware` (#212).
- Server hardening options on `ServerOptions` — `MaxMessageSize`, `WriteTimeout`,
  `PingInterval`, `PongTimeout` — plus WebSocket ping/pong keepalive (`-1` disables) (#208).
- Runtime JSON unwrapping for generic `sql.Null[T]` for the common `T`
  (`string`, `int`, `int64`, `int32`, `int16`, `float64`, `bool`, `time.Time`) (#213).
- CI: `govulncheck` and `gosec` jobs, and a Dependabot config for the Go modules,
  GitHub Actions, and the e2e / react-client npm packages (#207 P3).

### Changed

- TypeScript type mapping: a bare pointer `*T` (no `json:,omitempty`) now maps to
  `T | null` (required), `map[bool]V` to `Partial<Record<"true" | "false", V>>`,
  and `json.RawMessage` to `unknown` (#213).
- OpenAPI output is now valid 3.0.3: boolean `exclusiveMinimum`/`exclusiveMaximum`
  paired with `minimum`/`maximum`, `minItems`/`maxItems` for slice bounds, and
  `arg0`/`arg1` fallback path-param names matching the REST adapter (#213).
- `NewServer` clamps a misconfigured `PongTimeout` (≤ `PingInterval`) up to
  `2*PingInterval` so healthy connections aren't dropped (#207 P3).
- `SetCheckOrigin` (CSWSH mitigation) is now documented in README, doc.go, and APROT_AI.md (#208).

### Fixed

- TS codegen: a shared per-package enum/type file whose name collided with a
  same-named handler file was silently overwritten — dropping the enum/type
  definition and leaving dangling (self-)imports that failed `tsc`. Colliding
  shared files are now emitted as `{pkg}.types.ts` (#206).
- Stalled-client deadlock (per-frame write timeout; sends snapshotted outside the
  server lock), handler panic recovery on request/subscribe/refresh paths, and
  inbound size limits for WebSocket and SSE (#208).
- REST scalar path params and `sql.Null`-aware REST response marshaling (#208).
- Detached shared tasks (`context.WithoutCancel`) no longer auto-finalized (#208).
- Runtime lifecycle correctness: late-register races, `Server.Stop` hang, `userConns`
  leak on connect-hook rejection, subscription re-register / stale params, and small
  data races (#209).
- `tasks/` subpackage: `lastProgress` leak + trailing-flush, `ensureRoot` race,
  nil `*Task` on the REST path, `SharedSubTask` duplicate node, and owner-only
  shared-task cancel (#210).
- Zod codegen: unescaped string injection (enum values, `contains`/`startswith`/`endswith`),
  kind-aware `gt`/`lt`/`min`/`max`, `oneof` honored, and recursive schemas via `z.lazy()` (#213).
- Codegen rejects `time.Duration` fields at generation time (no default JSON
  representation in the v2 encoder) unless a `format:` option is set (#213).
- Kebab/camel acronym digit handling (`API2Handlers`) (#213).
- Invalid TypeScript identifiers are sanitized: non-identifier field keys are quoted,
  reserved-word param names are suffixed, and instantiated generic type names
  (`Box[int]`) are folded into valid identifiers everywhere they are emitted (#213).

### Security

- First-message auth keeps tokens out of URLs (and therefore out of access,
  reverse-proxy, and CDN logs); auth-hook errors are redacted to a generic
  message so internal detail isn't leaked to unauthenticated callers, and a
  mid-session refresh can't leak a prior identity's pushes (#153).
- Per-connection / server-wide concurrency and subscription caps bound the
  resource-exhaustion blast radius of a single misbehaving connection (#222).
- Static analysis (`gosec`) and vulnerability scanning (`govulncheck`) added to CI (#207 P3).

[Unreleased]: https://github.com/marrasen/aprot/compare/v0.67.0...HEAD
[0.67.0]: https://github.com/marrasen/aprot/compare/v0.66.0...v0.67.0
[0.66.0]: https://github.com/marrasen/aprot/compare/v0.65.0...v0.66.0
[0.65.0]: https://github.com/marrasen/aprot/compare/v0.64.0...v0.65.0
[0.64.0]: https://github.com/marrasen/aprot/compare/v0.63.0...v0.64.0
[0.63.0]: https://github.com/marrasen/aprot/compare/v0.62.0...v0.63.0
[0.62.0]: https://github.com/marrasen/aprot/compare/v0.61.0...v0.62.0
[0.61.0]: https://github.com/marrasen/aprot/compare/v0.60.0...v0.61.0
[0.60.0]: https://github.com/marrasen/aprot/compare/v0.59.0...v0.60.0
[0.59.0]: https://github.com/marrasen/aprot/compare/v0.58.0...v0.59.0
[0.58.0]: https://github.com/marrasen/aprot/compare/v0.57.0...v0.58.0
[0.57.0]: https://github.com/marrasen/aprot/compare/v0.56.0...v0.57.0
[0.56.0]: https://github.com/marrasen/aprot/compare/v0.55.0...v0.56.0
[0.55.0]: https://github.com/marrasen/aprot/compare/v0.54.0...v0.55.0
[0.54.0]: https://github.com/marrasen/aprot/compare/v0.53.0...v0.54.0
[0.53.0]: https://github.com/marrasen/aprot/compare/v0.52.0...v0.53.0
[0.52.0]: https://github.com/marrasen/aprot/compare/v0.51.0...v0.52.0
[0.51.0]: https://github.com/marrasen/aprot/compare/v0.50.0...v0.51.0
[0.50.0]: https://github.com/marrasen/aprot/compare/v0.49.1...v0.50.0
[0.49.1]: https://github.com/marrasen/aprot/compare/v0.49.0...v0.49.1
[0.49.0]: https://github.com/marrasen/aprot/compare/v0.48.0...v0.49.0
[0.48.0]: https://github.com/marrasen/aprot/compare/v0.47.1...v0.48.0
[0.47.1]: https://github.com/marrasen/aprot/compare/v0.47.0...v0.47.1
[0.47.0]: https://github.com/marrasen/aprot/compare/v0.46.0...v0.47.0
[0.46.0]: https://github.com/marrasen/aprot/compare/v0.45.0...v0.46.0
[0.45.0]: https://github.com/marrasen/aprot/compare/v0.44.0...v0.45.0
