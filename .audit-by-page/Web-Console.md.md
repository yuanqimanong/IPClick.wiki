## 1 [HIGH/wrong] 第 9-11 行（开头的第二个实例示例）
CLAIM: # 同一目录起第二个实例：gRPC 与 Web 两个端口都要岔开
ipclick run --port 9528 --web-port 9531 -w
REALITY: 9528 就是 gRPC 的默认端口（src/ipclick/ports.py:6 `DEFAULT_GRPC_PORT = 9528`，Web 默认是 9527，ports.py:8）。所以 `--port 9528` 什么也没岔开，第二个实例照抄这行会在绑定 gRPC 端口时直接死掉（src/ipclick/server.py:343 `raise RuntimeError(f"Failed to bind to address {self.listen_addr}")`）。单进程默认路径 `reuseport=False`（server.py:495），撞端口必崩。
FIX: 把 gRPC 端口换成一个真的没被占的号，例如 `ipclick run --port 9628 --web-port 9531 -w`；并顺带说明 9528/9527 分别是 gRPC / Web 的默认值。Troubleshooting.md:299 有同一处错误，一起改。

## 2 [MEDIUM/wrong] 第 101 行「请求流 /trace」
CLAIM: 每个请求一条记录，**实时刷新**（每 3 秒）。
REALITY: 默认 5 秒：`DEFAULT_LIVE_MS = 5000`（src/ipclick/web/templates/trace.py:18），渲染成 `data-live-interval="{live_ms}"`（trace.py:128），前端 `applyInterval(parseInt(live.dataset.liveInterval || '5000'))`（src/ipclick/web/assets.py:829）。而且页面上有档位切换：关闭 / 1 秒 / 5 秒 / 30 秒（`LIVE_INTERVALS`，trace.py:11-16，控件在 trace.py:29-39），档位会 replaceState 写回地址栏（assets.py:837-842）。
FIX: 改成「默认每 5 秒；页面右上角可切 关闭 / 1 秒 / 5 秒 / 30 秒，档位记在地址栏里，收藏/分享链接都带着」。

## 3 [MEDIUM/wrong] 第 117 行
CLAIM: 支持按状态、适配器、节点、关键词筛选。
REALITY: 没有节点筛选。`TracePage._query_records` 只取 status / adapter / q / limit 四项（src/ipclick/web/pages/trace.py:45-50），再传给 `recorder.query(limit, status_class, adapter, keyword)`（pages/trace.py:56-61）；表单也只渲染 状态 / 适配器 / URL 包含 / 条数 四个控件（src/ipclick/web/templates/trace.py:131-141）。节点只是表格里的一列，不能过滤。
FIX: 去掉「节点」，写成「按状态、适配器、URL 关键词、条数筛选」；状态可选值顺带列全：全部 / 只看失败 / 2xx / 3xx / 4xx / 5xx / 连接失败（templates/trace.py:117-125）。

## 4 [MEDIUM/missing] 第 76-330 行「页面」一节（对照第 59 行「六个页面」）
CLAIM: （左导航）六个页面 …… 随后只有 总览 / / 请求流 /trace / 试一试 /test / 组件 /components / 配置 /config 五节（外加「集群节点管理」作为配置页分页）
REALITY: 导航第六项是 `("/skill", "AI 接入", "sparkles")`（src/ipclick/web/templates/base.py:44-51），文档整页没提。此外 `/skill.md`（下载 SKILL.md）、`/deploy`、`/deploy.zip`（按节点生成部署 toml/env、打 ZIP）也都是实存路由（src/ipclick/web/server.py:279-300），文档同样没有。
FIX: 补一节「AI 接入 `/skill`」（页面 + `/skill.md` 下载），并把 `/deploy` / `/deploy.zip` 写进「集群节点管理」那一节——它是从节点列表点进去的部署清单页。

