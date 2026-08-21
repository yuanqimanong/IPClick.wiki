## 1 [HIGH/wrong] 第 84-88 行 `### ValidationError: 不允许的协议`，以及第 18-26 行的分类表与「只有瞬时传输故障返回 -1」
CLAIM: ### `ValidationError: 不允许的协议`
`[SECURITY].allowed_schemes` 只放行 `http` / `https`。……
**只有瞬时传输故障返回 `-1`。** 把用法错误伪装成网络故障会让人查错方向——这是刻意的设计。
REALITY: 协议/SSRF 拦截根本不是 ValidationError，也确实返回 -1。链路是：服务端抛 `URLNotAllowedError`（src/ipclick/utils/url_util.py:107，在 services/task_service.py:194 触发）→ 映射成 gRPC `PERMISSION_DENIED`（src/ipclick/services/errors.py:53）→ 客户端 `_rpc_error` 没有 PERMISSION_DENIED 分支，落到兜底 `TransportError`（src/ipclick/sdk.py:239-241）→ `request()` 又把 TransportError 吞掉转成错误响应（src/ipclick/sdk.py:399-403 `except TransportError: return DownloadResponse.from_error(str(e), url=url)`）。调用方最终看到的是 `resp.status_code == -1`、`resp.error` 里一句 `gRPC 调用失败 [StatusCode.PERMISSION_DENIED]: 不允许的协议 …`。照文档写 `except ValidationError` 永远抓不到；照分类表把 -1 当成「网络/目标站点问题」正好查错方向。
FIX: 两处一起改：(1) 这一节改成「表现为 `status_code == -1`，`resp.error` 里带 `PERMISSION_DENIED: 不允许的协议`」，或在 sdk 里补 PERMISSION_DENIED → URLNotAllowedError 的映射再让文档成立；(2) 分类表里给 -1 补一句「URL 策略拒绝也走这条，先看 `resp.error` 里有没有 PERMISSION_DENIED 再判断是不是网络问题」。

## 2 [MEDIUM/wrong] 第 31-35 行「端口被占用」
CLAIM: ```
Failed to bind to port 9528
```
REALITY: 实际文案是 address 不是 port：`raise RuntimeError(f"Failed to bind to address {listen_addr}")`（src/ipclick/server.py:343，异步版 src/ipclick/async_server.py:127）。`listen_addr` 是 `host:port` 形式，所以真实输出形如 `Failed to bind to address [::]:9528`。拿文档里那句去 grep 日志会一无所获。
FIX: 改成 `Failed to bind to address [::]:9528`（并说明前半段取决于 `[SERVER].host`，默认 `[::]`）。

## 3 [MEDIUM/wrong] 第 35-40 行
CLAIM: IPClick 显式关掉了 `SO_REUSEPORT`，所以端口撞了会**直接起不来**。gRPC 默认是开着它的……宁可起不来。
REALITY: 只在单进程默认路径成立。`server_options(..., reuseport=False)` 时才写 `("grpc.so_reuseport", 0)`（src/ipclick/rpc/options.py:59），而多进程模式刻意传 `reuseport=True`（src/ipclick/server.py:492 `build(enable_web=..., reuseport=True).start()`，对照单进程 server.py:495 的 `reuseport=False`）。multiprocess.py 的模块 docstring 和日志都写明「多进程模式会打开 SO_REUSEPORT」（src/ipclick/multiprocess.py:1、45、57）。也就是说 `[SERVER].processes > 1` 时，这条「宁可起不来」的保证不成立。
FIX: 补上限定：「单进程模式（默认）下显式关掉 SO_REUSEPORT……；`[SERVER].processes > 1` 时反过来必须打开它——多个 worker 就是靠它共享同一个端口，此时端口冲突不会再以起不来的形式暴露。」

## 4 [MEDIUM/wrong] 第 184 行小节标题
CLAIM: ### 日志说"无法识别本节点身份"
REALITY: 日志里没有这句话。实际文案是 `未能在 nodes 里识别出本节点（监听 {server_host}:{server_port}）。本节点将只转发、不执行任务；如需参与轮询请设置 [CLUSTER].self_id`（src/ipclick/cluster/forwarder.py:377-380）；未开转发时降级为 debug 且文案不同（forwarder.py:382）。相邻的两个告警是 `[CLUSTER].self_id = ... 不在 nodes 列表里`（forwarder.py:359-362）和 `有多个节点匹配本机监听地址（...），请显式设置 [CLUSTER].self_id`（forwarder.py:373）。
FIX: 标题改成日志里真有的串，比如 `### 日志说"未能在 nodes 里识别出本节点"`；正文顺带列出另外两种（self_id 不在列表里 / 多个节点都匹配本机）——它们的处理动作各不相同。

## 5 [MEDIUM/wrong] 第 120 行小节标题
CLAIM: ### `FAILED_PRECONDITION: 引擎 X 的浏览器本体未就绪`
REALITY: gRPC 码对（AdapterError → FAILED_PRECONDITION，src/ipclick/services/errors.py:55），但没有以「引擎 X」开头的文案。实际会看到的是 `浏览器引擎 'camoufox' 不可用（包已装，浏览器本体未就绪）：…`（src/ipclick/adapters/browser_engines.py:333 拼 EngineStatus.label，label 见 browser_engines.py:281），或 `Camoufox 浏览器本体未就绪：… 请先执行 python -m camoufox fetch`（browser_engines.py:402）/ `Camoufox 浏览器本体不存在：{path}`（browser_engines.py:372）。
FIX: 标题换成 `FAILED_PRECONDITION: 浏览器引擎 'X' 不可用（包已装，浏览器本体未就绪）`，正文可以提一句 camoufox 另有一条自己的文案。

## 6 [LOW/unclear] 第 12-23 行
CLAIM: IPClick 刻意把**四类**问题分开报，因为处理动作完全不同：（随后表格有五行：status_code == -1 / ValidationError / AdapterError / AuthenticationError / ConfigError）
REALITY: 表格是五行。src/ipclick/exceptions.py 实际导出的公共异常有 8 个：IPClickError、ConfigError、AdapterError、TransportError、ClientClosedError、AuthenticationError、RequestError、ValidationError（URLNotAllowedError 是 ValidationError 的子类）。
FIX: 「四类」改「五类」；顺带值得提一句 `TransportError`（`d.get()` 会把它吞成 status -1，但 `d.download()`/`d.stream()`/`d.batch()` 会原样抛出，见 src/ipclick/sdk.py:399-403 与 428-443）——这正是排查时最容易踩的不对称。
