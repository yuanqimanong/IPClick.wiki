## 1 [HIGH/wrong] 第 109-117 行「统计」的 `r.stats(days=30)` 示例输出
CLAIM: r.stats(days=30)
# {
#   "total": 12045, "ok": 11890, "failed": 155,
#   "success_rate": 98.7, "avg_ms": 412.3, "bytes": 1502398112,
#   "by_adapter": {...},
#   "source": "sqlite", "dropped": 0, "sqlite_failed": False,
# }
REALITY: 这些键没有一个在顶层。`TraceRecorder.stats()`（src/ipclick/trace.py:944-949）返回 `{"process": <Counters.snapshot()>, "recorder": <status()>}`，开了 sqlite 才再合入 `window_days` / `window` / `daily` / `top_hosts`（trace.py:951-971）。`total`/`ok`/`success_rate`/`avg_ms`/`bytes`/`by_adapter` 在 `process` 里（trace.py:260-276），`source`/`dropped`/`sqlite_failed` 在 `recorder` 里（trace.py:920-941）。实测 `r.stats(days=7).keys()` == `['process','recorder']`。
FIX: 把示例换成真实结构，并说明两层的分工：`process` 是本进程实时计数、`recorder` 是记录后端状态、`window`/`daily`/`top_hosts` 只在 sqlite_enabled 时出现。

## 2 [HIGH/wrong] 第 91-99 行「查询」代码块
CLAIM: r.recent(limit=50)                              # 内存里最近的
r.query(limit=100, status_class="failed")       # 落盘的，可筛选
REALITY: `TraceRecorder.query()` 返回的是 `tuple[list[TraceRecord], str]` —— 记录列表加数据来源标记（src/ipclick/trace.py:888-914，`return (self.sink.query(...), "sqlite")` / `return self.recent(...), "memory"`）。示例把它和 `recent()`（trace.py:875-886，返回纯列表）并列，读者会直接 `for r in r.query(...)`，拿到的却是 (list, str) 两个元素。
FIX: 写成 `records, source = r.query(limit=100, status_class="failed")`，并说明 source 是 `"sqlite"` 还是 `"memory"`（sink 挂了会自动退回内存）。

## 3 [MEDIUM/wrong] 第 101 行、第 84 行（失败索引）
CLAIM: `status_class` 可选 `ok` / `failed`。`failed` 的定义是 `status_code < 0 或 >= 400`。…… **专门的失败索引** —— `WHERE status_code < 0 OR status_code >= 400` 的部分索引
REALITY: 分界线是 200 不是 0。`_status_clause("failed")` = `"status_code < 200 OR status_code >= 400"`（src/ipclick/trace.py:766），偏索引也是 `CREATE INDEX ... WHERE status_code < 200 OR status_code >= 400`（trace.py:324），`TraceRecord.ok` 是 `200 <= status_code < 400`（trace.py:82）。另外 `ok` 根本不是受支持的取值：`_status_clause` 的映射表里没有它（trace.py:760-768），sqlite 路径会退化成不加任何 WHERE（返回全部），内存路径 `_matches` 走 `record.status_class == "ok"`（trace.py:989），而 `classify_status` 只产出 failure/2xx/3xx/4xx/5xx（trace.py:39-49），永远匹配不上——同一个参数在两条路上一个「全给」一个「全不给」。
FIX: 把两处 `< 0` 改成 `< 200`；把可选值改成实际支持的 `2xx` / `3xx` / `4xx` / `5xx` / `failure` / `failed`（`error` 是 `failed` 的别名），删掉 `ok`。

## 4 [MEDIUM/wrong] 第 119-120 行
CLAIM: 统计结果有 **10 秒的窗口缓存**。Web 端每 2 秒轮询一次，不缓存的话每次都会对整个保留期做一次聚合。
REALITY: 10 秒缓存对（`WINDOW_CACHE_TTL = 10.0`，src/ipclick/trace.py:34，用在 trace.py:951-971）；轮询周期不是 2 秒。总览页写死 5 秒（src/ipclick/web/templates/dashboard.py:59 `data-live-interval="5000"`），请求流页默认 5 秒且可切 1/5/30 秒或关闭（templates/trace.py:11-18）。
FIX: 把「每 2 秒」改成「默认每 5 秒（请求流页最快可切到 1 秒）」——顺带说明这就是为什么缓存 TTL 取 10 秒。

## 5 [LOW/missing] 第 43-45 行「记什么，不记什么」
CLAIM: **记**：时间、请求 uuid、执行节点、适配器、方法、URL、状态码、耗时、响应体大小、重试次数、是否为转发请求、排队耗时、错误信息、是否流式。
REALITY: 14 个字段和 TraceRecord 完全对得上（src/ipclick/trace.py:57-70），但落盘时有截断：URL 只存前 512 字符（`_URL_MAX_LEN = 512`，trace.py:36，用在 trace.py:107），错误信息只存前 500 字符（trace.py:114）。内存缓冲里是完整的，只有 SQLite 那份被截。查长 URL（带一大串 query 的接口）时这个差异会让人以为记错了。
FIX: 在这一节末尾加一句：「落盘时 URL 截到 512 字符、错误信息截到 500 字符；内存里那份是完整的」。

## 6 [LOW/missing] 第 10-19 行 `[TRACE]` 配置块
CLAIM: queue_size = 5000              # 写队列容量
REALITY: 这一项有下限 100，写小了会被静默改回默认值并打一条告警：`queue_size=_int("queue_size", defaults.queue_size, 100)`，`_int` 在回落时 `log.warning(f"[TRACE].{key} 不是 >= {minimum} 的整数，改用默认值 {default}")`（src/ipclick/trace.py:159-175）。`memory_size` / `retention_days` 的下限是 0（trace.py:170、173）。
FIX: 给 `queue_size` 注释加「最小 100，小于它会告警并回落到 5000」——这一页别处都在强调「静默」是最大的坑，这里正好是一条不静默的告警值得写下来。
