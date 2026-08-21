## 1 [HIGH/stale] ## `[SERVER]` — max_workers 三重含义第 3 条
CLAIM: gRPC 的 `maximum_concurrent_rpcs` 设为它的两倍，超出的请求排队而不是无限堆积
REALITY: 是 8 倍不是 2 倍。src/ipclick/server_settings.py:22 `RPCS_PER_WORKER = 8`，:70-72 `concurrent_rpcs` 返回 `self.max_concurrent_rpcs or self.max_workers * RPCS_PER_WORKER`；src/ipclick/server.py:299 `maximum_concurrent_rpcs=self.settings.concurrent_rpcs`。更糟的是 ×2 恰好是 0.5.0 之前的旧行为，src/ipclick/configs/default_config.toml:175-182 专门写了它导致 500 并发成功率掉到 68.7% 才被改掉——文档留在了被修掉的那一版上。
FIX: 改成「gRPC 的 `maximum_concurrent_rpcs` 默认取它的 8 倍（`[SERVER].max_concurrent_rpcs = 0` 时），也可以显式写一个值」，并顺手提一句 0.5.0 之前是 ×2、症状是 RST_STREAM(REFUSED_STREAM)。Performance.md:11 有同一句错话，一起改。

## 2 [HIGH/missing] ## `[SERVER]` 的 toml 示例块
CLAIM: [SERVER]\nhost = "[::]"\nport = 9528\nmax_workers = 100    # gRPC 线程池大小
REALITY: `[SERVER]` 实际有 8 个键，示例块漏了 5 个，且全 wiki 都没有别处写：`processes`（多进程，default_config.toml:155-173，实测 4 进程 313→663 QPS，仅 Unix 可用，Windows 降级见 src/ipclick/server_settings.py:127-136）、`max_concurrent_rpcs`（:114）、`max_concurrent_streams`（:115）、`async_mode`（:118）、`compression`（:117）。其中 `max_concurrent_rpcs` 是 src/ipclick/sdk.py:52-57 在 UNAVAILABLE 报错里点名让用户去调的那一项——报错指向一个文档里根本不存在的配置键。
FIX: 把这 5 项补进示例块，`processes` 单独一小节（GIL 才是吞吐天花板、仅 Unix、Web 端只在 0 号进程起、内存按进程线性增长）。至少要让 `max_concurrent_rpcs` 在文档里可搜到。

## 3 [MEDIUM/wrong] ## `[SERVER]` — max_workers 三重含义第 2 条
CLAIM: `SendBatch` 的并发度上限（批量不会再开一个自己的池，否则总并发变成 `max_workers × 批量数`，把下游打爆）
REALITY: 批量确实开了自己的池。src/ipclick/services/task_service.py:489-499 `_batch_pool()` 惰性创建 `ThreadPoolExecutor(max_workers=self._batch_concurrency, thread_name_prefix="ipclick-batch")`，:110 `_batch_concurrency = ServerSettings.from_config(...).max_workers`。真正的机制是「批量池按 max_workers 封顶」而不是「不开池」。
FIX: 改成「`SendBatch` 有自己的线程池，但容量同样取 `max_workers`（`ipclick-batch` 线程），所以总并发不会变成 max_workers × 批量数」。Performance.md:8-9 同一句，一起改。

## 4 [MEDIUM/missing] ## 优先级（高 → 低）第 4 条
CLAIM: **配置文件** —— `-c` 指定的，或当前目录的 `ipclick.toml` / `.ipclick.toml`
REALITY: 漏了按端口命名的两个候选，而它们正是本页「同一目录起多个实例」那一节要用的东西。src/ipclick/config_loader/loader.py:42-47 `candidate_names(port)` 先找 `ipclick-<port>.toml`、`.ipclick-<port>.toml`，再退回 `ipclick.toml` / `.ipclick.toml`；src/ipclick/server.py:64 `load_config(config_path, port)` 就是带端口调的；src/ipclick/cli/main.py:70-80 `ipclick init --port 9530` 生成的文件名正是 `ipclick-9530.toml`。
FIX: 第 4 条补成「`-c` 指定的，或当前目录的 `ipclick-<端口>.toml` / `.ipclick-<端口>.toml` / `ipclick.toml` / `.ipclick.toml`（前两个只在 `--port` 给了值时参与）」，并在「同一目录起多个实例」一节里指出：除了 `{port}` 占位符，还可以直接用 `ipclick init --port` 各起一份配置文件。

## 5 [MEDIUM/wrong] ## `[SERVER]` 末尾的引用块
CLAIM: 端口撞了会**直接起不来**（IPClick 显式关掉了 `SO_REUSEPORT`）
REALITY: 只有单进程模式关掉了它。src/ipclick/server.py:495 单进程 `build(enable_web=web, reuseport=False)`，但 :492 多进程 `build(..., reuseport=True)`；src/ipclick/rpc/options.py:60 `("grpc.so_reuseport", 1 if reuseport else 0)`。`processes > 1` 时 SO_REUSEPORT 是开着的，端口冲突改由 src/ipclick/multiprocess.py:32-49 `probe_port()` 在 fork 前用一个不带 SO_REUSEPORT 的普通 socket 独占试绑来兜住。
FIX: 改成「单进程下 IPClick 显式关掉 `SO_REUSEPORT`；多进程（`processes > 1`）必须开它来共享端口，此时改由 fork 前的一次独占试绑保证端口冲突照样起不来」。结论（撞了就起不来）不变，机制要分开写。

## 6 [LOW/unclear] ## `[MONITOR]` 与 `[LOG]` 的 toml 块
CLAIM: level = "info"        # debug / info / warning / error
REALITY: 实际收 7 个级别加 3 个别名：src/ipclick/utils/log_util.py:140 `_LEVEL_ALIASES = {"WARN": "WARNING", "FATAL": "CRITICAL", "ERR": "ERROR", "TRACE": "TRACE"}`，default_config.toml:498-499 写的是 trace/debug/info/success/warning/error/critical。文档这 4 个和 Web 配置页的下拉框（src/ipclick/web/editable.py:179 choices）一致，但配置文件里能填的更多。
FIX: 注释改成 `trace / debug / info / success / warning / error / critical`，加一句「warn / fatal / err 也收，会自动换成 loguru 认的那个；Web 配置页的下拉框只给常用四档」。

## 7 [LOW/missing] ## `[MONITOR]` 与 `[LOG]` — 「`[LOG].format` 的坑」
CLAIM: 所以 IPClick 会识别出这种写法、告警并忽略，而不是照用
REALITY: 这条对，但还有第二条同样会被静默降级的规则没写：src/ipclick/utils/log_util.py:134-136，format 里没有 `{message}` 时也告警并回退内置格式（`"[LOG].format 里没有 {message}，日志正文会丢失。已忽略该配置"`）。
FIX: 补一句「另外，format 里必须含 `{message}`，否则同样告警并回退内置格式——少了它日志正文会整条丢掉」。

## 8 [LOW/unclear] ### `[LOG].output` 的三种写法
CLAIM: output = "stdout"           # 只打控制台（默认）；"stderr" 同理
REALITY: 这两个值实际不作区分，都写 stderr。src/ipclick/utils/log_util.py:298 `log_file=None if output in ("stdout", "stderr", "")`，:220-226 控制台 handler 固定 `logger.add(sys.stderr, ...)`。填 "stdout" 的人如果 `ipclick run > app.log` 会发现文件是空的。
FIX: 改成「`"stdout"` / `"stderr"` / 留空都等于「只打控制台」，实际统一写 stderr（这样日志不会污染 `--json` 之类的 stdout 契约）——想重定向请用 `2>`」。
