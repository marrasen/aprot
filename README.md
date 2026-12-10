# aprot

**A**PI **P**rotocol for **R**eal-time **O**perations with **T**ypeScript

A Go library for building type-safe real-time APIs with automatic TypeScript client generation. WebSocket is the transport, with REST, MCP, and byte-stream adapters onto the same handlers.

> **Warning**
> This library is currently unstable and under active development. Breaking changes will occur between versions until v1.0.0 is released.

## Showcase

A taste of what writing an aprot app looks like. Define typed handlers in Go, declare refresh triggers, and your React components auto-update — no event wiring, no manual refetch.

**Go — `api/handlers.go`**

```go
// Enums are plain Go types. A Values() function exposes them to codegen,
// which emits a TypeScript const object + union type.
type JobStatus string

const (
    JobStatusPending JobStatus = "pending"
    JobStatusRunning JobStatus = "running"
    JobStatusDone    JobStatus = "done"
)

func JobStatusValues() []JobStatus {
    return []JobStatus{JobStatusPending, JobStatusRunning, JobStatusDone}
}

type Job struct {
    ID     string    `json:"id"`
    Title  string    `json:"title"`
    Status JobStatus `json:"status"`
}

type Handlers struct{ store *Store }

// Query — any client that calls useListJobs() is subscribed to the "jobs"
// trigger key and will auto-refresh whenever it fires.
func (h *Handlers) ListJobs(ctx context.Context) ([]Job, error) {
    aprot.RegisterRefreshTrigger(ctx, "jobs")
    return h.store.All(), nil
}

// Mutation — validation, typed errors, and a refresh that fans out to every
// subscribed client with zero client-side code.
func (h *Handlers) CreateJob(ctx context.Context, title string) (*Job, error) {
    if title == "" {
        return nil, aprot.ErrInvalidParams("title is required")
    }
    job := h.store.Add(title, JobStatusPending)
    aprot.TriggerRefresh(ctx, "jobs")
    return job, nil
}

// Long-running mutation. TriggerRefreshNow flushes the refresh queue
// mid-handler so subscribers observe the "running" state immediately;
// progress.Update streams progress to the caller via onProgress; and the
// final TriggerRefresh is batched to fire when the handler returns.
func (h *Handlers) RunJob(ctx context.Context, id string) error {
    progress := aprot.Progress(ctx)

    h.store.SetStatus(id, JobStatusRunning)
    aprot.TriggerRefreshNow(ctx, "jobs") // subscribers re-render with status=running

    for i := 1; i <= 5; i++ {
        progress.Update(i, 5, fmt.Sprintf("step %d/5", i))
        time.Sleep(200 * time.Millisecond)
    }

    h.store.SetStatus(id, JobStatusDone)
    aprot.TriggerRefresh(ctx, "jobs") // batched; flushed on return
    return nil
}
```

**React — `Jobs.tsx`**

```tsx
import {
    useListJobs,
    createJob,
    runJob,
    JobStatus,
    type JobStatusType,
} from './api/handlers'

export function Jobs() {
    // Subscribed query. Re-renders automatically whenever the server calls
    // TriggerRefresh(ctx, "jobs") — no useEffect, no event listener, no refetch.
    // The hook also exposes `mutate(action)`: a helper that runs an async
    // action and refetches this query on completion, so we can wire the
    // "Add job" button without juggling a separate mutation hook.
    const { data: jobs, isLoading, mutate } = useListJobs()

    if (isLoading) return <p>Loading…</p>

    return (
        <div>
            <button onClick={() => mutate((client) => createJob(client, 'Write the README'))}>
                Add job
            </button>

            <ul>
                {jobs?.map((job) => (
                    <li key={job.id}>
                        <strong>{job.title}</strong> — {labelFor(job.status)}
                        {job.status === JobStatus.Pending && (
                            <button onClick={() => mutate((client) => runJob(client, job.id, {
                                onProgress: (cur, total, msg) => console.log(`${msg} (${cur}/${total})`),
                            }))}>
                                Run
                            </button>
                        )}
                    </li>
                ))}
            </ul>
        </div>
    )
}

function labelFor(status: JobStatusType) {
    switch (status) {
        case JobStatus.Pending: return 'pending'
        case JobStatus.Running: return 'running'
        case JobStatus.Done:    return 'done'
    }
}
```

Open the component in two browser tabs, click "Add job" in one, and the other updates instantly.

## Features