## 5 [MEDIUM/stale] 第 107-115 行请求流的列说明表
CLAIM: | 列 | 说明 | 时间 / 节点 / 适配器 / 方法 / URL / 状态码 / 耗时 / 重试 |
REALITY: `trace_table` 的表头是 时间 / 状态 / 方法 / URL / 适配器 / 节点 / 耗时 / **大小** / （无名标记列）（src/ipclick/web/templates/base.py:282-286）。差异有三处：文档漏了「大小」列；把「方法 / URL」写成一列而实际是两列；把「重试」当成独立列，实际重试是标记列里的一个 pill，和「转发」「流式」「排队 Nms」共用同一列（base.py:255-264）。
FIX: 按 base.py:282-286 的真实表头重排，并说明最后一列是标记位：转发 / 流式 / 重试 N / 排队 Nms。

## 6 [MEDIUM/wrong] 第 113 行
CLAIM: | 状态码 | `-1` 表示传输故障 |
REALITY: 界面上不显示 -1。`status_pill` 对 `status_code < 0` 渲染的是文字 pill「失败」（src/ipclick/web/templates/base.py:78-79 `if status_code < 0: return pill("失败", "bad")`）。原始 -1 只出现在 `/api/trace` 的 JSON 里（pages/trace.py:99 `"status_code": r.status_code`）。
FIX: 改成「传输故障显示为红色的『失败』标签（JSON 接口里是 -1）」。

## 7 [MEDIUM/wrong] 第 285-297 行「保存即生效，不用重启」
CLAIM: 保存会**原地重建** `ClusterConfig` 与 `NodePool`：新节点立刻参与转发轮询……
REALITY: 多进程模式下完全不热更新。`PageContext.hot_reload_cluster` 先算 `resolve_processes(configured_processes)`，>1 就直接 return，只留一条提示「当前为多进程模式：集群配置已保存，需重启 ipclick 才会在全部 worker 生效」（src/ipclick/web/pages/context.py:186-193）。而「工作进程数」正是配置页上可编辑的一项（src/ipclick/web/editable.py，SERVER.processes）。另外单进程且未开转发时走的是 `_node_pool.stop()` + `_start_node_pool()`（src/ipclick/server.py:200-203），健康计数会清零——「按 id 复用已有节点状态」只在 ForwardingTaskService 那条路成立（cluster/forwarder.py:192 → cluster/pool.py:144-168）。
FIX: 加一句前提：「仅单进程模式（`[SERVER].processes = 1`，默认）。多进程时配置只写盘，页面会明确提示需要重启」；并把「复用节点状态」限定为开启服务端转发的情形。Troubleshooting.md:266「节点列表是例外……不用重启」同样要加这个前提。

## 8 [MEDIUM/wrong] 第 247 行可改配置分组表「连接池」一行
CLAIM: | 连接池 | 连接池总上限、长连接保活上限（**只有 niquests 读这两项**） |
REALITY: `max_connections` 不止 niquests 读。curl_cffi 适配器的异步会话直接用它：`_curl_cffi.AsyncSession(max_clients=self.settings.max_connections, ...)`（src/ipclick/adapters/curl_cffi_adapter.py:92）。niquests 读的是两项（niquests_adapter.py:87-88 `pool_connections=max_keepalive_connections, pool_maxsize=max_connections`）。所以「只有 niquests」对 `max_keepalive_connections` 成立，对 `max_connections` 不成立（开 `[SERVER].async_mode` 时默认适配器就会读它）。
FIX: 改成「长连接保活上限只对 niquests 生效；连接池总上限 niquests 读，curl_cffi 在异步模式下也当作会话并发上限用」。src/ipclick/web/editable.py:253 的 hint 文案有同样问题，可以一起修。

