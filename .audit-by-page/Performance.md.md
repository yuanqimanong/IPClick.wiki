## 1 [HIGH/wrong] 第 10 行
CLAIM: 「gRPC 的 `maximum_concurrent_rpcs` 设为它的两倍，超出的请求排队而不是无限堆积」
REALITY: 是 **8 倍**。src/ipclick/server_settings.py:22 `RPCS_PER_WORKER = 8`，:69-72 `concurrent_rpcs` = `max_concurrent_rpcs or max_workers * RPCS_PER_WORKER`（实测默认 `max_workers=100` → 800）。「×2」是 0.5.0 之前被修掉的旧行为，src/ipclick/configs/default_config.toml:177-184 记着它的后果：「0.5.0 之前它被写死成 max_workers * 2，于是默认配置下只要客户端并发超过 200 就会收到 RST_STREAM(REFUSED_STREAM) …… 实测 500 并发时成功率掉到 68.7%，而那时服务端 CPU 只用了 1.45 个核」。
FIX: 改成：「gRPC 的准入上限 `maximum_concurrent_rpcs` 默认取它的 **8 倍**（默认配置下 100 × 8 = 800），对应配置项是 `[SERVER].max_concurrent_rpcs = 0`（0 = 派生）。这一项决定"队能排多长"，和 `max_workers`（"同时能干多少活"）是两件事。」并把旧行为作为坑保留：0.5.0 之前写死 ×2，默认配置下客户端并发一过 200 就吃 `RST_STREAM(REFUSED_STREAM)`，SDK 按 `UNAVAILABLE` 重试两次仍被拒，实测 500 并发成功率 68.7%——那时 CPU 只用了 1.45 个核，不是忙不过来，是自己把门关上了。

## 2 [HIGH/wrong] 第 8-9 行，以及第 211-212 行
CLAIM: 「`SendBatch` 的并发度上限 —— 批量**不会**再开一个自己的池」；「并发度受 `max_workers` 约束，且**不会**为批量另开一个池」
REALITY: `SendBatch` **有**自己的线程池，只是容量同样取 `max_workers`。src/ipclick/services/task_service.py:489-499 `_batch_pool()` 惰性创建 `ThreadPoolExecutor(max_workers=self._batch_concurrency, thread_name_prefix="ipclick-batch")`；:110 `self._batch_concurrency = ServerSettings.from_config(...).max_workers`。它和 gRPC 自己的 handler 线程池（server.py:299 `futures.ThreadPoolExecutor(max_workers=...)`）是两个池。本页第 219-220 行「**线程池改为共用**」说的才是对的——共用指的是「服务级一个池、跨批量调用复用」，不是「不开池」。
FIX: 两处都改成同一句准确表述：「`SendBatch` 走的是一个**服务级的专用线程池**（`ipclick-batch`），容量同样取 `max_workers`——所以总并发仍然被 `max_workers` 这一个数字圈住，不会变成 `max_workers × 并发批量数`。」并保留背压那点：批量提交到 `in_flight >= max_workers` 就先取一个结果再继续（task_service.py:465-470），因为 `ThreadPoolExecutor` 的内部队列无界，不施加背压的话超长客户端流会把全部任务和请求体堆进内存。

## 3 [HIGH/stale] 第 115-116 行（以及第 109 行的示例）
CLAIM: 「**`wait_until = "networkidle"` 是最大的隐形开销**。页面有 WebSocket、SSE 或定时轮询时网络永远不会静默，每个请求都会耗满 `page_load` 才返回。」
REALITY: 这个坑已经被兜住了，而且 networkidle 是**默认值**。src/ipclick/adapters/browser_settings.py:55 `wait_until: str = "networkidle"`；src/ipclick/adapters/browser_adapter.py:50-51 导航时先按 `load` 完成（`_goto_state`），:54-64 再用 `[BROWSER.timeout].settle`（默认 5 秒，browser_settings.py:53）去等 networkidle，等不到只打一条 warning 并按 load 时的内容返回。所以长连接页面最坏多花 5 秒，不会耗满 `page_load`（默认 30 秒）。default_config.toml:372-381 与已修订的 Browser-Rendering.md:87-91 都是这个说法。
FIX: 整条改写：「**`wait_until` 是最影响耗时的一项，默认是 `networkidle`。** 它的经典风险（长连接页面永远等不到静默）已经兜住了：先按 `load` 完成导航，再用 `[BROWSER.timeout].settle`（默认 5 秒）额外等网络空闲，等不到只 warning 并按 load 时的内容返回。所以 WebSocket / SSE / 轮询页面最坏多花 5 秒。想省掉这几秒：`settle = 0`，或 `wait_until = "load"`——但要知道代价，`load` 之后才由 JS 填进来的内容会被**静默丢掉**（响应仍是 200、DOM 也完整，只是少一块）。」示例块里的 `wait_until = "load"` 也要加注释说明这是在改默认值、且是拿完整性换延迟。