- **Type-safe handlers** — define handlers with any signature; parameters become TypeScript arguments
- **Automatic TypeScript generation** — standalone functions, React hooks, typed errors, enum const objects
- **Go client** — a generated, standalone Go client (`aprot/client` + `NewGoGenerator`) with typed calls, streams, push events, and live subscriptions delivered on a channel; it copies the wire shape of every type, so a client program never imports server code
- **Streaming handlers** — return `iter.Seq[T]` / `iter.Seq2[K, V]` from Go and the generated client exposes `AsyncIterable<T>`, so UIs can populate lists item-by-item as results arrive
- **Binary Blob responses** — return `aprot.Blob` from a handler and the client receives a DOM `Blob`; delivered as a raw WebSocket binary frame (no base64 overhead), with an automatic JSON fallback for clients that decline binary and on the byte-stream transport
- **Subscription refresh** — server-driven auto-refresh: query handlers declare trigger keys, mutation handlers fire them to push updates to all subscribed clients
- **Subscription patches** — mutations push O(patch) partial updates to subscribed queries instead of re-sending the full result; clients apply them to the shared query cache via an `applyPatch` reducer, with automatic full-refresh fallback for clients that don't opt in
- **Query cache** — multiple React components using the same hook share a single server subscription and receive data from a shared cache; configurable per-hook or globally via `setQueryCacheEnabled`
- **Middleware** — server-level and per-handler middleware chains
- **Push events** — broadcast to all clients or target specific users
- **Hierarchical tasks** — nested task trees with progress tracking, streamed to clients (see [`tasks`](https://pkg.go.dev/github.com/marrasen/aprot/tasks) subpackage)
- **Shared tasks** — server-wide tasks visible to all clients with typed metadata, startable from any transport (a task started by an MCP tool or a REST call broadcasts to socket watchers); each client is told whether it owns the task (`isOwner`, per user) and whether it made the call (`startedHere`, per connection)
- **Task middleware** — opt-in `WithTaskMiddleware` wraps every task with a single `func(ctx, info, next) error` callback (mirrors `aprot.Middleware`); decorate ctx with your logger of choice (slog, zerolog, zap), observe start/completion/failure in one place
- **Progress reporting** — built-in support for long-running operations
- **Request cancellation** — clients cancel via AbortController; handlers see cancel cause
- **Connection lifecycle** — hooks for connect/disconnect, connection-scoped state, user targeting, user eviction (`DisconnectUser`)
- **Connection hardening** — per-request panic recovery, inbound message size limits, write timeouts that drop stalled clients, WebSocket keepalive pings, and per-connection / server-wide concurrency and subscription caps — all configurable via `ServerOptions`
- **Cross-origin control** — WebSocket origin checking (`SetCheckOrigin`) plus a closed-by-default `CORS` middleware for the REST and MCP HTTP endpoints
- **First-message auth** — authenticate with a token sent over the connection (`OnAuth`) instead of in the URL, with a pending-auth timeout, mid-session token refresh, and an `AllowAnonymous` mode for apps mixing public and protected APIs
- **Observability** — opt-in `Observer` hooks (connections, request latency/errors, subscriptions, refresh fan-out, send-buffer pressure) plus a pull-based `Stats()` snapshot and an `InFlightRequests()` dump that names a handler that never returned, with zero hot-path cost when unset
- **Automatic reconnection** — page visibility + network-aware, with linear backoff (1s, 2s, 3s, … capped at 10s by default) and a `connectTimeout` (default 10s) that fails a hung handshake instead of waiting out the browser's TCP timeout; `getConnectParams` (or a dynamic URL function) mints a fresh token on every attempt, `reconnectOnRejected` opts into retrying a rejected connection, and `connect()` / `reconnectNow()` cut a pending backoff short
- **Struct validation** — opt-in server-side validation via `go-playground/validator` struct tags, automatically enforced before handler dispatch
- **Input transformation** — declarative `transform` struct tags (`trim`, `trimleft`, `trimright`, `uppercase`, `lowercase`, `removeempty`) normalize fields before validation runs
- **Zod schema generation** — opt-in generation of Zod validation schemas alongside TypeScript interfaces
- **REST adapter** — serve handlers as REST/HTTP endpoints alongside WebSocket, with convention-based HTTP method detection and path parameter mapping
- **MCP adapter** — serve a curated subset of handlers as MCP tools for AI assistants, through the same pipeline, middleware and auth (`EnableMCP` + `aprot/mcp`)
- **OpenAPI generation** — opt-in OpenAPI 3.0 spec generation from handler metadata, including validation constraints from struct tags

## Installation

```bash
go get github.com/marrasen/aprot
```

## Documentation

**Go API** — the full reference, usage patterns, and examples live on pkg.go.dev:

- **[`aprot`](https://pkg.go.dev/github.com/marrasen/aprot)** — core library: handlers, registry, server, middleware, subscriptions, code generation
- **[`aprot/tasks`](https://pkg.go.dev/github.com/marrasen/aprot/tasks)** — hierarchical task trees, shared tasks, output streaming
- **[`aprot/client`](https://pkg.go.dev/github.com/marrasen/aprot/client)** — the Go client runtime: calls, streams, push events, and subscriptions over WebSocket or a byte stream (see [Go Client](#go-client); a generated example lives in `example/react/goclient`)

**Design** — what belongs in aprot and what stays consumer-owned, and the standing decisions behind the API:

- **[docs/scope.md](docs/scope.md)** — the transport-vs-policy rule: aprot owns how a call and its identity travel; it never owns what a credential means or what a caller may do

**Generated TypeScript** — the examples include committed generated code you can browse directly:

- **[React client](example/react/client/src/api/)** — query / stream / push hooks plus standalone async functions ([`client.ts`](example/react/client/src/api/client.ts), [`handlers.ts`](example/react/client/src/api/handlers.ts))
- **[Vanilla client](example/vanilla/client/static/api/)** — standalone functions, subscribe helpers ([`client.ts`](example/vanilla/client/static/api/client.ts), [`public-handlers.ts`](example/vanilla/client/static/api/public-handlers.ts))

## Quick Start

### 1. Define handlers

Handler methods accept `context.Context` as the first parameter and return either `error` or `(T, error)`:

```go
package api

import (
    "context"
    "github.com/marrasen/aprot"
)

type CreateUserRequest struct {
    Name  string `json:"name"`
    Email string `json:"email"`
}

type CreateUserResponse struct {
    ID    string `json:"id"`
    Name  string `json:"name"`
    Email string `json:"email"`
}

type UserCreatedEvent struct {
    ID   string `json:"id"`
    Name string `json:"name"`
}

type Handlers struct {
    Broadcaster aprot.Broadcaster
}

func (h *Handlers) CreateUser(ctx context.Context, req *CreateUserRequest) (*CreateUserResponse, error) {
    resp := &CreateUserResponse{ID: "1", Name: req.Name, Email: req.Email}
    h.Broadcaster.Broadcast(&UserCreatedEvent{ID: resp.ID, Name: resp.Name})
    return resp, nil
}
```

Parameters are positional — each Go parameter becomes a separate TypeScript argument. Names are extracted from Go source via AST parsing.

Results are serialized as JSON. A result that can't be encoded (e.g. a `NaN`/`Inf` float) is reported to the client as an internal error response rather than silently dropped, so the request never hangs.

### 2. Create the server

```go
package main

import (
    "net/http"
    "github.com/marrasen/aprot"
    "myapp/api"
)

func main() {
    handlers := &api.Handlers{}

    registry := aprot.NewRegistry()
    registry.Register(handlers)
    registry.RegisterPushEventFor(handlers, api.UserCreatedEvent{})

    server := aprot.NewServer(registry)
    handlers.Broadcaster = server

    http.Handle("/ws", server) // WebSocket
    http.ListenAndServe(":8080", nil)
}
```

### 3. Generate the TypeScript client

```go
//go:build ignore

package main

import (
    "github.com/marrasen/aprot"
    "myapp/api"
)

func main() {
    handlers := &api.Handlers{}
    registry := aprot.NewRegistry()
    registry.Register(handlers)
    registry.RegisterPushEventFor(handlers, api.UserCreatedEvent{})

    gen := aprot.NewGenerator(registry).WithOptions(aprot.GeneratorOptions{
        OutputDir: "../../client/src/api",
        Mode:      aprot.OutputReact, // or aprot.OutputVanilla
    })
    gen.Generate()
}
```

`Generate()` also removes stale output: any top-level `.ts` file in `OutputDir` that starts with the `// Code generated by aprot. DO NOT EDIT.` marker but wasn't produced by the current run (e.g. from a handler group you renamed or removed) is deleted, so leftovers can't break the TypeScript build. Hand-written files, non-`.ts` files, and subdirectories are never touched.

If you need the whole client as one file instead of a directory, `gen.GenerateTo(w io.Writer)` writes the same code unsplit — the same `ApiClient`, the same per-method functions, `subscribeX` helpers and (in React mode) hooks, rendered from the same templates. `Generate()` is still the better default: shared type files, Zod schemas, and stale-file cleanup all require a directory.

Generated names that would collide with a TypeScript reserved word get a trailing underscore, so a handler named `Delete` emits `export function delete_(...)` instead of a file that doesn't parse. This covers method, hook and push-handler names, applies on top of whatever a custom `NamingPlugin` returns, and is cosmetic only — the wire method stays `Handlers.Delete`. Handler parameter names are escaped the same way and are matched by position, so they never reach the wire either.

Generated output contains no `any`: Go fields declared as `any` / `interface{}` (and other types with no static TypeScript shape) are emitted as `unknown`. When such a field in practice always carries one concrete type, refine it with `Registry.OverrideFieldType` — a codegen-only override that leaves runtime serialization untouched:

```go
registry.OverrideFieldType(api.AuditEvent{}, "Payload", api.OrderPayload{})
// generated: payload?: OrderPayload (interface declared like any other type)
```

The tasks subpackage uses this internally: `tasks.EnableWithMeta[MyMeta](registry)` types `TaskNode.meta` / `SharedTaskState.meta` as `MyMeta`'s generated interface, so client code reads `task.meta?.myField` without casts; plain `tasks.Enable` leaves them `unknown`.

### 4. Use from TypeScript

**React:**

```tsx
import { ApiClient, ApiClientProvider, getWebSocketUrl } from './api/client';
import { useListUsers, createUser } from './api/handlers';

const client = new ApiClient(getWebSocketUrl());
client.connect(); // REQUIRED — the client never connects automatically

function App() {
    return (
        <ApiClientProvider value={client}>
            <UsersList />
        </ApiClientProvider>
    );
}

function UsersList() {
    // useListUsers() returns the live query plus a `mutate(action)` helper.
    // mutate runs an async action and refetches this query on completion;
    // its error/loading state is shared with the query itself.
    const { data, isLoading, error, mutate } = useListUsers();

    if (error) return <div>Error: {error.message}</div>;
    if (isLoading) return <div>Loading...</div>;

    return (
        <>
            <button onClick={() => mutate((c) => createUser(c, { name: 'New User' }))}>
                Add User
            </button>
            <ul>{data?.users.map(u => <li key={u.id}>{u.name}</li>)}</ul>
        </>
    );
}
```

> **⚠️ The client never connects automatically.** `new ApiClient(...)` only configures it, and `<ApiClientProvider>` is a plain context provider — neither opens the connection. If you skip `client.connect()`, nothing works: every hook and request fails with a `ConnectionError` (`'Not connected'`). Calling `client.connect()` without `await` (e.g. at module scope, as above) is fine — requests issued while connecting are buffered and flushed once the connection is ready. After the first successful `connect()`, auto-reconnect handles drops.
>
> `connect()` is cheap and idempotent: a no-op while connected or connecting, and an immediate attempt otherwise — including while a reconnect backoff is pending, in which case the backoff is abandoned rather than waited out. So call it whenever the connection needs to be live (after signing in, on resume) instead of caching an "already connected" flag; such a flag skips the call exactly when the socket has since dropped, and nothing opens a new one. `client.reconnectNow()` does the same without the connected/connecting no-op, for the rarer case where a socket the runtime left half-open still reports `'connected'`. Neither clears subscriptions or rejects in-flight requests the way `disconnect()` + `connect()` does.

> aprot does **not** generate per-handler mutation hooks. Either compose mutations through a query hook's `mutate(action)` helper (above), or call the generated function directly with `useApiClient()` (see [TypeScript Mutation Patterns](#typescript-mutation-patterns)). If you're upgrading from a version that generated `useXxxMutation()`, see [`MIGRATION_MUTATION_HOOKS.md`](MIGRATION_MUTATION_HOOKS.md) for an agent-runnable rewrite prompt.

**React Suspense (`useQuerySuspense`)** — pairs aprot's generated query functions with React 19's `use()` hook for components that prefer declarative loading boundaries:

```tsx
import { Suspense } from 'react';
import { ApiClient, ApiClientProvider, getWebSocketUrl, useQuerySuspense } from './api/client';
import { listUsers, getUser } from './api/handlers';

function UsersList() {
    const data = useQuerySuspense(listUsers);            // no params
    return <ul>{data.users.map(u => <li key={u.id}>{u.name}</li>)}</ul>;
}

function UserView({ id }: { id: string }) {
    const user = useQuerySuspense(getUser, id);          // typed params
    return <h1>{user.name}</h1>;
}

function App() {
    return (
        <ApiClientProvider value={client}>
            <Suspense fallback={<p>Loading…</p>}>
                <UsersList />
            </Suspense>
        </ApiClientProvider>
    );
}
```

A single generic hook handles every handler — no per-method Suspense hook is generated. The hook opens a server subscription on first read (using the same `TriggerRefresh` machinery as `useQuery`), suspends until the first response arrives, then replaces the cached promise on each subsequent push so live updates flow without re-suspending. Errors propagate to the nearest error boundary. Requires React 19+.

**Keeping previous data across param changes** — query hooks default to `keepPreviousData: true`: when a param change starts a reload, the hook keeps showing the previous params' data instead of flashing an empty loading state (opt out per hook with `{ keepPreviousData: false }`). The selector behind it is exported for hand-written stores that call the generated RPC functions imperatively — a state store outside React that re-derives this pattern tends to get it subtly wrong:

```typescript
import { selectWithPreviousData, type SubscriptionSnapshot } from './api/client';

const prev: { current: SubscriptionSnapshot<Draft> | null } = { current: null };

// On each store update, derive what the UI should show:
const effective = selectWithPreviousData(prev, { data, error, isLoading });
```

The returned snapshot carries the previous `data` through the reload's null gap but always the **current** `error` and `isLoading` flags — kept data never masks the loading or error state, which is the invariant worth centralizing.

**With auth tokens** — `getConnectParams` is resolved on *every* connection attempt, including auto-reconnects, so short-lived tokens (Clerk etc.) stay fresh while the base URL stays static:

```typescript
const client = new ApiClient(getWebSocketUrl(), {
    getConnectParams: async () => ({ token: await getToken() }),
});
client.connect();
```

Passing a URL *function* instead of a string works the same way and is still supported. A plain string URL freezes the token at construction time — the first connect succeeds and every reconnect after expiry is rejected.

> Short-lived JWTs, rejection retries, first-message auth and React StrictMode wiring: **[docs/auth.md](docs/auth.md)**.

**Vanilla:**

```typescript
import { ApiClient, getWebSocketUrl } from './api/client';
import { createUser, onUserCreatedEvent } from './api/public-handlers';

const client = new ApiClient(getWebSocketUrl());
await client.connect(); // REQUIRED — the client never connects automatically

const user = await createUser(client, { name: 'Alice', email: 'alice@example.com' });

onUserCreatedEvent(client, (event) => {
    console.log('User created:', event);
});
```

## TypeScript Mutation Patterns

aprot deliberately generates **only query / stream / push hooks** — there is no `useXxxMutation()` hook. Two patterns cover every mutation:

### Pattern 1 — query-scoped `mutate(action)` (refetch on completion)

Every `useXxx()` query hook returns a `mutate` helper alongside `data` / `isLoading` / `error`. It accepts either a `Promise` or a `(client: ApiClient) => Promise<unknown>` thunk, runs the action, and refetches the query on success. The action's errors are captured in the hook's `error` field, and `isLoading` covers both the action and the subsequent refetch.

```tsx
import { useListTodos } from './api/todos';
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

The thunk receives the `ApiClient` instance the hook is already bound to, so you don't need to call `useApiClient()` separately. A bare `Promise` is also accepted — useful when composing multiple operations: `mutate(Promise.all([addTodo(c, a), addTodo(c, b)]))`.

Server-side `aprot.TriggerRefresh(...)` already pushes refreshed data to subscribed queries, so for many flows you don't need the explicit refetch. Reach for Pattern 1 when you want the same component's loading indicator to cover both the action and the refresh.

### Pattern 2 — raw async function via `useApiClient()`

When there's no surrounding query (no list to refetch), call the generated function directly. Generated standalone functions are typed `Promise<TRes>` that throw `ApiError` (protocol error) or `ConnectionError` (transport error) on failure — no hidden state machine, no ambiguous return values.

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
            const todo = await addTodo(client, { title: 'Buy milk' });
            toast(`Created ${todo.id}`);
        } catch (err) {
            setError(err as Error);
            if (err instanceof ApiError && err.isValidationFailed()) {
                // field-level error UI
            }
        } finally {
            setIsLoading(false);
        }
    };

    return <button onClick={onClick} disabled={isLoading}>Add</button>;
}
```

You manage `isLoading` / `error` / `AbortController` yourself. The trade-off is honest: the function does what its type says.

### Why no mutation hooks?

A previous version of aprot generated `useXxxMutation()` hooks whose `mutate()` swallowed errors and returned `undefined as TRes` on failure. The `Promise<TRes>` type lied at runtime; `void` mutations couldn't distinguish success from "not yet called"; and the only correct after-success pattern (`useEffect([data])`) was non-obvious. The two patterns above cover the same ground without the foot-guns. See [`MIGRATION_MUTATION_HOOKS.md`](MIGRATION_MUTATION_HOOKS.md) for a rewrite prompt that AI agents can run against an existing codebase.

### Catching errors globally with `<ApiClientErrorProvider>`

Patterns 1 and 2 wire errors per call site. When a component (or app) fans out to many hooks and ad-hoc client calls and just wants a single place to surface failures, drop in `<ApiClientErrorProvider>` and read from `useApiClientError()`:

```tsx
import {
  ApiClient, ApiClientProvider, ApiClientErrorProvider,
  useApiClient, useApiClientError,
} from './api/client';

const client = new ApiClient(`ws://${location.host}/ws`);

function App() {
    return (
        <ApiClientProvider value={client}>
            <ApiClientErrorProvider>
                <ErrorBanner />
                <UsersPanel />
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

The client reports its own failures: every `request`, `subscribe`, and `requestStream` call that fails is announced through `client.onRequestError`, and the provider subscribes to that. Generated hooks (`useListUsers`, `useQuery`, `mutate`, `useStream`) flow up without per-hook wiring, and so does a module that imports the client directly and never touches React — reporting is a property of the client, not of how you got hold of it.

Alongside `error`, `useApiClientError()` returns a `source: { struct, method } | null` parsed from the wire name (e.g. `'Todos.CreateTodo'` → `{ struct: 'Todos', method: 'CreateTodo' }`), so a banner can name the call that failed. `source` is `null` exactly when `error` is `null`. If a caller invokes the client with a wire name that has no dot, `struct` is `''` and `method` holds the full name.

Only the latest error is held; `clear()` resets it. The provider observes errors but does **not** swallow them — calls still throw, so per-hook `error` fields and explicit `try/catch` keep working. Without an `<ApiClientErrorProvider>` above, nothing subscribes and `useApiClientError()` throws — adoption is fully opt-in.

The same reporting is available without React, in vanilla output too. `client.onRequestError(listener)` fires for every failed call the client makes, with the error and its `{ struct, method }` source, and returns an unsubscribe function (multiple listeners are supported):

```ts
const stop = client.onRequestError((err, source) => {
    logger.warn(`${source.struct}.${source.method} failed: ${err.message}`);
});
```

It is an observer, not a handler: the error is still thrown to the caller afterwards.

## Streaming Handlers

Handlers can return `iter.Seq[T]` (Go 1.23+) and each yielded value is delivered to the client as a separate websocket message. The generated TypeScript function returns an `AsyncIterable<T>`, so you can consume results with `for await` and render them as they arrive — ideal for progressive list population, large result sets, or any handler whose output is naturally lazy.

```go
import "iter"

type User struct {
    ID   string `json:"id"`
    Name string `json:"name"`
}

func (h *Handlers) ListUsers(ctx context.Context) (iter.Seq[*User], error) {
    return func(yield func(*User) bool) {
        for rows.Next() {
            var u User
            if err := rows.Scan(&u.ID, &u.Name); err != nil {
                return
            }
            if !yield(&u) {
                return // client canceled
            }
        }
    }, nil
}
```

```typescript
import { listUsers } from './api/handlers';

for await (const user of listUsers(client)) {
    appendUserToList(user); // renders each row as it arrives
}
```

The generated function name and signature reflect the Go method's return type — `iter.Seq[T]` produces `AsyncIterable<T>` instead of `Promise<T>`. There's no naming prefix; consumers see `listUsers()` for both unary and streaming handlers, and TypeScript distinguishes them by return type.

React variant — the generated `useListUsers()` hook accumulates items into local state and restarts the stream on parameter change:

```tsx
function UserList() {
    const { items, done, error, isLoading } = useListUsers();
    return (
        <ul>
            {items.map((u) => <li key={u.id}>{u.name}</li>)}
            {isLoading && <li>Loading more…</li>}
            {error && <li>Error: {error.message}</li>}
        </ul>
    );
}
```

Cancellation works exactly like any other request: break out of the `for await` loop, pass an `AbortSignal`, or unmount the React component, and the handler's `ctx` is canceled — the next `yield` returns `false` and the iterator stops. Streaming handlers also support `iter.Seq2[K, V]`, which surfaces as `AsyncIterable<[K, V]>` on the TypeScript side.

A stream started while the client is connecting or reconnecting waits for the connection, like a request, and starts once it is ready (after auth, when `getAuthToken` is set). Bound the wait with an `AbortSignal`. If the client gives up and becomes `'disconnected'`, the stream fails with the connection error. A stream already running when the connection drops ends with that error and is not resumed.

Streaming handlers are WebSocket and byte-stream only. Registering one via `RegisterREST` panics at registration time since REST cannot deliver multi-message responses over a single HTTP request.

### Chunked delivery for large streams

By default every yielded item is its own wire frame, which is wasteful when a handler streams thousands of small records (framing and syscall overhead dwarf the payload). Enable **stream chunking** to batch consecutive items into single `stream_chunk` frames:

```go
server := aprot.NewServer(registry, aprot.ServerOptions{
    StreamChunking: &aprot.StreamChunking{
        MaxItems: 128,       // flush after this many items (default 128)
        MaxBytes: 64 << 10,  // ... or this many marshaled bytes (default 64 KiB)
        MaxDelay: 20 * time.Millisecond, // ... or this long after the first buffered item (default 20ms)
    },
})
```

A chunk is flushed as soon as *any* threshold is reached, and `MaxDelay` bounds the extra latency for slow producers: a stalled iterator never holds already-yielded items back for more than that long. `&aprot.StreamChunking{}` enables chunking with all defaults. Batching is completely transparent to the generated client — the `AsyncIterable` still yields one item at a time — but it does require a client generated from the same aprot version, since older generated clients don't understand `stream_chunk` frames. Chunking applies to every streaming handler on the server; leave `StreamChunking` nil to keep per-item frames.

### Middleware and streaming handlers

Middleware sees a streaming handler return as soon as the iterator value is in hand — *not* after every row has been streamed. For unary handlers that's the normal post-handler hook point; for streams, the duration and success you see at that moment reflect the time it took to produce the iterator, not the time to drain it. To observe the real end of a stream (duration, item count, cancellation cause, panic), register a callback via `aprot.OnStreamComplete(ctx, fn)`:

```go
func Logging(next aprot.Handler) aprot.Handler {
    return func(ctx context.Context, req *aprot.Request) (any, error) {
        start := time.Now()
        aprot.OnStreamComplete(ctx, func(err error, items int) {
            slog.Info("stream done",
                "method", req.Method,
                "dur", time.Since(start),
                "items", items,
                "err", err)
        })
        result, err := next(ctx, req)
        if info := aprot.HandlerInfoFromContext(ctx); info != nil &&
            info.Kind != aprot.HandlerKindUnary {
            // Streaming handler: the hook above will fire when iteration
            // finishes. Preflight errors (handler returned (nil, err)) never
            // invoke the hook — log them here instead.
            if err != nil {
                slog.Error("stream preflight error",
                    "method", req.Method, "dur", time.Since(start), "err", err)
            }
            return result, err
        }
        slog.Info("unary done",
            "method", req.Method, "dur", time.Since(start), "err", err)
        return result, err
    }
}
```

The `err` passed to the hook distinguishes every termination path:

| Termination | `err` value |
|---|---|
| Clean completion (iterator returned normally) | `nil` |
| Client canceled (`break`, `AbortSignal`, `cancel()`) | `aprot.ErrClientCanceled` |
| Client disconnected mid-stream | `aprot.ErrConnectionClosed` |
| Server shutdown | `aprot.ErrServerShutdown` |
| Handler panicked mid-stream | wrapped recover value |
| Transport send failure | underlying transport error |

Use `errors.Is(err, aprot.ErrClientCanceled)` etc. to distinguish. The hook also receives `items int` — the number of elements successfully yielded to the client (for `iter.Seq2`, each `(key, value)` pair counts as one).

`OnStreamComplete` is a no-op on a unary handler's context — the hooks slot is only populated when the dispatcher sees a streaming return type. Middleware that calls it on every request (as in the example above) works uniformly across both.

## Binary Blob Responses

Return `aprot.Blob` (or `*aprot.Blob`) from a handler to deliver raw binary data — images, PDFs, file downloads — without base64 inflation:

```go
func (h *FileHandlers) GetAvatar(ctx context.Context, userID string) (aprot.Blob, error) {
    data, err := h.store.Avatar(userID)
    if err != nil {
        return aprot.Blob{}, err
    }
    return aprot.Blob{ContentType: "image/png", Data: data}, nil
}
```

The generated client method is typed `Promise<Blob>` and resolves a DOM `Blob`:

```typescript
const avatar = await getAvatar(client, userId);
imgEl.src = URL.createObjectURL(avatar); // avatar.type === 'image/png'
```

Over WebSocket the payload travels as a binary frame (a 4-byte header length, a small JSON header, then the raw bytes). A client that declines binary frames, and the byte-stream transport, fall back to a JSON envelope carrying base64 data, which the client converts back into a `Blob` automatically — the resolved type never depends on the transport. Subscription refreshes (`subscribeGetAvatar`, `useGetAvatar`) deliver `Blob`s the same way.

If you are writing your own WebSocket client rather than using the generated one, see **[docs/binary-frames.md](docs/binary-frames.md)** for the frame format and a reference decoder. A client that handles only text frames silently drops `Blob` responses: the call never settles and there is no server-side trace, which is easily mistaken for a server deadlock.

A client that would rather not decode binary at all can decline it for the lifetime of the connection by passing `binary=0` on the upgrade URL:

```js
const ws = new WebSocket('wss://example.com/ws?binary=0');
```

`Blob` results then arrive as the same JSON `$blob` envelope the byte-stream transport uses, at the cost of base64 inflation. The `config` frame the server sends immediately after the upgrade reports the mode in effect as `binaryFrames`, so a client can confirm what it negotiated before making its first call rather than discovering it by hanging. An unrecognized value fails the upgrade with `400 Bad Request` — a typo that silently re-enabled binary frames would reinstate the very hang the parameter prevents.

Binary delivery is opt-in via the `Blob` type and applies to top-level results only. A plain `[]byte` result keeps its base64 string encoding, and a `Blob` nested inside another struct, streamed as an item, or passed as a parameter travels as ordinary JSON (`{contentType?, data}` with base64 `data`).

## Subscription Cost

A subscription costs the server almost nothing while idle: a small entry in two maps, with no goroutine, timer, or polling. The cost comes when a trigger fires: the server re-runs the handler once for every subscription registered on that key, so plan for *fan-out × handler cost* per trigger. Use [Subscription Patches](#subscription-patches) when the change is small and the result is large.

Only the first run of a subscribe takes a request slot, and the server allows `MaxConcurrentRequests` (256 by default) per connection. That limit is shared with calls and streams. The generated client keeps about 64 subscribe frames waiting for their first answer and queues the rest, so a page with hundreds of subscriptions, and the resubscribe after every reconnect, stays well under it. The trade-off: if 64 first runs are slow, later subscriptions wait for them. The total a connection may hold is `MaxSubscriptions` (1024 by default).

## Subscription Patches

`TriggerRefresh` re-runs the subscribed query and re-sends the **entire result** — on a several-thousand-row list, every small mutation costs a full re-serialization and a megabyte-scale frame. `PatchSubscription` pushes just the change instead:

```go
// Query handler — declares the trigger key as usual. The keys of one call form
// one composite key, so only TriggerRefresh(ctx, "photos", folderID) refreshes
// this query; TriggerRefresh(ctx, "photos") does not.
func (h *PhotoHandlers) ListPhotos(ctx context.Context, folderID string) ([]Photo, error) {
    aprot.RegisterRefreshTrigger(ctx, "photos", folderID)
    return h.store.ListPhotos(folderID)
}

// Mutation — pushes an O(patch) update instead of re-sending the list.
func (h *PhotoHandlers) SetRating(ctx context.Context, folderID, id string, rating int) error {
    h.store.SetRating(id, rating)
    return aprot.PatchSubscription(ctx, PhotoPatch{ID: id, Rating: rating}, "photos", folderID)
}
```

React hooks opt in with an `applyPatch` reducer, applied to the shared query-cache snapshot so every component using the hook re-renders with the patched data — no refetch, no full-result frame:

```typescript
const { data } = useListPhotos(folderId, { applyPatch: mergeByKey('id') });
```

`mergeByKey('id')` covers the common case — a keyed array shallow-merged with `{id, ...partialFields}` patches (single or arrays). Wrapped results take a one-liner: `applyPatch: (data, patch) => ({ ...data, photos: mergeByKey('id')(data.photos, patch) })`. Vanilla clients receive patches through the generated subscribe functions: `subscribeListPhotos(client, folderId, cb, onErr, { onPatch })`.

Providing a reducer is what declares patch support to the server. Subscribers without one — older generated clients, `useQuerySuspense`, or hooks that simply don't pass `applyPatch` — automatically fall back to the classic full refresh, so mixed fleets stay consistent, and `Observer.PatchFanout` reports how many subscribers took each path. Patches are delivered immediately (not batched with the surrounding request) and are meant for in-place updates to existing entries; keep firing `TriggerRefresh` for structural changes such as added or removed items.

## Validation

Add `validate` struct tags to request structs and enable validation on the registry. Validation is opt-in — nothing changes unless you call `SetValidator`.

```go
type CreateUserRequest struct {
    Name  string `json:"name"  validate:"required,min=2,max=100"`
    Email string `json:"email" validate:"required,email"`
    Age   int    `json:"age"   validate:"gte=13,lte=120"`
}

// Enable validation
registry.SetValidator(aprot.NewPlaygroundValidator())
```

Invalid requests are automatically rejected with structured errors (code `-32604`) before reaching your handler. Uses [go-playground/validator](https://github.com/go-playground/validator) — see their docs for the full tag reference.

The structured error payload (a `[]FieldError`) flows through to the generated TypeScript client. Catch `ApiError` and use the exported `getValidationErrors` helper to map server-side failures to per-field UI state without re-implementing the type-narrowing dance:

```typescript
import { ApiError, getValidationErrors } from "./api/client";

try {
    await api.users.update(input);
} catch (err) {
    const fields = getValidationErrors(err);
    if (fields) {
        for (const f of fields) setFieldError(f.field, f.message);
        return;
    }
    if (err instanceof ApiError) {
        // Other server error — generic toast, etc.
    }
    throw err;
}
```

`getValidationErrors` returns `null` for any error that isn't a `CodeValidationFailed` response, so the same form-submit catch block can handle both validation failures and other errors with a single check. The `FieldError` interface mirrors the Go `FieldError` struct in `validate.go`.

### Input transformation

Normalize incoming fields with `transform` struct tags. Transforms run **after** JSON decoding and **before** validation, so rules like `required,min=1` see the cleaned value. No registry setup required — a field is transformed iff it carries a `transform:""` tag.

```go
type SignupRequest struct {
    Email    string   `json:"email"    transform:"trim,lowercase" validate:"required,email"`
    Username string   `json:"username" transform:"trim"            validate:"required,min=3"`
    Slug     string   `json:"slug"     transform:"trimleft=/,lowercase"`
    Tags     []string `json:"tags"     transform:"trim,removeempty"`
}
```

Supported ops, applied in the order listed:

| Op                       | Type         | Behavior                                          |
|--------------------------|--------------|---------------------------------------------------|
| `trim`                   | string       | `strings.TrimSpace`                               |
| `trimleft` / `trimright` | string       | `TrimLeft` / `TrimRight`; optional `=cutset` (defaults to whitespace) |
| `uppercase` / `lowercase`| string       | `strings.ToUpper` / `strings.ToLower`             |
| `removeempty`            | `[]string`   | drop empty elements (apply after `trim` to also drop whitespace-only) |

Transforms recurse into nested structs and slices of structs, and they handle `*string` fields (nil pointers are left alone).

### Zod Schemas

Enable Zod to generate TypeScript validation schemas from the same struct tags:

```go
gen := aprot.NewGenerator(registry).WithOptions(aprot.GeneratorOptions{
    OutputDir: "client/src/api",
    Mode:      aprot.OutputReact,
    Zod:       true, // generates .schema.ts files
})
```

This produces `{handler}.schema.ts` files with Zod schemas for any struct that has `validate` tags:

```typescript
import { z } from 'zod';

export const CreateUserRequestSchema = z.object({
    name: z.string().min(2).max(100),
    email: z.string().min(1).email(),
    age: z.number().int().min(13).max(120),
});
```

A few validate-tag semantics worth knowing when designing your request structs:

- **`omitempty` on a string** (`validate:"omitempty,url,max=500"`) mirrors `go-playground/validator`'s server behavior: the empty string is the Go zero value, so subsequent rules are skipped. The generated Zod schema wraps the chain in `z.union([z.literal(""), ...]).optional()`, so `""` and `undefined` both pass — useful for optional form fields where the browser submits `""` rather than omitting the key. `omitempty` on non-string kinds just appends `.optional()`.
- **`sql.NullString` / `sql.NullInt64` / `sql.NullTime` / `sql.NullBool` / `sql.Null[T]`** are unwrapped on both sides: the TypeScript type becomes `T | null` and the Zod schema becomes `z.<base>().nullable()`, with any `validate` tag constraints still applied to the inner type. The generic `sql.Null[T]` is unwrapped at runtime for the common `T` (`string`, `int`, `int64`, `int32`, `int16`, `float64`, `bool`, `time.Time`); exotic instantiations fall back to the raw `{"V":…,"Valid":…}` object.
- **`oneof` becomes a literal union.** `validate:"oneof=red green blue"` generates `z.enum(["red", "green", "blue"])` (or a `z.union` of `z.literal(...)` for numeric kinds), and `gt`/`lt` on strings and slices are translated to the equivalent length bounds (`z.string()` has no numeric `.gt()`). Map size constraints are dropped (`z.record()` has no length method).
- **`url` and `email` are absolute-only** because that's how `go-playground/validator` defines them upstream. `validate:"url"` rejects app-internal paths like `/images/123/mobile`, and `email` is strict about the formats it accepts. Not an aprot choice — just a footgun to know about so you don't fight it for half an hour. If you need relative URLs, fall back to `validate:"max=500"` or a custom validator.
- **Slice and map element types are substituted into parent schemas.** A field of type `[]EventLink` whose element struct has its own `validate` tags becomes `Links: z.array(EventLinkSchema)` in the parent — not `z.array(z.any())`. Combined with `validate:"dive"` on the parent slice, this means the same `dive` tag drives both server-side element validation (via `go-playground/validator`) and client-side element validation (via the substituted Zod schema). Primitive elements (`[]string`, `[]int`, `map[string]bool`) get a typed `z.array(z.string())` / `z.record(z.string(), z.boolean())` etc. Self-referential and mutually recursive struct references are wrapped in `z.lazy(() => XSchema)` so they load without a temporal-dead-zone error. Slices of slices, slices of maps, and anonymous-struct elements still fall through to `z.any()`.

A few type-mapping rules worth knowing: a bare pointer `*T` (no `json:,omitempty`) becomes `T | null` (it is always sent, as `null` when nil), while `*T` with `omitempty` stays optional `?: T`; a fixed-size array `[N]T` becomes a TypeScript tuple `[T, T, ...]` for `N ≤ 16` and plain `T[]` above that (`[4]float64` → `[number, number, number, number]`, with `z.tuple([...])` in the Zod schema and `minItems`/`maxItems` in OpenAPI), except `[N]byte`, which — like `[]byte` — is base64-encoded on the wire and becomes `string`; `map[bool]V` becomes `Partial<Record<"true" | "false", V>>`; `json.RawMessage` becomes `unknown`; and `time.Duration` becomes `number`, encoded as int64 nanoseconds.

A duration needs no struct tag. json/v2 has no default representation for one, so aprot sets nanoseconds — the encoding v1 `encoding/json` has always used — for every duration it marshals. An explicit `json:"d,format:sec"` (or `milli`, `micro`, `nano`) still wins and still generates `number`; `format:units` ("1m30s") and `format:iso8601` ("PT1M30S") generate `string`.

Do not add `format:nano` by hand. Before v0.61.0 aprot rejected a bare duration and asked for that tag, and the tag is not free: since Go 1.27, plain `encoding/json` rejects any struct holding a format-tagged field, because the v1 API cannot opt in to format tags. If you also persist the type with `encoding/json`, the tag breaks loading and saving it. Delete the tags you already have.

## Connection Errors

Connection-level failures surface as a structured `ConnectionError` (separate from `ApiError`, which represents a structured server-side error response). It extends `Error`, so existing `instanceof Error` catches keep working — switch on `err.reason` to render appropriate UI:

```typescript
import { ConnectionError } from './api/client';

try {
    await addTodo(client, { title: 'Buy milk' });
} catch (err) {
    if (err instanceof ConnectionError) {
        switch (err.reason) {
            case 'offline':         return showBanner('You appear to be offline.');
            case 'server-rejected': return showError('Session expired. Please sign in.');
            case 'server-closed':   return showError(`Server closed: ${err.closeReason ?? err.closeCode}`);
            case 'network-error':   return showError('Connection failed. Retrying…');
            case 'manual':          return; // we initiated the disconnect
        }
    }
    throw err;
}
```

Reasons:

| Reason | When |
|---|---|
| `offline` | `navigator.onLine` was `false` at failure time. |
| `server-rejected` | The server sent an `ApiError` with code `ConnectionRejected` (e.g. invalid session) before closing, or a first-message `auth_error` failed the handshake. The original `ApiError` is attached as `err.cause`. |
| `server-closed` | Transport closed cleanly after the WebSocket upgrade completed. `err.closeCode` and `err.closeReason` carry the WebSocket `CloseEvent` fields. |
| `network-error` | Pre-upgrade failure or close code 1006 — refused, unreachable, TLS, or HTTP error during the WebSocket upgrade. Browsers deliberately collapse these into one bucket; finer classification is not achievable from JS. Also used when the handshake exceeded `connectTimeout`, and reported once (without closing) when an open connection has delivered no `config` frame after `connectTimeout`. |
| `connect-params-failed` | The URL function or `getConnectParams` threw before any transport activity — typically a token-provider fetch failing. The thrown error is attached as `err.cause`. The normal reconnect backoff still applies, so this distinguishes "my token service is down" from "the socket dropped". |
| `manual` | The caller invoked `client.disconnect()`. |

The same `ConnectionError` instance is delivered to:

- **In-flight `request` / `requestStream` calls** — pending promises reject with it when the connection drops.
- **`request()` issued while disconnected** — rejects synchronously with the most recent `ConnectionError`, falling back to `'offline'` (when `navigator.onLine === false`) or `'manual'`.
- **`onConnectionError(listener)`** — register a listener to drive UI like an "Offline" banner. Multiple listeners supported; returns an unsubscribe function. `getLastConnectionError()` returns the most recently observed error or `null`.

```typescript
const off = client.onConnectionError((err) => {
    if (err.isOffline()) showOfflineBanner();
    else hideOfflineBanner();
});
```

**Oversized messages fail locally.** The server announces its `MaxMessageSize` in the `config` frame. The client refuses a request, stream, or subscription whose frame is larger, with a `MessageTooLargeError` carrying `size` and `limit` (bytes of UTF-8 JSON). Sent anyway, the frame would make the server close the connection and fail every call on it; refused locally, only that call fails and the connection stays up. An oversized subscription reports the error through `onError` and is dropped, since it would fail again on every reconnect.

```typescript
try {
    await importRows(client, rows);
} catch (err) {
    if (err instanceof MessageTooLargeError) showError(`The import is ${err.size} bytes; the server accepts ${err.limit}.`);
}
```

The client sends nothing on a connection until that connection's `config` frame arrives, so every frame, including calls queued while connecting or reconnecting, is checked against the limit of the server it goes to. A server that disables the limit (`MaxMessageSize: -1`) or predates the field gets no local check.

**Rejections are terminal by default** — after a `server-rejected` failure the client stops auto-reconnecting, which is the right response to a real sign-out. For short-lived credentials, where a rejection is usually an expired token, propagation lag just after sign-in, or clock skew, opt into retries with `reconnectOnRejected` (pair it with `getConnectParams` / `getAuthToken` so each retry carries a fresh token):

```typescript
const client = new ApiClient(getWebSocketUrl(), {
    getConnectParams: async () => ({ token: await getToken() }),
    reconnectOnRejected: { delayMs: 2000, maxAttempts: 5 }, // or just `true`
});
```

`getLastRejection()` returns the `ApiError` from the most recent rejection (`null` after the next successful connect), so a UI can tell "session expired, sign in again" from "server unreachable" — unlike `getLastConnectionError()`, it is not overwritten by later transport failures. In React, `useConnection()` exposes it as `rejection`. `disconnect()` cancels any pending retry.

> Full recipe for short-lived JWTs (Clerk etc.), including React StrictMode wiring: **[docs/auth.md](docs/auth.md)**.

## Server Hardening & Security

The server protects itself from misbehaving clients out of the box, and every limit is configurable through `ServerOptions`:

```go
server := aprot.NewServer(registry, aprot.ServerOptions{
    MaxMessageSize: 1 << 20,          // max inbound WS frame size (default 4 MiB)
    WriteTimeout:   10 * time.Second, // drop peers that stop reading (default 30s)
    PingInterval:   30 * time.Second, // WebSocket keepalive ping interval (default 30s)
    PongTimeout:    60 * time.Second, // drop peers with no inbound traffic (default 60s)
    PushTimeout:    5 * time.Second,  // drop peers that hold up a push (default 5s)

    MaxConcurrentRequests:       256,   // in-flight requests per connection (default 256)
    MaxServerConcurrentRequests: 10000, // in-flight requests across all connections (default 10000)
    MaxSubscriptions:            1024,  // active subscriptions per connection (default 1024)
})
```

Set any of these to `-1` to disable it. Defaults apply when the field is zero.

- **Panic recovery** — a panic in a handler (or middleware) is recovered per request and sent to the client as an internal error. One buggy handler cannot take down the process, and the guarantee holds on every transport and dispatch path: a socket request gets an error frame, a stream gets a terminal `stream_end` frame, a server-driven subscription refresh gets an error frame on the subscription id, a REST request gets a 500 JSON error, and an MCP tool call gets a tool result with `isError` set — never a dropped connection. Clients receive a generic `handler panicked` message on all of these paths; a panic value can embed internal state (a token, a DSN), so the value and stack go only to `ServerOptions.Logger`. The one exception is `http.ErrAbortHandler`: the REST and MCP adapters re-panic it into `net/http`, preserving the stdlib's abort-the-response-quietly convention. A panicking `OnAuth` hook is recovered the same way and reported to the client as a plain `authentication failed` — the auth boundary's redaction rule applies to a panic value like it does to any other non-`ProtocolError` — and anything the hook set before panicking stays set, so set the address and the principal provider last.

  The guarantee covers handlers and request-path middleware. **Task middleware that panics *after* calling `next()`** is the one case outside it: by then the task entry point has already returned, so there is no caller to receive the panic and no client to send an error to. It is re-raised on the task's goroutine rather than swallowed, so a bug there is loud instead of silent. A task middleware panic *before* `next()` is handed back to the caller and behaves like any other.
- **Message size limits** — oversized WebSocket frames close the connection.
- **Write timeout** — a client that stops reading is disconnected once a write blocks longer than `WriteTimeout`.
- **Push timeout** — `Broadcast`, `PushToUser` and `Conn.Push` wait for room when a connection's send buffer is full. A WebSocket connection that writes no frame for `PushTimeout` during that wait is closed, so a client that stops reading holds up the caller once, for `PushTimeout`, and the other clients keep receiving. The client reconnects and re-subscribes; pushes sent while it was away are not replayed. A client that keeps reading stays connected however slow it is: the push waits its turn behind the frames ahead of it. Raise `PushTimeout` when one frame can take longer than that to send on your slowest link. Set `-1` to wait until `WriteTimeout` closes the connection. The byte-stream transport ignores `PushTimeout`, as it ignores `WriteTimeout`: a stdio peer cannot reconnect.
- **Keepalive** — the server pings on `PingInterval` and drops connections with no inbound traffic for `PongTimeout`, so half-open connections (NATs, dropped Wi-Fi) are cleaned up. `PongTimeout` must exceed `PingInterval`; if it's set lower, `NewServer` clamps it to `2*PingInterval` rather than dropping healthy connections.
- **Concurrency caps** — a single connection can otherwise pin unbounded work: every inbound frame runs on its own goroutine and a connection can register unlimited subscriptions (each amplifying server-side `TriggerRefresh` fan-out). `MaxConcurrentRequests` bounds in-flight requests per connection, `MaxServerConcurrentRequests` bounds them across the whole server, and `MaxSubscriptions` bounds active subscriptions per connection. A frame over a cap is rejected with `CodeTooManyRequests` (`-32004`; the TS client exposes `err.isTooManyRequests()`) rather than spawning more goroutines. A streaming handler holds its request slot until the stream ends.

### Origin checking (cross-site WebSocket hijacking)

By default the WebSocket upgrader accepts **any** `Origin` header so non-browser clients work out of the box. If your deployment authenticates browsers with **cookies**, you must restrict origins — otherwise any website a logged-in user visits can open an authenticated WebSocket to your server from their browser. `SameOriginCheck` is the recommended argument:

```go
server.SetCheckOrigin(aprot.SameOriginCheck())                          // production
server.SetCheckOrigin(aprot.SameOriginCheck("http://localhost:5173"))   // with a dev proxy
```

It accepts a request when the `Origin` header's host equals the request's `Host` (case-insensitive, port included), or when the whole origin matches one of the extra origins verbatim (case-insensitive, trailing slash tolerated). The extras exist for dev proxies — Vite's `changeOrigin: true` rewrites `Host` to the backend while forwarding the browser's `:5173` origin, so strict same-origin alone would break the dev loop. A missing, unparseable, or `null` Origin is rejected, and `null` cannot be allowlisted.

Hand-rolled checks are easier to get wrong than they look — substring or suffix matching lets `app.example.com.evil.com` through, `https://host:9999` must not match `host`, and `Origin: null` from sandboxed iframes must not count as same-origin — which is why the helper exists. The one sharp edge it keeps: browsers always send `Origin` on a WebSocket handshake, so rejecting a missing header is correct for browser-facing deployments, but it will reject non-browser clients that omit it. Deployments mixing both on one endpoint should keep a custom func:

```go
server.SetCheckOrigin(func(r *http.Request) bool {
    return r.Header.Get("Origin") == "" || // non-browser clients send no Origin
        aprot.SameOriginCheck()(r)
})
```

Token-based auth (e.g. a token passed via the connection URL) is not affected by this, but setting an origin check is still good hygiene for browser-facing deployments.

### CORS for REST & MCP (cross-origin browser clients)

The REST and MCP endpoints are plain HTTP, so a cross-origin browser app calling them needs CORS response headers and `OPTIONS` preflight handling — the HTTP-transport counterpart to WebSocket origin checking. `aprot.CORS` returns a standard `func(http.Handler) http.Handler` wrapper you can put in front of any transport:

```go
cors := aprot.CORS(aprot.CORSOptions{
    AllowedOrigins:   []string{"https://app.example.com"},
    AllowCredentials: true, // required for cookie-authenticated browsers
    // AllowedMethods / AllowedHeaders / ExposedHeaders / MaxAge optional
})

http.Handle("/api/", http.StripPrefix("/api", cors(rest)))   // REST adapter
http.Handle("/mcp", cors(mcpHandler))                        // MCP adapter
```

- **Closed by default** — construct the wrapper only where you want cross-origin access; nothing is loosened otherwise. An `Origin` that isn't allowed receives no CORS headers, so the browser blocks the response while same-origin and non-browser clients are unaffected.
- **Credentials caveat** — cookie/`Authorization` requests need `AllowCredentials: true` **paired with explicit origins**. The browser rejects `Access-Control-Allow-Origin: *` alongside credentials, so `CORS` echoes the exact matched origin instead of `*` in that case (same class of concern as the CSWSH note above).
- **Preflight** — `OPTIONS` requests carrying `Access-Control-Request-Method` are answered directly (`204`) with the allowed methods/headers and `Access-Control-Max-Age`; they never reach your handlers.

### First-message authentication

Instead of putting a token in the WebSocket URL (`ws://…/ws?token=<jwt>`) — where it leaks into access/proxy/CDN logs — the client can send it *over the connection* as its first message. Register an `OnAuth` hook to validate it:

```go
server.OnAuth(func(ctx context.Context, conn *aprot.Conn, token string) error {
    claims, err := verify(token)
    if err != nil {
        return aprot.ErrAuthFailed("invalid token")
    }
    conn.SetUserID(claims.Subject)
    return nil
})
```

On the client, supply a token callback — the generated client sends `{type:'auth',token}` and waits for `auth_ok` before flushing any requests:

```typescript
const client = new ApiClient(getWebSocketUrl(), { getAuthToken: () => getToken() });
// mid-session refresh, no reconnect:
await client.refreshAuth(freshToken);
```

- **Pending-auth state** — with a hook registered, a new connection must authenticate before any request/subscribe runs; earlier frames are rejected with `auth_error`, and a connection that doesn't authenticate within `ServerOptions.AuthTimeout` (default 10s, `-1` disables) is closed.
- **Mid-session refresh** — the same `auth` frame on a live connection updates the token/identity without reconnecting. A *failed* refresh keeps the existing session (a live connection is never downgraded). `refreshAuth()` before the connection's `config` frame has arrived rejects; the handshake authenticates with `getAuthToken` once it does.
- **Set the address and the provider last.** Run every check first, then call `conn.SetUserID` / `conn.SetPrincipalProvider` once success is certain. A hook that fails keeps whatever it already set — aprot does not undo those calls, because your hook made them. A hook that sets either and *then* fails leaves the connection resolving the new principal and `PushToUser` delivering to the new address, after the client was sent `auth_error`. The same holds for a panic: it is recovered, not rewound. Verify first, set last, and that state cannot arise.
- **Backward compatible** — with no `OnAuth` hook, connections behave exactly as before (URL-token via `OnConnect` still works). `ErrAuthFailed` uses code `-32005`; the TS client exposes `err.isAuthFailed()`.
- **Anonymous-friendly mode** — `ServerOptions.AllowAnonymous` keeps the hook but admits unauthenticated connections, for apps that mix public and protected APIs on one endpoint. Anonymous connections run immediately with `conn.UserID() == ""` and no auth timeout; a client that authenticates later upgrades the live session in place, and a token that *is* offered and rejected still closes the connection. Gate protected handlers on the principal (`aprot.PrincipalFrom(ctx)`) in the handler or in middleware — admitting the connection is not authorizing the call, and neither the address nor connection presence is an authorization input.

```go
server := aprot.NewServer(registry, aprot.ServerOptions{AllowAnonymous: true})
server.OnAuth(authHook) // anonymous viewers simply omit getAuthToken client-side
```

> Short-lived JWTs (Clerk etc.), rejection retries and React StrictMode wiring: **[docs/auth.md](docs/auth.md)**.

### Request identity: the principal

"Who is asking" is a property of each handler execution, not of a socket. aprot carries a request-scoped **principal** — an opaque value your auth resolves to — in the context: `aprot.WithPrincipal(ctx, p)` attaches it, `aprot.PrincipalFrom(ctx)` reads it back (nil when anonymous). Authorize on the principal; never infer identity from `aprot.Connection(ctx)`, whose non-nil result only means "there is a socket here".

Population per transport:

- **Sockets** — register a `PrincipalProvider` on the connection, typically from `OnAuth`. It runs once per execution — requests, subscribes, and **server-driven subscription refreshes** — so a revoked or upgraded identity takes effect without a reconnect. A provider error fails the execution with that error before middleware runs.

```go
server.OnAuth(func(ctx context.Context, conn *aprot.Conn, token string) error {
    if _, err := verify(token); err != nil {
        return aprot.ErrAuthFailed("invalid token")
    }
    conn.SetPrincipalProvider(func(ctx context.Context) (any, error) {
        return lookupUser(ctx, token) // memoize per session with a TTL of your choosing
    })
    return nil
})
```

- **REST / MCP** — a wrapping `http.Handler` that authenticates the request attaches the resolved principal directly: `r = r.WithContext(aprot.WithPrincipal(r.Context(), user))`.
- **REST / MCP with a detached connection** — a wrapper that installs a connection (`aprot.WithConnection` + `server.NewDetachedConn()`, so connection-shaped middleware runs unchanged) can register a `PrincipalProvider` on it instead, and aprot resolves it for the request. One auth setup then serves sockets and request-scoped transports alike.

**Precedence:** when both are present, an explicit `WithPrincipal` upstream wins and the provider does not run — the wrapper that authenticated the request is the authority on that execution. `aprot.WithPrincipal(ctx, nil)` counts as resolved too, so an explicit anonymous result is never overwritten. A provider error fails the execution before middleware runs, with its own wire code.

Because the provider runs per execution, the natural way to bound identity lookups is a session cache **you** own: memoize the resolver keyed by credential or session ID with a TTL, and revocation takes effect within that TTL on every transport at once. Resolving once in `OnAuth` and returning the snapshot is the degenerate cache (TTL = connection lifetime).

The principal is distinct from `Conn.UserID`: **UserID is an address** — the key `PushToUser`/`DisconnectUser` use to find connections — while **the principal is an authorization input**. Set both when they coincide.

### Request address: `UserID(ctx)`

The address has its own seam, so a handler can name where its caller is reachable without knowing which transport the call arrived on. `aprot.UserID(ctx)` resolves the first non-empty of: the value attached with `aprot.WithUserID(ctx, id)`, then `aprot.Connection(ctx).UserID()`. It returns `""` when the execution carries no address.

- **Sockets** — `conn.SetUserID(id)` as before, typically from `OnAuth` or auth middleware. `UserID(ctx)` reads it through the connection.
- **REST / MCP** — the same wrapping `http.Handler` that attaches the principal attaches the address next to it:

```go
ctx := aprot.WithPrincipal(r.Context(), user)
ctx = aprot.WithUserID(ctx, user.ID)
next.ServeHTTP(w, r.WithContext(ctx))
```

`aprot.WithUserID(ctx, "")` is ignored and falls through to the connection, so a wrapper that forwards a header unconditionally never blanks an attached connection's address.

Two properties worth knowing:

- **The address is read through, not snapshotted at dispatch.** A handler in the very request whose middleware called `conn.SetUserID` sees the new address, and a server-driven subscription refresh after a mid-session re-authentication fans out to where the user is *now*. The trade-off is that the address can change while a handler runs — read it once into a local when you need a consistent value.
- **Never authorize on the address.** It answers "where do I reach this user", not "who is asking"; a non-empty address is not evidence that the caller authenticated. That is the principal's job.

### Revoking access mid-session (`DisconnectUser`)

Auth middleware can deny a removed user's *new* requests, but an already-open connection stays authenticated — still counted, still targetable by `PushToUser`. When you delete a user or revoke their access, close their sockets too:

```go
n := server.DisconnectUser(userID) // returns the number of connections closed
```

`DisconnectUser` closes every connection currently associated with the user ID (the identity set via `conn.SetUserID`), across all transports:

- **Graceful close** — a close frame is sent where the transport supports one, and the connection's in-flight requests are canceled with `ErrConnectionClosed`.
- **Full teardown** — subscriptions are unregistered and `OnDisconnect` hooks run through the normal disconnect path.
- **Safe by default** — concurrent-use safe, a no-op (returning `0`) for unknown user IDs, and it never closes a connection that has since re-authenticated as a different user.

## Observability

Wire aprot into Prometheus, OpenTelemetry, or structured logs by registering an `Observer` — aprot takes no dependency on a metrics library, it just calls your callbacks on key events. Observation is **opt-in**: with no observer the hot path allocates nothing.

```go
type metrics struct{ aprot.NoopObserver } // embed NoopObserver, override what you need

func (metrics) RequestCompleted(e aprot.RequestEvent) {
    requestDuration.WithLabelValues(e.Method, strconv.Itoa(e.Code)).Observe(e.Duration.Seconds())
}
func (metrics) SendBufferFull(*aprot.Conn) { sendBufferFull.Inc() } // early backpressure signal

server := aprot.NewServer(registry, aprot.ServerOptions{Observer: metrics{}})
```

Events: `ConnectionOpened` / `ConnectionClosed`, `RequestCompleted` (method, subscribe flag, duration, error code), `SubscriptionRegistered` / `SubscriptionUnregistered`, `RefreshFanout` (trigger key + fan-out size), `SendBufferFull` (slow-consumer backpressure — the precursor to a stalled-client drop), `WriteTimedOut`, and `SlowConsumerClosed` (a connection held up a push for `PushTimeout` and was closed).

- **Embed `NoopObserver`** so you implement only the events you care about and stay forward-compatible as new ones are added.
- **Hot-path discipline** — callbacks run synchronously on the server's hot paths and may fire concurrently, so keep them fast and non-blocking; offload heavy work to a goroutine.
- **Cardinality** — `Method` is bounded by your handler set, but per-user / per-connection labels can explode a metrics backend; aggregate those.
- **Gauges** — `server.Stats()` returns a pull-based snapshot (`Connections`, `Subscriptions`, `InFlightRequests`, `OldestRequestAge`) for periodic scraping, rather than tracking those from events.

#### Finding a handler that never returns

A handler that blocks forever — on a channel send with no receiver, a mutex, or a syscall — never unwinds, so the `defer` that unregisters its request never runs. Its goroutine stays parked and its request ID stays taken. Closing the connection cancels pending requests, but that only helps a handler that watches its context, and on a connection held open for a working shift or for days that bound is weak anyway.

Two numbers in `Stats()` make that visible:

```go
st := server.Stats()
log.Printf("conns=%d subs=%d inflight=%d oldest=%v",
    st.Connections, st.Subscriptions, st.InFlightRequests, st.OldestRequestAge)
```

`InFlightRequests` that only ever grows, or an `OldestRequestAge` that climbs past anything your slowest handler should take, means something is stuck. To find out *which* method, take a snapshot:

```go
inflight := server.InFlightRequests() // ConnID, UserID, RequestID, Method, Subscribe, Age
sort.Slice(inflight, func(i, j int) bool { return inflight[i].Age > inflight[j].Age })
for _, r := range inflight[:min(5, len(inflight))] {
    log.Printf("stuck? %s age=%v conn=%d user=%s", r.Method, r.Age, r.ConnID, r.UserID)
}
```

`Conn.InFlightRequests()` gives the per-connection count on its own. All three walk the connections' request maps, so they are sized for periodic scraping or a threshold dump, not for calling per request.

**What is counted:** the four socket dispatch paths — unary request, streaming request, subscribe first-run, and server-driven subscription refresh (`Subscribe` is true for the last two). REST and MCP calls are **not** counted: they are request-scoped, with no registered connection to hold the bookkeeping, so a REST-only deployment sees `InFlightRequests` stay at 0 while a handler is parked forever. Your HTTP server's own in-flight metrics cover those paths; these numbers cover the socket ones, where the connection outlives the request and nothing else is watching.

`Age` is floored at zero. One snapshot shares a single clock read, so ages are comparable with each other, and a request that starts mid-walk reports 0 in place of a negative duration.

aprot deliberately does not decide what "too slow" means — there is no threshold option and no slow-request event. How long a handler may legitimately run is your policy, and you already have the numbers to alert on it.

### Server-side error logging

Set `ServerOptions.Logger` (a `*slog.Logger`) to receive server-side error logs; nil uses `slog.Default()`. Currently logged: response-encode failures — a handler result that cannot be marshaled (e.g. a NaN float) is reported to the client as an internal error *and* logged with the method name, so operators see the failure even when no client surfaces it — and handler panics, logged with the method name, panic value, and stack trace. Clients only receive a generic message, so this log line is the only place the panic value and stack appear. `server.Logger()` returns the effective logger (the configured one, or `slog.Default()`), so adapters and middleware can write to the same sink.

```go
server := aprot.NewServer(registry, aprot.ServerOptions{
    Logger: slog.New(slog.NewJSONHandler(os.Stderr, nil)),
})
```

## REST Adapter

Serve your handlers as REST/HTTP endpoints alongside WebSocket. Use `RegisterREST` for REST-only handlers, or `EnableREST` to expose a WebSocket handler via REST as well:

```go
registry.Register(&handlers)          // WebSocket only
registry.RegisterREST(&todos)         // REST only
registry.Register(&shared)            // WebSocket...
registry.EnableREST(&shared)          // ...and also REST
```

The generated TypeScript client contains socket-reachable groups only: `RegisterREST`-only groups are skipped, since generated client functions for them would call over the socket where their methods deliberately do not exist. Consume REST-only handlers over HTTP (the OpenAPI spec covers them).

```go
rest := aprot.NewRESTAdapter(registry)
http.Handle("/api/", http.StripPrefix("/api", rest))
```

Mapping conventions:
- **Group name** → path prefix: `Users` → `/users`
- **Method name** → path segment: `UpdateUser` → `/update-user`
- **Primitive params** → path parameters: `func(ctx, id string, ...)` → `/{id}`
- **Struct param** → JSON request body
- **HTTP method** inferred from name prefix: `Get`/`List` → GET, `Create`/`Add` → POST, `Update` → PUT, `Set` → PATCH, `Delete`/`Remove` → DELETE

Example: `func (h *Users) UpdateUser(ctx context.Context, id string, req *UpdateReq) error` becomes `PUT /users/update-user/{id}` with JSON body.

Access the HTTP request in middleware via `aprot.HTTPRequestFromContext(ctx)`.

REST requests run through the same request pipeline as WebSocket, via the transport-agnostic `Server.Invoke` entry point: middleware sees `aprot.HandlerInfoFromContext(ctx)` and `aprot.RequestFromContext(ctx)`, server middleware registered with `server.Use(...)` applies to REST requests too, and refresh triggers work — a handler that calls `aprot.TriggerRefresh(ctx, ...)` during a REST mutation refreshes subscribed WebSocket clients. All of this requires a `Server` built from the same registry; without one, REST falls back to adapter + group middleware only (`RegisterRefreshTrigger` remains subscribe-only, and REST itself cannot subscribe).

On request-scoped transports `aprot.Connection(ctx)` is **nil** — connection presence means "there is a socket here", never "the caller authenticated", so don't gate auth on it. A wrapper that authenticates the request itself can still hand middleware a **detached connection**: `server.NewDetachedConn()` returns a `*Conn` bound to no socket — the per-connection value store and `SetUserID`/`UserID` work, push fan-out never sees it — and `aprot.WithConnection(ctx, conn)` attaches it to the request context (e.g. in a wrapping `http.Handler` after validating a token).

`conn.Detached()` reports whether there is a transport behind a connection. Use it when code can either push to a live client or return the payload in its response, so it picks a path up front instead of calling `Push` and handling `ErrDetachedConn`:

```go
if conn := aprot.Connection(ctx); conn != nil && !conn.Detached() {
    conn.Push(ProgressEvent{Percent: 50}) // live socket
}
```

It answers a transport question only. A detached connection carries no authentication state, and aprot exposes none at the connection level — authorize on `aprot.PrincipalFrom(ctx)`.

## MCP Adapter

> **Experimental.** This adapter's API may change without notice, and without a
> breaking-change entry, until the first real consumer arrives — there are none
> yet, and the MCP specification itself churns (the adapter pins revision
> `2025-06-18`). The handlers it serves are not experimental; only the
> adapter's own surface is. It is kept because it is the second consumer of
> aprot's request-scoped dispatch seam, and CI exercises it through the
> invariant matrix — see [`docs/scope.md`](docs/scope.md).


Serve selected handlers as MCP (Model Context Protocol) tools, so an AI assistant calls the same handlers the browser does — through the same pipeline, the same middleware, and the same auth. Exposure is per-method opt-in, mirroring REST: signatures designed for a typed TS client are often hostile to a model, so you curate a subset and set model-facing names, descriptions and behavior hints:

```go
registry.Register(&TodoHandlers{})
registry.EnableMCP(&TodoHandlers{}, aprot.MCPOptions{Tools: map[string]aprot.MCPTool{
    "ListTodos":  {ReadOnly: true, Idempotent: true},
    "CreateTodo": {Description: "Add a todo item to the list."},
    "DeleteTodo": {Name: "remove_todo", Destructive: true},
}})

server := aprot.NewServer(registry)
http.Handle("/mcp", mcp.NewAdapter(server, mcp.Options{ServerName: "todos", ServerVersion: "1.0.0"}))
```

The adapter (`github.com/marrasen/aprot/mcp`) is a stateless `http.Handler` implementing the MCP Streamable HTTP transport for tool serving: `initialize`, `ping`, `tools/list`, and `tools/call`. Tool calls dispatch through `Server.Invoke`, so `TriggerRefresh` from a tool call refreshes subscribed WebSocket clients like any other mutation. Tool calls carry no connection (`aprot.Connection(ctx)` is nil, as on REST) unless your own wrapper installed one via `aprot.WithConnection` — gate protected tools on your own auth, e.g. a wrapping `http.Handler` that validates the `Authorization` header and attaches the resolved identity with `aprot.WithPrincipal`.

- **Tool names** default to snake_case of the wire method (`TodoHandlers.CreateTodo` → `todo_handlers_create_todo`); override per tool.
- **Descriptions** come from handler godoc (the same comments that feed OpenAPI and the generated TS client), overridable per tool. Struct field godoc and `validate` tags flow into the input schema via `Registry.SchemaFor`.
- **Input schemas**: a handler with a single struct parameter takes the struct as the arguments object (the model-friendly common case); other signatures map each parameter to a named property.
- **Hints** (`ReadOnly`, `Destructive`, `Idempotent`, `OpenWorld`) are emitted as MCP tool annotations, which clients use to decide e.g. what needs user confirmation.
- **Errors**: argument problems are JSON-RPC protocol errors; errors returned by the handler become tool results with `isError` set, so the model can read them and retry.
- **Registration modes**: every mode works with `EnableMCP`. For a group whose only surface should be MCP, use `RegisterMCP`: no WebSocket dispatch, no REST routes, no OpenAPI entry, and no generated TypeScript client functions — a curated model-facing tool group never becomes browser API surface. The adapter panics at construction if a `RegisterMCP` group has no tools enabled, since such a group would be reachable nowhere.

```go
registry.RegisterMCP(&AssistantTools{}, authMiddleware)
registry.EnableMCP(&AssistantTools{}, aprot.MCPOptions{Tools: map[string]aprot.MCPTool{
    "SearchOrders": {ReadOnly: true},
}})
```

### Baked godoc for deployed binaries

Godoc extraction reads Go source from disk, which deployed binaries don't have — so OpenAPI descriptions, REST parameter names and MCP tool descriptions would silently come up empty in production. `aprot.GenerateSourceDocsGo(registry, "api")` emits a Go file (commit it, regenerate alongside the TS clients) whose `RegisterSourceDocs(registry)` bakes the docs into the build:

```go
// in your generate tool:
src, _ := aprot.GenerateSourceDocsGo(registry, "api")
os.WriteFile("../../api/sourcedocs_gen.go", src, 0o644)

// in your server setup:
registry := api.NewRegistry(...)
api.RegisterSourceDocs(registry)
```

The generators (`GenerateSourceDocsGo`, the TypeScript and Go client generators) return an error when a handler group's source isn't on disk, instead of emitting output without godoc and parameter names. A generator built with `-trimpath` (for example through `GOFLAGS`) still finds the source: the recorded `<module path>/<dir>` paths are mapped back to the main or workspace module, and to dependency modules through `go list`. At runtime, extraction stays best-effort, since a deployed binary has no source. The OpenAPI generator follows the runtime rules, because servers often build the spec at runtime: it never fails over missing source, and under `-trimpath` it can't find handler groups from dependency modules. When you generate the spec at build time, call `RegisterSourceDocs` on the registry first to get the full docs.

## OpenAPI Generation

Generate an OpenAPI 3.0 spec from your handlers. Only handlers registered with `RegisterREST` are included:

```go
oag := aprot.NewOpenAPIGenerator(registry, "My API", "1.0.0")
spec, _ := oag.Generate()     // *OpenAPISpec
data, _ := oag.GenerateJSON() // []byte
```

Use `WithBasePath` when the API is mounted behind a proxy or at a non-root path:

```go
oag := aprot.NewOpenAPIGenerator(registry, "My API", "1.0.0").
    WithBasePath("/rest/api/v1.0")
// paths: "/rest/api/v1.0/todos/create-todo", etc.
```

Validation tags flow into the spec: `validate:"gte=12,lte=110"` → `minimum: 12, maximum: 110`, `validate:"email"` → `format: "email"`.

## Byte-Stream Transport (Electron, stdio, sockets)

`Server.ServeStream` serves a single connection over any `io.ReadWriteCloser` using newline-delimited JSON framing — one protocol message per line, in both directions. It reaches byte streams the HTTP handlers can't: the stdio pipes of a child process, a Unix domain socket, or a Windows named pipe. Stream connections participate fully in hooks, first-message auth, middleware, subscriptions, streaming, and push.

```go
// stdio: the parent process (e.g. an Electron main process that spawned
// this binary) is the single client.
server.ServeStream(ctx, struct {
    io.Reader
    io.WriteCloser
}{os.Stdin, os.Stdout}, aprot.ConnInfo{})

// or one connection per accepted socket (Unix domain socket, named pipe, TCP):
for {
    c, err := ln.Accept()
    if err != nil {
        break
    }
    go server.ServeStream(ctx, c, aprot.ConnInfo{RemoteAddr: c.RemoteAddr().String()})
}
```

`ServeStream` blocks until the connection ends: it returns `nil` on a normal close (peer EOF, `ctx` canceled, server `Stop`), or the rejection error when a connect hook refused the connection. `MaxMessageSize` bounds inbound line length, but the WebSocket keepalive/write-timeout options don't apply — a raw byte stream has no ping frames or deadlines, so liveness is the stream's own lifetime (manage the peer process or socket, and cancel `ctx` to end the connection).

On the client side, the generated `ApiClientOptions.transport` accepts a custom `ClientTransport` instance in addition to the `'websocket'` string, so the same protocol can ride any message channel:

```ts
import { ApiClient, type ClientTransport } from './api/client';

class BridgeTransport implements ClientTransport {
    // e.g. forward over an Electron preload/MessagePort bridge to the
    // Go child process; deliver inbound lines to onMessage as strings.
    ...
}

const client = new ApiClient('bridge:', { transport: new BridgeTransport() });
client.connect();
```

Forward every server frame, including the first one, `config`: the client waits for it before sending anything, with no time limit, because the server sends it only after its connect hooks finish. If none has arrived after `connectTimeout`, `onConnectionError` gets one `network-error` that says so, and the client keeps waiting. That error is cleared when the frame arrives and the client connects. While the wait is overdue, `reconnectNow()` and a page wake (tab visible, browser online) drop the waiting socket and start a fresh attempt. `ServeStream` sends `config` once, when the stream starts. So a bridge that keeps one stream open across client reloads, or drops frames sent before the client attaches, must keep the `config` frame and deliver it on every `connect()`, or open a new stream for each client connection. To refuse oversized frames locally the way the built-in transport does, implement the optional `setMaxMessageSize(limit)`: the client passes it the server's `maxMessageSize`, and `send()` throws a `MessageTooLargeError` for a larger frame, measured as it goes onto the channel. A `send()` that throws fails only the call that built the frame.

**Electron note:** a renderer can open `ws://127.0.0.1:<port>` directly, so for most Electron apps the simplest wiring is still a loopback WebSocket to the spawned Go process — pair it with `OnAuth` (a spawn-time random token) and `SetCheckOrigin` so other local processes and browser tabs can't connect. Use `ServeStream` + a custom `ClientTransport` when you want no listening port at all: Go child speaks NDJSON on stdio to the main process, which relays to the renderer over a `MessagePort`.

## Go Client

Go programs can call an aprot server too, with the same live subscriptions the React hooks get. The client speaks the existing JSON protocol, so the server needs no changes. It has two parts:

- **`github.com/marrasen/aprot/client`** — the runtime: connect, auth, reconnect, calls, streams, push events, subscriptions. It does not import the aprot server package.
- **`aprot.NewGoGenerator`** — generates a typed client package from your `Registry`, with one method per handler.

### Generate the client

```go
gen := aprot.NewGoGenerator(registry).WithOptions(aprot.GoGeneratorOptions{
    OutputDir:   "../../goclient",
    PackageName: "goclient",
})
if _, err := gen.Generate(); err != nil {
    log.Fatal(err)
}
```

This writes one file, `client.gen.go`. It holds a `Client` with one field per handler group, a Go copy of every type the handlers use, enum constants, `ErrCode<Name>` constants for registered errors, and an `On<Event>` method per push event. Like the TypeScript generator, `Generate()` removes stale aprot-generated `.go` files from `OutputDir`.

The generated types reproduce the **wire shape**, not the server's Go types, so the client package never imports server code:

- Your own types are copied with identical `json` tags. Two types with the same name from different packages get their package name as a prefix (`OtherItem`).
- Standard-library types (`time.Time`, `time.Duration`, `json.RawMessage`, …) are used directly.
- `sql.Null*` becomes a pointer (`*string`, `*int64`, …), since the server sends the value or `null`.
- `aprot.Blob` becomes `client.Blob`.
- A type with its own `MarshalJSON`/`MarshalText` becomes its wire shape: `string` or `bool` when it marshals to one, otherwise `jsontext.Value`. A registered enum with its own marshaler becomes a string type whose constants are the marshaled values. Its zero value may not mean "zero" to the server (for example `""` for a money type that expects `"0.00"`), so set such fields explicitly.
- To use a third-party type directly instead of its wire shape, list its package in `ImportTypes`, for example `ImportTypes: []string{"github.com/google/uuid"}`. A listed package must not import your server code (the generator can only refuse the aprot package itself), and its types must not contain `sql.Null*` fields, which the client does not flatten.

### Use it

```go
rc, err := client.Dial(ctx, "ws://localhost:8080/ws", client.Options{
    AuthToken: func(ctx context.Context) (string, error) { return token, nil }, // optional
})
if err != nil {
    log.Fatal(err)
}
api := goclient.New(rc)
defer api.Close()

user, err := api.Handlers.GetUser(ctx, "42")
```

`Dial` returns once the first connection is up, or returns its error. After that the client reconnects on its own. A call in flight when the connection drops fails with `client.ErrConnectionLost` and is not retried. A call made while reconnecting waits for the connection, so give it a `ctx` deadline. Server errors come back as `*client.Error`; check them with `client.HasCode(err, client.CodeForbidden)`.

### Subscriptions

Every unary handler that returns a result gets a `Subscribe<Method>` that returns a `*client.Subscription[T]`. Each new result arrives on its channel `C`. Subscribe once, outside the loop, and always close the subscription when you stop reading it:

```go
user := api.Handlers.SubscribeGetUser(ctx, "42")
defer user.Close()
users := api.Handlers.SubscribeListUsers(ctx)
defer users.Close()

for {
    select {
    case u, ok := <-user.C:
        if !ok {
            return user.Err()
        }
        // update one user
    case all, ok := <-users.C:
        if !ok {
            return users.Err()
        }
        // update the user list
    case <-ctx.Done():
        return ctx.Err()
    }
}
```

- **The newest value wins.** `C` holds one value. A reader that falls behind gets the latest result, never a backlog, and never holds up the connection. Every result is a full snapshot, so a skipped one loses nothing.
- **Reconnects are invisible.** The client re-subscribes, and the fresh result arrives on the same `C`. It keeps about 64 subscribe frames waiting for their first answer and queues the rest, so re-sending hundreds of subscriptions stays well under the server's `MaxConcurrentRequests` limit (256 per connection, shared with calls and streams).
- **Ending it.** `Close()` or cancelling `ctx` sends `unsubscribe` and closes `C`. `Client.Close()` closes the connection, which ends every subscription on the server, and closes every `C`. Without one of these, the server keeps re-running the handler until the client closes.
- **Errors.** An error answering the subscribe (bad params, permission denied) closes `C`, and `Err()` returns it. An error from a later refresh does not close `C`, because the server keeps the subscription and the next refresh may succeed. Pass `client.OnError(fn)` to see those errors; otherwise the client logs them.
- **Patches.** `client.WithPatch(apply)` declares patch support, so `aprot.PatchSubscription` sends this subscriber a patch instead of a full refresh. The client applies the patch and sends the new full value on `C`.

### Streams and push events

```go
rows := api.StreamingHandlers.Numbers(ctx, 100, 0)
defer rows.Close()
for row := range rows.All() {
    // ...
}
if err := rows.Err(); err != nil { ... }

remove := api.OnUserCreatedEvent(func(e goclient.UserCreatedEvent) { ... })
defer remove()
```

Leaving a stream's loop early cancels the handler at the server. Each push handler gets its events in order on its own goroutine, so it may block or make calls.

### Connection options

`client.Options` covers the rest of the connection's behaviour:

- **Auth.** `AuthToken` is called on every connect. Without it, a server that requires auth closes the client with `CodeAuthFailed` instead of leaving calls to hang.
- **Rejections.** By default a server rejection on reconnect (a connect hook error or a refused token) closes the client for good, which is right for a real sign-out. For a long-running service where a rejection is usually temporary, set `ReconnectOnRejected: &client.RejectedRetry{Delay: 2 * time.Second, MaxAttempts: 10}`. While it retries, `Client.LastRejection()` returns the rejection.
- **Dead connections.** The client pings the server every `PingInterval` (default 30s) and reconnects when nothing arrives for twice that, which catches a connection that died without a close.
- **Backoff.** `ReconnectInterval`, `ReconnectMaxInterval` and `ReconnectMaxAttempts` win when set. Left at zero, they take the server's values from its config frame.
- **TLS and dialing.** `TLSConfig`, `NetDialContext` and `Header` configure the WebSocket dial. Proxy settings from the environment apply.
- **Message size.** The server announces its `MaxMessageSize`. A call or subscribe larger than that fails locally with `client.ErrMessageTooLarge`, and the connection stays up.

### Byte streams

`client.DialStream` connects over the `ServeStream` framing instead of a WebSocket: a TCP connection, a Unix socket, or the stdio pipes of a child process. Its `dial` function is called again for every reconnect; for a stream that cannot be reopened, set `Options.NoReconnect`.

## Project Structure

```
myapp/
├── api/                      # Shared Go types package
│   ├── types.go              # Request/response structs
│   ├── events.go             # Push event types
│   ├── handlers.go           # Handler implementations
│   ├── middleware.go          # Custom middleware (optional)
│   └── registry.go           # NewRegistry() function
├── server/
│   └── main.go               # Server entry point
├── client/                   # Frontend (separate npm project)
│   ├── package.json
│   ├── src/
│   │   └── api/              # Generated code destination
│   └── ...
└── tools/
    └── generate/
        ├── doc.go            # //go:generate directive
        └── main.go           # Generator script
```

## Examples

### Vanilla Example

```bash
cd example/vanilla
go mod tidy
cd tools/generate && go run main.go    # Generate TypeScript
cd ../../client && npm install && npm run build
cd ../server && go run .
```

### React Example

```bash
cd example/react
go mod tidy
cd tools/generate && go run main.go    # Generate React hooks
cd ../../client && npm install
npm run dev                             # Start Vite dev server
# In another terminal:
cd ../server && go run .
```

## Testing

### Go Unit Tests

```bash
go test ./...
```

### E2E Integration Tests

The `e2e/` directory contains end-to-end tests that run the generated TypeScript client against a live Go server over WebSocket and REST.

```bash
cd e2e/generate && go run main.go       # Generate client
cd .. && npm install && npm test
```

### Formatting

A pre-commit hook ensures Go files are formatted before each commit. Enable it once after cloning:

```bash
git config core.hooksPath .githooks
```

### Linting

```bash
# Go (requires golangci-lint v2)
golangci-lint run ./...

# TypeScript (oxlint)
cd e2e && npm run lint
cd example/vanilla/client && npm run lint
cd example/react/client && npm run lint
```

TypeScript linting uses [oxlint](https://oxc.rs/docs/guide/usage/linter.html), configured per package in
`.oxlintrc.json`. Generated client code (`api/`, `react-api/`, `src/api/`, `static/api/`) is excluded — regenerate it
instead of editing it. All TypeScript packages build against TypeScript 7.

### CI

GitHub Actions runs these jobs on every push/PR to `master`:

1. **go-fmt** — verifies all Go files are formatted with `gofmt`
2. **go-tests** — Go unit and integration tests with race detection
3. **go-lint** — runs golangci-lint across all Go modules
4. **govulncheck** / **gosec** — vulnerability and security scanning
5. **typescript-compile** — regenerates the example clients, fails if the result differs from what is committed, then verifies it compiles and lints for both vanilla and React modes
6. **e2e-tests** — runs the full E2E suite (with oxlint) against a live server

If job 5 fails on the up-to-date check, run the generators and commit the result:

```bash
cd example/vanilla/tools/generate && go run main.go
cd example/react/tools/generate && go run main.go
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to write issues, pull
requests, and commit messages, plus the checks to run before opening a PR.
[docs/scope.md](docs/scope.md) covers what belongs in aprot in the first
place.

## License

MIT
