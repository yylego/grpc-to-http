# grpc-to-http

Turn the gRPC clients that protobuf-ts generates into axios HTTP requests, so web pages invoke Kratos HTTP APIs as typed functions.

---

![grpc-to-http-overview](assets/grpc-to-http-overview.svg)

---

<!-- TEMPLATE (EN) BEGIN: LANGUAGE NAVIGATION -->

## CHINESE README

[中文说明](README.zh.md)

<!-- TEMPLATE (EN) CLOSE: LANGUAGE NAVIGATION -->

## Features

- Convert protobuf-ts generated gRPC client invocations to HTTP/REST requests
- Use Axios as the HTTP engine
- Automatic path param extraction and rewriting
- GET/POST/PUT/PATCH/DELETE methods via `google.api.http` annotations, with path params, `body: "*"` and `body: "<field>"`
- Snake_case to camelCase param name auto-conversion
- Server-streaming methods read the Server-Sent Events that Kratos v3 sends, one message at a time
- Client-streaming and duplex methods go through the WebSocket that Kratos v3 serves them on
- Lightweight with minimum dependencies

## Design

When using [protobuf-ts](https://github.com/timostamm/protobuf-ts) to generate TypeScript gRPC clients, the generated code uses `stackIntercept` and `UnaryCall` as gRPC mechanisms. This package provides `executeGrpcToHttp` and `GrpcToHttpPromise` as drop-in replacements that route requests through HTTP/REST endpoints using Axios instead.

The conversion reads `google.api.http` annotations from `.proto` files to decide:
- HTTP method (GET/POST/PUT/PATCH/DELETE)
- URL path (with param substitution)
- Request payload handling

This is most convenient when the backend (e.g., [Kratos](https://github.com/go-kratos/kratos)) exposes both gRPC and HTTP endpoints, and the frontend uses HTTP without configuring a gRPC bridge.

### Data Format

Messages go in the proto3 JSON form, the protojson form the Go backend reads and writes. The input goes out through `method.I.toJson` and each response comes back through `method.O.fromJson`, as the protobuf-ts twirp transport does, so the code on both ends works with plain protobuf-ts objects:

- `bytes` go as base64 and come back as `Uint8Array`
- enums go as names and come back as numbers, matching the TS enum
- `oneof` members go flat and come back as `{ oneofKind, ... }`
- `google.protobuf.Timestamp` and the rest of the well-known types go in the JSON form of each type and come back as protobuf-ts objects; `google.protobuf.Any` also needs `jsonOptions.typeRegistry` in the options

A Kratos v3 backend must use the protojson codec as its `json` codec. The default `json` codec of Kratos v3 uses `encoding/json`, and its field names (`article_id`) do not match the protojson ones (`articleId`):

```go
import _ "github.com/go-kratos/kratos/contrib/encoding/json/v3"
```

## Related Projects

- [kratos-ts-http](https://github.com/yylego/kratos-ts-http) — Go package that generates the TypeScript clients importing this package. Its protoc plugin emits HTTP-form clients in one step, with nothing staged in between
- [kratos-vue3](https://github.com/yylego/kratos-vue3) — the package that came first, which does the same rewrite as a separate second pass. It keeps working; new projects should take kratos-ts-http
- [kratos-vue3-demo](https://github.com/kratos-examples/vue3) — Complete demo project showing how to use grpc-to-http with Kratos and Vue3

## Setup

```bash
npm install @yylego/grpc-to-http @protobuf-ts/grpcweb-transport axios
```

The generated clients take the official `GrpcWebFetchTransport` from `@protobuf-ts/grpcweb-transport`, which holds the options that each request shares; this package does not ship a transport of its own. `axios` is a peer dependency, so the page and this package share one copy, and the interceptors and defaults that the page sets on `axios` apply to each unary request.

## Usage

Import from the package:

```typescript
import { executeGrpcToHttp, executeGrpcToHttpStream, executeGrpcToHttpWebSocket, GrpcToHttpException, grpcToHttpConfig } from '@yylego/grpc-to-http';
import type { GrpcToHttpPromise, GrpcToHttpStream, GrpcToHttpWebSocket, GrpcToHttpOptions } from '@yylego/grpc-to-http';
```

### API

**`executeGrpcToHttp<I, O>(callType, transport, method, options, input)`**

Execute a gRPC request via HTTP. Arguments:

| Argument | Type | Description |
|----------|------|-------------|
| `callType` | `string` | The gRPC request type (e.g., "unary") |
| `transport` | `RpcTransport` | The protobuf-ts transport mechanism |
| `method` | `MethodInfo<I, O>` | The method info from protobuf-ts |
| `options` | `RpcOptions` | Options including `baseUrl`, `meta` (headers), `abort` (an `AbortSignal` that stops the request), `timeout` (milliseconds, else a `Date` deadline; with none set, a request waits with no time limit), `jsonOptions` (protobuf-ts JSON options), `onUploadProgress` (the axios upload progress callback) and `keepalive` (lets the request complete when the page closes, such as a sign-out; browsers limit its content to 64 KiB) |
| `input` | `I` | The request input object |

Returns `GrpcToHttpPromise<I, O>` — a Promise that resolves to an Axios response.

**`executeGrpcToHttpStream<I, O>(method, options, input)`**

Execute a server-streaming request (`rpc X(Req) returns (stream Resp)`) via HTTP, reading the Server-Sent Events that Kratos v3 sends. LF, CRLF and CR line endings are accepted. The arguments match `executeGrpcToHttp` without `callType` and `transport`; `options.abort` (an `AbortSignal`) stops the reading, such as when the page closes, while `options.timeout` has no effect on a stream.

Returns `GrpcToHttpStream<I, O>` — an async iterable of `O`, to read with `for await`; it ends when Kratos closes the connection, and a `break` closes the connection at once. A Kratos fault throws an `AxiosError` whose `response.data` is the Kratos error object, the same shape as a unary method, so one catch block handles both. A response that is not an event stream, such as an HTML login page, throws a `GrpcToHttpException`, while a stream with no messages just ends. An abort, a network fault throws the `fetch` exception as-is (an `AbortError`, a `TypeError`):

```typescript
const stop = new AbortController(); // stop.abort() ends the reading, such as when the page closes
for await (const resp of executeGrpcToHttpStream(method, { ...options, abort: stop.signal }, input)) {
    text += resp.delta;
}
```

**`executeGrpcToHttpWebSocket<I, O>(method, options)`**

Execute client-streaming (`rpc X(stream Req) returns (Resp)`) and duplex (`rpc X(stream Req) returns (stream Resp)`) requests through the WebSocket exposed in Kratos v3. The URL is the `google.api.http` path joined onto `options.baseUrl`, with http turned into ws and https into wss. Kratos binds the path params of that URL into each message, but the generated method takes no input up front to provide those values, so use a route with no path params and put the values in the messages. Each message goes both ways as one proto3 JSON text frame; when `body: "<field>"` names one non-repeated message field, each sent frame contains that field, as Kratos reads it. The remaining body configurations (`*`, scalar, repeated and map fields) send the whole message. A body field of type `google.api.HttpBody` (raw bytes frames) is not handled.

Returns `GrpcToHttpWebSocket<I, O>`:

| API | Description |
|--------|-------------|
| `send(message)` | Sends one `I`; the ones sent before the connection opens go out once it opens |
| `closeSend()` | Tells Kratos that no more input comes, as a gRPC CloseSend does; reading goes on |
| `close()` | Closes the connection; the `for await` loop ends |
| `for await` | Reads each `O`; ends when Kratos ends the stream (close code 1000), and a `break` closes the connection at once |

Browsers cannot set headers on a WebSocket, so `options.meta` does not go out (with `grpcToHttpConfig.debug` on, the log line names the headers left out); cookies of the same site do. A token can instead go in the first message. `options.abort` closes the connection; `options.timeout` has no effect. A Kratos fault throws an `AxiosError` whose `response.data` holds the `code`, `reason` and `message` in its error frame (the frame is text, so `metadata` does not come along). Close codes besides 1000, such as 1001 on service shutdown and 1006 on connection loss, throw an `Error` with the close code so the invoking code can reconnect:

```typescript
const call = executeGrpcToHttpWebSocket(method, options);
call.send({ roomCode: '1234' });
for await (const state of call) {
    render(state);
}
```

Kratos takes the WebSocket handshake when the page Origin matches the Host of the request, and refuses it otherwise. So a forwarding hop must keep the Host of the page: on a Vite route set `changeOrigin: false` and `ws: true`; on nginx pass `proxy_set_header Host $host` with the `Upgrade` and `Connection` headers.

**`grpcToHttpConfig`**

Configuration object. Supported options:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `debug` | `boolean` | `false` | When `true`, prints request details to console |

**`GrpcToHttpException`**

Custom exception class thrown when conversion encounters issues (e.g., missing HTTP method annotation, missing path parameters, a response that is not the agreed JSON). A failed request throws an `AxiosError`; with a `response` on it, the backend did respond:

```typescript
import { isAxiosError } from 'axios';
import { GrpcToHttpException } from '@yylego/grpc-to-http';

try {
    const response = await client.sayHello({ name: 'World' }, options);
} catch (e) {
    if (e instanceof GrpcToHttpException) {
        console.log('Conversion exception:', e.message);
    } else if (isAxiosError(e) && e.response) {
        const { code, reason, message } = e.response.data; // the Kratos error object, e.g. 401, 'UNAUTHORIZED', 'please sign in'
        console.log('Backend error:', code, reason, message);
    } else if (isAxiosError(e) && e.code === 'ETIMEDOUT') {
        console.log('No response within options.timeout');
    } else {
        console.log('No response (connection, abort):', e);
    }
}
```

Read the backend error from `e.response.data`. `e.code` and `e.message` have the same names yet belong to axios: a 401 sets them to `'ERR_BAD_REQUEST'` and `'Request failed with status code 401'`. When something between the page and Kratos responds, such as nginx with a 502 page, `e.response.data` is not a Kratos error object, and `e.response.status` gives the HTTP status.

**Debug Output**

When `grpcToHttpConfig.debug = true`, one line is printed with each request, once the HTTP request is built:

```
[grpc-to-http] method=SayHello params={"name":"World"} POST http://localhost:8000/api/hello
```

The params are printed as-is, passwords included, so keep the switch off outside development. When the URL cannot be built, the thrown `GrpcToHttpException` names the method, such as `GetArticle: path param id is missing`.

### Code Sample

```typescript
// In a Vue component
import { GrpcWebFetchTransport } from '@protobuf-ts/grpcweb-transport';
import { grpcToHttpConfig } from '@yylego/grpc-to-http';
import { GreeterClient } from './rpc/greeter.client';

// Enable debug mode (optional)
grpcToHttpConfig.debug = true;

// The options that each request shares: the base URL, the headers in meta and the time limit
const transport = new GrpcWebFetchTransport({
    baseUrl: 'http://localhost:8000',
    meta: { Authorization: 'token-value-here' },
    timeout: 10_000, // milliseconds; with none set, a stuck backend leaves the page waiting with no error
});
const client = new GreeterClient(transport);

// The generated client sends HTTP requests instead of gRPC
const response = await client.sayHello({ name: 'World' });

// A slow request, such as a big upload, sets a more generous limit of its own
const slowResponse = await client.sayHello({ name: 'World' }, { timeout: 120_000 });
```

**Headers that change, such as the token of a sign-in**

Write `meta` as a `get` accessor. The transport reads it on each request, so one transport keeps sending the token of that moment, with no need to pass `meta` on each request:

```typescript
const transport = new GrpcWebFetchTransport({
    baseUrl: 'http://localhost:8000',
    get meta() {
        return { Authorization: token.value };
    },
});
```

The protobuf-ts `interceptors` option is not supported, since an interceptor works on a gRPC `UnaryCall` and the requests here give an axios response. Setting it throws a `GrpcToHttpException`.

## Lint

```bash
npx tsc --noEmit
```

## Test

```bash
npm test
```

## Publish

```bash
npm publish --access=public
```

---

## Previous Version

This package was once published as [@yyle88/grpt](https://www.npmjs.com/package/@yyle88/grpt) on the [yyle88](https://github.com/yyle88) account.

The `yyle88` account has been suspended, so `@yyle88/grpt` is discontinued. Please use `@yylego/grpc-to-http` instead.

---

<!-- TEMPLATE (EN) BEGIN: STANDARD PROJECT FOOTER -->
<!-- VERSION 2025-11-25 03:52:28.131064 +0000 UTC -->

## 📄 License

MIT License - see [LICENSE](LICENSE).

---

## 💬 Contact & Feedback

Contributions are welcome! Report bugs, suggest features, and contribute code:

- 🐛 **Mistake reports?** Open an issue on GitHub with reproduction steps
- 💡 **Fresh ideas?** Create an issue to discuss
- 📖 **Documentation confusing?** Report it so we can improve
- 🚀 **Need new features?** Share the use cases to help us understand requirements
- ⚡ **Performance issue?** Help us optimize through reporting slow operations
- 🔧 **Configuration problem?** Ask questions about complex setups
- 📢 **Follow project progress?** Watch the repo to get new releases and features
- 🌟 **Success stories?** Share how this package improved the workflow
- 💬 **Feedback?** We welcome suggestions and comments

---

## 🔧 Development

New code contributions, follow this process:

1. **Fork**: Fork the repo on GitHub (using the webpage UI).
2. **Clone**: Clone the forked project (`git clone https://github.com/yourname/repo-name.git`).
3. **Navigate**: Navigate to the cloned project (`cd repo-name`)
4. **Branch**: Create a feature branch (`git checkout -b feature/xxx`).
5. **Code**: Implement the changes, with tests on the main use cases
6. **Testing**: (npm package) Ensure `npm test` passes, plus `npm run typecheck` and `npm run lint` when `package.json` defines them
7. **Documentation**: Update documentation to support client-facing changes
8. **Stage**: Stage changes (`git add .`)
9. **Commit**: Commit changes (`git commit -m "Add feature xxx"`)
10. **Push**: Push to the branch (`git push origin feature/xxx`).
11. **PR**: Open a merge request on GitHub (on the GitHub webpage) with detailed description.

Please ensure tests pass and include relevant documentation updates.

---

## 🌟 Support

Welcome to contribute to this project via submitting merge requests and reporting issues.

**Project Support:**

- ⭐ **Give GitHub stars** if this project helps you
- 🤝 **Share with teammates** and (golang) programming friends
- 📝 **Write tech blogs** about development tools and workflows - we provide content writing support
- 🌟 **Join the ecosystem** - committed to supporting open source and the (golang) development scene

**Have Fun Coding with this package!** 🎉🎉🎉

<!-- TEMPLATE (EN) CLOSE: STANDARD PROJECT FOOTER -->