## 4 [HIGH/wrong] 第 99-100 行（以及第 90 行表格的第三行）
CLAIM: 「3. **永久性导航错误照样重试** —— `ERR_NAME_NOT_RESOLVED`、`ERR_CONNECTION_REFUSED` 重试三次还是同样结果，白白多花 16 秒。」表格里写「永久性导航错误（域名不存在等）| **0.2 s**」
REALITY: 举的两个例子恰好**不在**永久错误名单里。src/ipclick/adapters/base.py:56-62 `_PERMANENT_NAV_ERRORS` = `ERR_UNSAFE_PORT`、`ERR_UNKNOWN_URL_SCHEME`、`ERR_INVALID_URL`、`ERR_DISALLOWED_URL_SCHEME`、`ERR_BLOCKED_BY_CLIENT`；base.py:65-70 只有命中这五个才转成 `ValidationError` 从而不重试（browser_adapter.py:241 调用点）。DNS 失败和连接被拒可能是暂时的，照常重试。已修订的 Browser-Rendering.md:185-189 明确写了这一点并特意提醒这两个「**不在**这个名单里」。
FIX: 把名单换成真的那五个，并保留对照：「3. **永久性导航错误不再重试** —— `ERR_UNSAFE_PORT`、`ERR_INVALID_URL`、`ERR_UNKNOWN_URL_SCHEME`、`ERR_DISALLOWED_URL_SCHEME`、`ERR_BLOCKED_BY_CLIENT`，都是"这个 URL 本身就不该访问"，重试三次还是同样结果，白花 16 秒。注意 `ERR_NAME_NOT_RESOLVED`、`ERR_CONNECTION_REFUSED` **不在**名单里——DNS 和连接失败可能是暂时的，照常重试。」表格第三行的括注也改成「（非法 URL / 被禁协议等）」，和 Browser-Rendering.md 一致。

## 5 [HIGH/stale] 第 46-54 行「### 集群下的限流」
CLAIM: 「客户端分发模式下每台各算各的，实际总量是 `节点数 × 限额`。需要全局精确控制就用转发模式。」
REALITY: 客户端分发下 **QPS 会按存活节点数自动均分**，不再是简单的 N 倍。src/ipclick/server.py:399-419 `_wire_rate_sharding`：非转发模式且 `per_host_qps > 0` 且配了 nodes 时，把 `limiter.set_cluster_size` 挂到节点池的健康回调上；src/ipclick/limiter.py:126-138 + :299-303 `cluster_share(qps, live_nodes) = qps / live_nodes`，日志是「集群限流分片：X QPS / N 个存活节点 = 本节点 Y QPS」。default_config.toml:309-317 记着这是 0.7.0 起的行为和它的代价（负载不均时浪费额度）。另外两点本页完全没提：分片只作用于 `per_host_qps`，`per_host_max_concurrent` 不分片；以及 default_config.toml:319-321——`[SERVER].processes > 1` 时每个进程各算各的，实际速率是 `processes × per_host_qps`，同机进程间没有分片机制。
FIX: 按三种形态重写这一节：「单机——精确，就一个进程在算。`forward = "on"`——精确，所有任务都从入口进来，在那一台上算就是全局的，**要精确限流这是最省事的形态**。`forward = "off"`——会**按存活节点数自动均分**（0.7.0 起，份额随健康探测变化，一台挂了幸存者立刻分到更多，不需要协调者）；代价是负载不均时浪费额度：四台三台闲着，忙的那台仍只能用 1/4。两条边界要记住：分片只管 `per_host_qps`，`per_host_max_concurrent` 仍是每台各算各的；`[SERVER].processes > 1` 时进程之间**没有**分片，实际速率是 `processes × per_host_qps`，要精确就自己除以进程数。」

## 6 [HIGH/wrong] 第 155-162 行「超时怎么算」
CLAIM: 「默认值（timeout=300、max_attempts=3、initial=1、exponent=2）下最坏约 `300 × 4 + (1 + 2 + 4) = 1207` 秒。**客户端的 deadline 要留够，否则会在服务端还在重试时就先超时。**」
REALITY: 用 SDK 时这两句都不成立。`DownloadTask.timeout` 默认是 **60**（src/ipclick/dto/models.py:128-129），并且 `to_protobuf` 总是把它写进 `timeout_seconds`（models.py:246-247），服务端只在客户端没给这个字段时才回退 `[DOWNLOADER].download_timeout = 300`（task_service.py:278-282，default_config.toml:256-258 也写明「这些是"请求未显式传参时"的默认值」）。所以 SDK 默认最坏约 `60 × 4 + 7 ≈ 247` 秒。deadline 也是自动算的：src/ipclick/sdk.py:36 `_RPC_TIMEOUT_MARGIN = 30.0`、:304 `task.timeout * (task.max_retries + 1) + 30`，实测默认 270 秒。已修订的 API-Reference.md:76 也写的是 `timeout: float = 60`。
FIX: 把两组默认值分开写：「**SDK 侧**默认 `timeout=60`、`max_retries=3`，最坏约 `60 × 4 + (1+2+4) ≈ 247` 秒；客户端 deadline 由 SDK 自己按 `timeout × (max_retries+1) + 30s` 算好（默认 270 秒），不用手动留余量——你调大 `timeout`，deadline 会跟着涨。**服务端侧** `[DOWNLOADER].download_timeout = 300` 只在请求没显式传 `timeout` 时才生效（自己写 gRPC 客户端、不填 `timeout_seconds` 就是这一档，最坏约 1207 秒——这时 deadline 得自己算）。」另外退避带 ±20% 抖动（retry.py:25、113），公式前面加个「约」更准。