## 9 [MEDIUM/stale] 第 363-369 行「关于页面里的 JavaScript」
CLAIM: 页面里只有几十行 JS，因为有三件事没有它做不好：手动切主题、装依赖的状态轮询、请求流的局部刷新。除此之外一行不多写。
REALITY: 两段脚本合起来约 365 行：`SCRIPT_BOOT` 是 src/ipclick/web/assets.py:487-501，`SCRIPT_MAIN` 是 assets.py:503-853。功能块有六个，源码里各自带标题注释：主题（assets.py:507）、弹窗（540）、复制到剪贴板（569）、就地 POST「测试连接 / 装卸依赖」（593）、按浏览器时区显示时间（754）、实时刷新与档位切换（775）。
FIX: 把行数改成「三百多行」，并把六件事列全——尤其「按看的人的时区渲染时间」（assets.py:761-773，解决容器跑 UTC 时时间对不上表），那是这一节最值得写下来的取舍之一。

## 10 [MEDIUM/missing] 第 131-133 行「试一试 /test」
CLAIM: 可以选：方法、适配器、超时、是否走代理、`automation_script`（需要服务端 `allow_scripts = true`）。
REALITY: 表单实际接收的字段远多于此（src/ipclick/web/pages/sandbox.py:220-272 与 _apply_body/_apply_maps）：`method`、`adapter`、`timeout`、`max_retries` 与 `retry_backoff`、`impersonate`（仅 curl_cffi）、`verify`、`allow_redirects`、`headers`、`cookies`、`params`、`body` + `body_kind`（raw/json）、`allowed_status_codes`、`proxy_mode`/`proxy_url`、**`automation_config`**、`automation_script`、`target_node`。漏掉 `automation_config` 尤其可惜——Recipes.md 里教的 `wait_for_selector` / `block_resources` 就是从这里试的。
FIX: 把列表补全，至少补上请求头 / cookie / 查询参数 / 请求体（raw 或 JSON）/ 允许的状态码 / 重试次数 / `automation_config`。

## 11 [MEDIUM/wrong] 第 147-149 行「指定目标节点」
CLAIM: 开了服务端转发时多一个"目标节点"下拉，选中后**跳过负载均衡**强制打到那一台。
REALITY: 只要 `[CLUSTER].nodes` 非空就有这个下拉，跟转发开没开无关。`PageContext.target_nodes()` 在拿不到运行时节点池时会退回读配置里的 `[CLUSTER].nodes`（src/ipclick/web/pages/context.py:131-150），转发只决定 `forwarding` 标记；模板据此改默认项的文字——转发开着是「按策略自动选（默认）」，没开是「本机执行（默认）」（src/ipclick/web/templates/sandbox.py:260-264）。没开转发时点名走的是 `_direct_send` 直连（pages/sandbox.py:209-218）。
FIX: 改成「配了集群节点就会多一个『目标节点』下拉（转发开着时默认项是『按策略自动选』，没开则是『本机执行』）；点名后跳过负载均衡直连那一台」。

## 12 [LOW/unclear] 第 80-87 行「总览 /」
CLAIM: 主区（每 5 秒自动更新，只换那一块，不重载整页）：
- 请求统计…… - 状态码分布条 - 各适配器…… - 最近请求 - 集群拓扑与各节点健康状况
REALITY: 只有前两项在实时区里。`data-live-src="/fragment/dashboard"` 的那个 div 只包着 `dashboard_live(snapshot)`（src/ipclick/web/templates/dashboard.py:59），而 `dashboard_live` 只渲染统计卡片 + 状态分布条（dashboard.py:183-198）。「各适配器」「最近请求」「集群」是同级但在 live div 外面的静态 card（dashboard.py:61-83），要刷整页才更新。
FIX: 把五项拆成「每 5 秒自动更新：请求统计 + 状态码分布条」和「随整页渲染：各适配器 / 最近请求 / 集群」两组。

