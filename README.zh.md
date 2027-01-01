# grpc-to-http

把 protobuf-ts 生成的 gRPC 客户端转成 axios 的 HTTP 请求，网页像调用普通函数一样调用 Kratos 的 HTTP 接口，参数和返回值都有类型。

---

![grpc-to-http-overview](assets/grpc-to-http-overview.svg)

---

<!-- TEMPLATE (ZH) BEGIN: LANGUAGE NAVIGATION -->

## 英文文档

[ENGLISH README](README.md)

<!-- TEMPLATE (ZH) CLOSE: LANGUAGE NAVIGATION -->

## 功能特性

- 将 protobuf-ts 生成的 gRPC 客户端调用转换为 HTTP/REST 请求
- 使用 Axios 作为 HTTP 传输层
- 自动提取和重写路径参数
- 通过 `google.api.http` 注解支持 GET/POST/PUT/PATCH/DELETE 方法，支持路径参数、`body: "*"` 和 `body: "<字段>"`
- 自动将 snake_case 参数名转换为 camelCase
- 服务端流式调用读取 Kratos v3 推送的 SSE，来一条交出一条
- 客户端流式、双向流式调用走 Kratos v3 提供的 WebSocket
- 轻量级，依赖极少

## 设计思路

使用 [protobuf-ts](https://github.com/timostamm/protobuf-ts) 生成 TypeScript gRPC 客户端时，生成的代码使用 `stackIntercept` 和 `UnaryCall` 进行 gRPC 传输。grpc-to-http 提供 `executeGrpcToHttp` 和 `GrpcToHttpPromise` 作为替代，通过 Axios 将请求转发到 HTTP/REST 端点。

转换过程读取 `.proto` 文件中的 `google.api.http` 注解来确定：
- HTTP 方法（GET/POST/PUT/PATCH/DELETE）
- URL 路径（含参数替换）
- 请求体处理方式

当后端（如 [Kratos](https://github.com/go-kratos/kratos)）同时暴露 gRPC 和 HTTP 端点时，前端可以直接使用 HTTP 调用，无需配置 gRPC 代理。

### 数据格式

消息按 proto3 的 JSON 格式收发，也就是 Go 后端读写的 protojson 格式。请求先经 `method.I.toJson` 转换再发出，响应收到后经 `method.O.fromJson` 转回，跟 protobuf-ts 官方 twirp 传输的做法一样，所以前后端的代码拿到的都是普通的 protobuf-ts 对象：

- `bytes` 按 base64 传输，收回来是 `Uint8Array`
- 枚举按名字传输，收回来是数字，跟 TS 枚举一致
- `oneof` 的成员平铺传输，收回来是 `{ oneofKind, ... }`
- `google.protobuf.Timestamp` 等知名类型按各自的 JSON 写法传输，收回来是 protobuf-ts 对象；`google.protobuf.Any` 还要在选项里传 `jsonOptions.typeRegistry`

Kratos v3 后端必须把 protojson 编解码器注册成 `json`。Kratos v3 默认的 `json` 编解码器用的是 `encoding/json`，字段名（`article_id`）跟 protojson 的（`articleId`）对不上：

```go
import _ "github.com/go-kratos/kratos/contrib/encoding/json/v3"
```

## 关联项目

- [kratos-ts-http](https://github.com/yylego/kratos-ts-http) — Go 包，生成 import grpc-to-http 的 TypeScript 客户端。它的 protoc 插件一步产出 HTTP 形态客户端，中间不留产物
- [kratos-vue3](https://github.com/yylego/kratos-vue3) — 早先的包，同样的改写要分两步做。它继续可用，新项目建议用 kratos-ts-http
- [kratos-vue3-demo](https://github.com/kratos-examples/vue3) — 完整的演示项目，展示如何配合 Kratos 和 Vue3 使用 grpc-to-http

## 安装

```bash
npm install @yylego/grpc-to-http @protobuf-ts/grpcweb-transport axios
```

生成的客户端用官方 `@protobuf-ts/grpcweb-transport` 里的 `GrpcWebFetchTransport` 保存每个请求共用的选项，grpc-to-http 不另带 transport。`axios` 是同级依赖（peer dependency），网页和 grpc-to-http 共用同一份，所以网页在 `axios` 上设置的拦截器和默认值，对每个一元调用都生效。

## 使用

从包中导入以下函数和类型：

```typescript
import { executeGrpcToHttp, executeGrpcToHttpStream, executeGrpcToHttpWebSocket, GrpcToHttpException, grpcToHttpConfig } from '@yylego/grpc-to-http';
import type { GrpcToHttpPromise, GrpcToHttpStream, GrpcToHttpWebSocket, GrpcToHttpOptions } from '@yylego/grpc-to-http';
```

### API

**`executeGrpcToHttp<I, O>(callType, transport, method, options, input)`**

通过 HTTP 执行 gRPC 调用。参数：

| 参数 | 类型 | 说明 |
|------|------|------|
| `callType` | `string` | gRPC 调用类型（如 "unary"） |
| `transport` | `RpcTransport` | protobuf-ts 传输机制 |
| `method` | `MethodInfo<I, O>` | protobuf-ts 方法信息 |
| `options` | `RpcOptions` | 选项，包含 `baseUrl`、`meta`（请求头）、`abort`（用来取消的 `AbortSignal`）、`timeout`（超时毫秒数，或一个 `Date` 截止时间；不设置就一直等，没有时限）、`jsonOptions`（protobuf-ts 的 JSON 选项）、`onUploadProgress`（axios 的上传进度回调）和 `keepalive`（页面关闭时请求照样发完，例如退出登录；浏览器限制这类请求的内容不超过 64 KiB） |
| `input` | `I` | 请求输入对象 |

返回 `GrpcToHttpPromise<I, O>` — 解析为 Axios 响应的 Promise。

**`executeGrpcToHttpStream<I, O>(method, options, input)`**

通过 HTTP 执行服务端流式调用（`rpc X(Req) returns (stream Resp)`），读取 Kratos v3 推送的 SSE，支持 LF、CRLF 和 CR 换行。参数跟 `executeGrpcToHttp` 一样，只是没有 `callType` 和 `transport`；传 `options.abort`（一个 `AbortSignal`）可以中途停止读取，比如页面关闭时；`options.timeout` 对流式调用不起作用。

返回 `GrpcToHttpStream<I, O>` — 一个能用 `for await` 读的异步迭代，每次交出一个 `O`，服务端关闭连接时结束，中途 `break` 会马上断开连接。服务端返回的错误抛出 `AxiosError`，`response.data` 是 Kratos 的错误对象，跟一元调用出错的形状一样，一套错误处理两种调用都能用。收到的不是事件流，例如一张登录网页，抛出 `GrpcToHttpException`；服务端一条消息都没推就结束的，循环正常结束。取消和网络故障抛出 `fetch` 原生的异常（`AbortError` 或 `TypeError`）：

```typescript
const stop = new AbortController(); // 调 stop.abort() 停止读取，比如页面关闭时
for await (const resp of executeGrpcToHttpStream(method, { ...options, abort: stop.signal }, input)) {
    text += resp.delta;
}
```

**`executeGrpcToHttpWebSocket<I, O>(method, options)`**

通过 Kratos v3 提供的 WebSocket 执行客户端流式（`rpc X(stream Req) returns (Resp)`）或双向流式（`rpc X(stream Req) returns (stream Resp)`）调用。地址是 `google.api.http` 里的路径接在 `options.baseUrl` 后面，http 换成 ws、https 换成 wss。Kratos 会把这个地址里的路径参数绑进每一条消息，但生成的方法在调用开始时尚未接收消息，无法填充这些值，所以 WebSocket 方法的路由不要带路径参数，值放进消息里。每条消息来回都是一帧 proto3 JSON 文字，跟 Kratos 读写的一样；`body: "<字段>"` 指向单个 message 类型的字段时，每一帧只发那个字段，跟 Kratos 的读法一致；别的 body（`*`、标量、repeated、map 字段）每一帧都是整条消息。类型是 `google.api.HttpBody` 的 body 字段（原始字节帧）不支持。

返回 `GrpcToHttpWebSocket<I, O>`：

| 成员 | 说明 |
|------|------|
| `send(message)` | 发一个 `I`；连接打开之前发的，打开后依次发出 |
| `closeSend()` | 告诉 Kratos 这边不再发送，跟 gRPC 的 CloseSend 一样；这一端照样能接着读 |
| `close()` | 关掉连接，`for await` 循环结束 |
| `for await` | 逐个读 `O`；Kratos 结束这条流（关闭码 1000）时结束，中途 `break` 会马上断开连接 |

浏览器建 WebSocket 时不能带自定义请求头，所以 `options.meta` 发不出去（打开 `grpcToHttpConfig.debug` 时，日志里会写出没带上的请求头）；同一个站点的 Cookie 会带上，不然就把令牌放在第一条消息里。`options.abort` 会关掉连接；`options.timeout` 不起作用。服务端报错时抛出 `AxiosError`，`response.data` 里是 Kratos 在报错帧里写的 `code`、`reason` 和 `message`（报错帧是一段文字，`metadata` 带不过来）。其它关闭，比如服务器关机时的 1001、网络断开时的 1006，抛出一个写明关闭码的 `Error`，调用方可以据此重连：

```typescript
const call = executeGrpcToHttpWebSocket(method, options);
call.send({ roomCode: '1234' });
for await (const state of call) {
    render(state);
}
```

Kratos 只在页面的 Origin 跟请求的 Host 对得上时才接受 WebSocket 握手，对不上就拒绝。所以中间转发的那一层要保留页面原来的 Host：Vite 的代理路由设 `changeOrigin: false` 和 `ws: true`；nginx 写 `proxy_set_header Host $host`，同时转发 `Upgrade` 和 `Connection` 两个请求头。

**`grpcToHttpConfig`**

配置对象。支持的选项：

| 选项 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `debug` | `boolean` | `false` | 设为 `true` 时，在控制台打印请求详情 |

**`GrpcToHttpException`**

自定义异常类，在转换遇到问题时抛出（如缺少 HTTP 方法注解、缺少路径参数、响应不是约定的 JSON）。请求失败时抛出的是 `AxiosError`，上面带着 `response` 就说明服务端回了错误：

```typescript
import { isAxiosError } from 'axios';
import { GrpcToHttpException } from '@yylego/grpc-to-http';

try {
    const response = await client.sayHello({ name: 'World' }, options);
} catch (e) {
    if (e instanceof GrpcToHttpException) {
        console.log('转换异常:', e.message);
    } else if (isAxiosError(e) && e.response) {
        const { code, reason, message } = e.response.data; // Kratos 的错误对象，如 401、'UNAUTHORIZED'、'请先登录'
        console.log('服务端错误:', code, reason, message);
    } else if (isAxiosError(e) && e.code === 'ETIMEDOUT') {
        console.log('超过 options.timeout 仍没有响应');
    } else {
        console.log('没有收到响应（没连上、取消）:', e);
    }
}
```

服务端的错误要从 `e.response.data` 里读。`e.code`、`e.message` 名字相同，却是 axios 自己的：遇到 401 时，它们是 `'ERR_BAD_REQUEST'` 和 `'Request failed with status code 401'`。如果是网页和 Kratos 中间的一层回的错误，例如 nginx 的 502 页面，`e.response.data` 就不是 Kratos 的错误对象，HTTP 状态码看 `e.response.status`。

**调试输出**

当 `grpcToHttpConfig.debug = true` 时，每次请求在构造完 HTTP 请求后打印一行日志：

```
[grpc-to-http] method=SayHello params={"name":"World"} POST http://localhost:8000/api/hello
```

参数原样打印，密码也会出现在控制台里，所以只在开发时打开。地址拼不出来时，抛出的 `GrpcToHttpException` 会带上接口名，比如 `GetArticle: path param id is missing`。

### 示例

```typescript
// 在 Vue 组件中
import { GrpcWebFetchTransport } from '@protobuf-ts/grpcweb-transport';
import { grpcToHttpConfig } from '@yylego/grpc-to-http';
import { GreeterClient } from './rpc/greeter.client';

// 开启调试模式（可选）
grpcToHttpConfig.debug = true;

// 每个请求共用的选项：服务地址、meta 里的请求头和时限
const transport = new GrpcWebFetchTransport({
    baseUrl: 'http://localhost:8000',
    meta: { Authorization: 'token-value-here' },
    timeout: 10_000, // 毫秒；不设置的话，后端卡住时页面会一直等，也不报错
});
const client = new GreeterClient(transport);

// 生成的客户端发的是 HTTP 请求，不是 gRPC
const response = await client.sayHello({ name: 'World' });

// 上传大文件这类慢请求，单独给更长的时限
const slowResponse = await client.sayHello({ name: 'World' }, { timeout: 120_000 });
```

**会变的请求头，例如登录后的令牌**

把 `meta` 写成 `get` 访问器。transport 每次发请求都会读它，所以同一个 transport 一直带着当时的令牌，每次调用不用再另传 `meta`：

```typescript
const transport = new GrpcWebFetchTransport({
    baseUrl: 'http://localhost:8000',
    get meta() {
        return { Authorization: token.value };
    },
});
```

不支持 protobuf-ts 的 `interceptors` 选项，因为拦截器处理的是 gRPC 的 `UnaryCall`，而这里的调用返回 axios 响应。传了会抛出 `GrpcToHttpException`。

## 代码检查

```bash
npx tsc --noEmit
```

## 测试

```bash
npm test
```

## 发布

```bash
npm publish --access=public
```

---

## 旧版本说明

grpc-to-http 的前身是 [@yyle88/grpt](https://www.npmjs.com/package/@yyle88/grpt)，由 [yyle88](https://github.com/yyle88) 发布。

由于 `yyle88` 账号已被封禁，`@yyle88/grpt` 已停止更新。请使用 `@yylego/grpc-to-http` 替代。

---

<!-- TEMPLATE (ZH) BEGIN: STANDARD PROJECT FOOTER -->
<!-- VERSION 2025-11-25 03:52:28.131064 +0000 UTC -->

## 📄 许可证类型

MIT 许可证 - 详见 [LICENSE](LICENSE)。

---

## 💬 联系与反馈

非常欢迎贡献代码！报告 BUG、建议功能、贡献代码：

- 🐛 **问题报告？** 在 GitHub 上提交问题并附上重现步骤
- 💡 **新颖思路？** 创建 issue 讨论
- 📖 **文档疑惑？** 报告问题，帮助我们完善文档
- 🚀 **需要功能？** 分享使用场景，帮助理解需求
- ⚡ **性能瓶颈？** 报告慢操作，协助解决性能问题
- 🔧 **配置困扰？** 询问复杂设置的相关问题
- 📢 **关注进展？** 关注仓库以获取新版本和功能
- 🌟 **成功案例？** 分享这个包如何改善工作流程
- 💬 **反馈意见？** 欢迎提出建议和意见

---

## 🔧 代码贡献

新代码贡献，请遵循此流程：

1. **Fork**：在 GitHub 上 Fork 仓库（使用网页界面）
2. **克隆**：克隆 Fork 的项目（`git clone https://github.com/yourname/repo-name.git`）
3. **导航**：进入克隆的项目（`cd repo-name`）
4. **分支**：创建功能分支（`git checkout -b feature/xxx`）
5. **编码**：实现您的更改，并给主要用法写测试
6. **测试**：（npm 包）确保 `npm test` 通过；`package.json` 里有 `typecheck`、`lint` 的，也用 `npm run` 跑通
7. **文档**：面向用户的更改需要更新文档
8. **暂存**：暂存更改（`git add .`）
9. **提交**：提交更改（`git commit -m "Add feature xxx"`）
10. **推送**：推送到分支（`git push origin feature/xxx`）
11. **PR**：在 GitHub 上打开 Merge Request（在 GitHub 网页上）并提供详细描述

请确保测试通过并包含相关的文档更新。

---

## 🌟 项目支持

非常欢迎通过提交 Merge Request 和报告问题来贡献此项目。

**项目支持：**

- ⭐ **给予星标**如果项目对您有帮助
- 🤝 **分享项目**给团队成员和（golang）编程朋友
- 📝 **撰写博客**关于开发工具和工作流程 - 我们提供写作支持
- 🌟 **加入生态** - 致力于支持开源和（golang）开发场景

**祝你用这个包编程愉快！** 🎉🎉🎉

<!-- TEMPLATE (ZH) CLOSE: STANDARD PROJECT FOOTER -->