## 7 [MEDIUM/missing] 第 3-14 行「## 服务端并发模型」
CLAIM: 整节只讲 `max_workers` 一项，末尾（第 144-146 行）也只说「上千个就要考虑改成多进程部署」
REALITY: `[SERVER]` 里跟性能直接相关的另外三项一个都没提，而 default_config.toml 把最关键的结论写在那里：processes（default_config.toml:157-176——「**GIL 才是吞吐天花板**。实测 16 核机器上单进程只能用出 1.45 个核，`max_workers` 从 32 调到 256 对吞吐没有任何影响（279.8 / 277.9 QPS，差异在噪声内）；起 4 个进程实测吞吐从 313 QPS 涨到 663 QPS」，0 = 按 CPU 核数自动、上限 8，见 server_settings.py:26、127-136，仅 Unix 可用、Windows 上降级为单进程）；max_concurrent_streams（default_config.toml:186-190 + server_settings.py:74-77——0 = 跟随 `max_concurrent_rpcs` 且不低于 100，「SDK 一个 Downloader 一条 channel，所以这个值直接就是单个客户端的并发天花板」）；async_mode（default_config.toml:192-207，实验性，curl_cffi 实测 524 → 1361 QPS）；以及 `[SERVER].compression`（默认 gzip，default_config.toml:216-219）。
FIX: 在本节后面补一小节「加线程解决不了 GIL」：一请求一线程是 CPython 进程，`max_workers` 只决定"能同时挂多少活"，多核要靠 `[SERVER].processes`（1 = 单进程默认；0 = 按核数自动、上限 8；仅 Unix，Windows 上会 warning 并降级）。给出那两组实测数字（单进程只用出 1.45 核、32→256 线程无差异；4 进程 313 → 663 QPS），再点一句每进程各有一份适配器与连接池、内存按进程数线性增长、Web 管理端只在 0 号进程里起。另外补 `max_concurrent_streams`（0 = 跟随 rpcs、不低于 100；一个 `Downloader` 就一条连接，所以这个值就是单客户端天花板）和 `async_mode`（实验性，默认关的两条理由）。

## 8 [MEDIUM/missing] 第 119-136 行「### 内存」
CLAIM: 「≤4 GB 内存的机器上用 camoufox 请把 `max_pages` 设成 1~2」——只给了手动建议，没有 `max_pages = 0` 这条路
REALITY: `max_pages = 0` 会按可用内存自动推导，规则很具体：src/ipclick/adapters/browser_settings.py:127-137（`ENGINE_PAGE_BUDGET_MB` camoufox 400 / playwright·patchright·drissionpage 250、`DEFAULT_PAGE_BUDGET_MB = 300`、`MEMORY_HEADROOM_MB = 1024`、`MAX_AUTO_PAGES = 16`）、:183-197（`resolve_max_pages` = `max(1, min((可用内存-1024)//单页预算, cpu_count, 16))`）、:140-180（容器里**优先读 cgroup 限额**，不看 /proc/meminfo）。默认保持 4 而不是 0 是刻意的：default_config.toml:400-401「自动推导会因机器而异，静默改变既有部署的行为不合适」。`ipclick config-info` 会显示 `N（auto）`（browser_settings.py:200-203）。
FIX: 在这一节加一段：「不想自己算就写 `max_pages = 0`：按**可用内存**推导——单页预算按引擎分（camoufox 400 MB、Chromium 系 250 MB），给系统留 1 GB 余量，再用 CPU 核数和硬上限 16 封顶，至少 1。容器里优先读 cgroup 限额而不是 `/proc/meminfo`（后者报的是宿主机内存，照它推导会在 512 MB 的容器里开十几个页面然后被 OOM killer 杀掉，现象只是"容器莫名其妙重启"）。默认仍是 4 而不是 0，因为自动推导会因机器而异，静默改变既有部署的行为不合适。`ipclick config-info` 里这一项会显示成 `2（auto）` 之类，能直接看出推导结果。」