## 13 [LOW/missing] 第 86-87 行与第 386-394 行 API 表
CLAIM: （总览主区）- 集群拓扑与各节点健康状况 …… （API 表只列 /api/status、/api/trace、/api/components/*、/api/nodes/probe）
REALITY: 总览的集群表格不是纯展示：每行带一个「摘除 / 恢复」按钮，POST 到 `/action`（src/ipclick/web/templates/dashboard.py:285-294 生成 `<form method="post" action="/action">` + `hidden_fields(csrf, "drain"|"undrain")`；路由在 src/ipclick/web/server.py:349-350，落到 server.py:207-215 的 `_web_action`）。文档既没说总览能摘节点，也没把 `/action` 列进接口表。
FIX: 在总览一节点明「集群卡片里可以就地手动摘除 / 恢复节点」，并把 `POST /action`（drain / undrain，需 CSRF）补进接口表。

## 14 [LOW/missing] 第 181-185 行组件状态三态表
CLAIM: | 未装 | 缺本体 | 可用 |（每个组件显示两级状态）
REALITY: 还有第四种徽标「本体未知」：`component_badge` 在 `browser is None and kind == "browser"` 时返回 `pill("本体未知", "warn")`（src/ipclick/web/templates/base.py:245-246）。它来自 `browser_ready` 返回 `None` 的情形，例如 camoufox 包在但 `camoufox.pkgman` 导不进来（src/ipclick/adapters/browser_engines.py:187-188），或引擎不在已知分支里（browser_engines.py:172）。EngineStatus.label 也有对应的「包已装，本体未知」（browser_engines.py:283-284）。
FIX: 表里加一行「本体未知 —— 包在，但探测不出本体状态（多半是包装坏了）—— 建议重装该组件或手动跑一次 fetch/install」。

## 15 [LOW/wrong] 第 305-312 行「测试连接」
CLAIM: 结论分三种，因为排查方向完全不同：（连不上 / 鉴权不通过 / 通过（对方未设防））
REALITY: 是四种。`_probe_title` 依次返回「连不上」「鉴权不通过」「通过（对方未设防）」「通过」（src/ipclick/web/pages/settings.py:34-41）。文档漏掉的正是最常见的那个——一切正常的「通过」。
FIX: 改成「结论分四种」并把「通过 —— 连上了、令牌对、对端也开了鉴权」列进表格；三种「要接着查」的保持现在的说明。

## 16 [LOW/missing] 第 25-30 行 `[WEB]` 配置块与第 42-49 行的告示框
CLAIM: host = "127.0.0.1"     # 默认只监听本机 …… **默认只监听 `127.0.0.1`。**……要远程访问请用 SSH 隧道
REALITY: 默认值对，但还有两个一行就能对外的命令行开关，文档全篇没提：`--web-host`（覆盖 `[WEB].host`）和 `--web-lan`（等价于 `--web-host 0.0.0.0`），见 src/ipclick/cli/main.py:143-152；两者冲突时会 UsageError（main.py:166-169）。真监听到非回环地址时启动会打两条告警（src/ipclick/web/server.py:115-125）。default_config.toml:447 也明确提到了 `ipclick run -w --web-lan`。
FIX: 在告示框里补一句：「局域网内自用可以 `ipclick run -w --web-lan`（等于 `--web-host 0.0.0.0`），此时启动会打两条明文 HTTP 告警——跨网段仍然请走隧道或反代」。

## 17 [LOW/missing] 第 209-212 行
CLAIM: 装的**不是** `ipclick[extra]`，而是从本机 ipclick 自己的元数据（`Requires-Dist`）读出来的依赖列表。……钉了版本又要求该版本能在索引上找到——本地开发版必然卡住。
REALITY: 读不到元数据时确实会回落到钉版本的那条路：`_install_targets` 在 `extra_requirements(extra)` 为空时返回 `(f"ipclick[{extra}]=={__version__}",)`，并附一条 note「读不到 ipclick 的依赖元数据，回落到 …（需要该版本在索引上可获取）」（src/ipclick/web/installer.py:209-218），note 会作为任务输出第一行显示（installer.py:418-419）。文档把这条路描述成绝对不会走。
FIX: 补一句「元数据读不出来时会回落到 `ipclick[extra]==<当前版本>`，页面会在任务输出里明说这一点——本地开发版走到这条路基本会失败，属于兜底而非常态」。
