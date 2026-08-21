## 1 [HIGH/stale] ## 配置 的 toml 块 + ### `wait_until` 表格
CLAIM: wait_until = "load"            # load / domcontentloaded / networkidle / commit；表格里 `load` 标着「所有资源加载完（默认）」
REALITY: 默认是 `networkidle`。src/ipclick/adapters/browser_settings.py:55 `wait_until: str = "networkidle"`；src/ipclick/configs/default_config.toml:372-381 有一整段讲为什么从 load 改成 networkidle（load 之后才由 JS 填进来的内容会被**静默丢掉**，响应仍是 200）。照文档以为默认是 load 的人，会对实测耗时和抓到的 DOM 都判断错。
FIX: toml 块改成 `wait_until = "networkidle"`，表格里把「（默认）」从 `load` 移到 `networkidle`，并把 default_config.toml:374-380 那段理由（load 会静默少一块内容）搬过来。

## 2 [HIGH/wrong] ### `wait_until` 表格下面的告警
CLAIM: 带 WebSocket、SSE 或定时轮询的页面**不要用 `networkidle`**——网络永远不会静默，每个请求都会耗满 `page_load` 才返回。
REALITY: 这个坑代码里已经兜住了，而且 networkidle 就是现在的默认值。src/ipclick/adapters/browser_adapter.py:50-51 `_goto_state()` 在 wait_until 是 networkidle 时先按 `load` 完成导航（:239 `page.goto(..., wait_until=_goto_state(...))`），:54-65 `_settle()` 再额外等 networkidle，预算是 `min(settle_timeout_ms, page_timeout_ms)`（默认 settle=5s，不是 page_load=30s），等不到只打一条 warning 并按 load 时的内容返回。所以最坏多花 5 秒，不会失败、也不会耗满 page_load。
FIX: 整段重写：说明 networkidle 是默认值、经典风险已被「先 load 再等 settle 秒」的两段式兜住，最坏代价是多花 `[BROWSER.timeout].settle` 秒；长连接页面想省掉这几秒就把 settle 设 0 或把 wait_until 改回 load。表格里 networkidle 那行的「可能一直等到超时」也要删掉。

## 3 [HIGH/wrong] ## 其它渲染参数 的代码示例
CLAIM: d.get(url, adapter="browser",\n      wait_for_selector="#content",\n      wait_for_timeout=2000,\n      screenshot=True)
REALITY: 这三个参数会被静默丢掉。src/ipclick/sdk.py:61-78 `_TASK_FIELDS` 不含它们，:281-282 未列名的 kwargs 全被塞进 `passthrough` 再 json 序列化成 `kwargs` 字段；而浏览器适配器从头到尾不读 `kwargs`——src/ipclick/adapters/browser_adapter.py:444-447 是从 `automation_config` 的 JSON 里取 `wait_for_selector` / `wait_for_timeout` / `screenshot` / `scroll_to_bottom`（DrissionPage 同理，drission_adapter.py:235-251）。请求会照常成功，只是既不等元素也不截图，没有任何报错。同一 wiki 的 SDK-Usage.md「浏览器渲染」一节用的才是正确写法。
FIX: 改成 `automation_config=json.dumps({"wait_for_selector": "#content", "wait_for_timeout": 2000, "screenshot": True})`，并补上同样只能从这里传的 `wait_until` / `block_resources` / `scroll_to_bottom`。顺便说明这些参数写错名字不会报错、只会被忽略。

## 4 [HIGH/wrong] ## 性能 — 关键改动第 3 条 与上方耗时表格
CLAIM: **永久性导航错误不重试**：`ERR_NAME_NOT_RESOLVED`、`ERR_CONNECTION_REFUSED` 这类错误重试三次还是同样的结果。（表格：永久性导航错误（域名不存在等）| **0.2 s**（原先 16 s））
REALITY: 举的两个例子都不在名单里，实际会照常重试。src/ipclick/adapters/base.py:56-62 `_PERMANENT_NAV_ERRORS = ("ERR_UNSAFE_PORT", "ERR_UNKNOWN_URL_SCHEME", "ERR_INVALID_URL", "ERR_DISALLOWED_URL_SCHEME", "ERR_BLOCKED_BY_CLIENT")`，:65-70 只对命中这些标记的错误抛 `ValidationError` 从而跳过重试。`ERR_NAME_NOT_RESOLVED`（就是表格里的「域名不存在」）和 `ERR_CONNECTION_REFUSED` 都不命中，所以那一行 0.2s 的承诺对它举的例子不成立。
FIX: 把例子换成名单里真有的：`ERR_UNSAFE_PORT`、`ERR_INVALID_URL`、`ERR_UNKNOWN_URL_SCHEME`、`ERR_DISALLOWED_URL_SCHEME`、`ERR_BLOCKED_BY_CLIENT`（即「URL 本身就不合法/被禁」这一类），表格那行的括号也从「域名不存在等」改成「非法 URL / 被禁协议等」。

## 5 [MEDIUM/missing] ## 配置 的 `[BROWSER.timeout]` 块
CLAIM: [BROWSER.timeout]\npage_load = 30\nscript_exec = 60
REALITY: 漏了第三个键 `settle`，而它正是让 networkidle 默认值安全的那一项。src/ipclick/adapters/browser_settings.py:53 `settle_timeout: float = 5.0`、:104 从 `timeout.get("settle")` 解析（`minimum=0.0`，0 表示不额外等）；src/ipclick/configs/default_config.toml:430-432 有注释。全 wiki 都搜不到 `settle`。
FIX: 补 `settle = 5`，注释写「`wait_until = "networkidle"` 时，load 之后额外等网络空闲的预算上限（秒）；等不到不算失败，只按 load 时的内容返回。设 0 = 不等」。

## 6 [MEDIUM/missing] ### `max_pages`
CLAIM: 同时打开的页面上限。无头浏览器每个页面几十到上百 MB，不设上限很容易把机器打满。超出的请求排队等待。
REALITY: 两件事没写。(1) `max_pages = 0` 是「按可用内存自动推导」：src/ipclick/adapters/browser_settings.py:183-197 `resolve_max_pages()`，单页预算 camoufox 400MB / chromium 系 250MB（:127-133），给系统留 1GB（:135），硬上限 16（:137），容器里优先读 cgroup 而不是 /proc/meminfo（:147-162）。(2) 这一项对 DrissionPage 完全无效：src/ipclick/adapters/drission_adapter.py:73 `ThreadPoolExecutor(max_workers=1)`，所有渲染串行走一个线程——而 DrissionPage 正是 Windows 的默认引擎。
FIX: 补一段 `max_pages = 0` 的自动推导规则（为什么按内存而不是核数、容器里读 cgroup），并明确标注「只对 playwright / patchright / camoufox 生效；DrissionPage 固定串行，一次只渲染一个页面」。

## 7 [MEDIUM/missing] ## 配置 的 toml 块（user_agent / viewport 两行）
CLAIM: user_agent = ""                # 留空则每次随机\nviewport = { width = 1920, height = 1080 }
REALITY: 这两项在 camoufox 上被直接忽略，而 camoufox 是 Linux/macOS 的默认引擎。src/ipclick/adapters/browser_adapter.py:418-423：引擎属于 `FINGERPRINT_MANAGED`（src/ipclick/adapters/browser_engines.py:98，只含 camoufox）时既不设 `viewport` 也不设 `user_agent`，填了 user_agent 只会打一条 debug 日志「camoufox 自带指纹伪装，忽略 [BROWSER].user_agent」；只有非 camoufox 引擎才把两者写进 context。
FIX: 两行后面各加一句「只对 playwright / patchright / DrissionPage 生效；camoufox 自带指纹管理，两项都会被忽略（默认引擎在 Linux/macOS 上就是 camoufox）」。

## 8 [MEDIUM/missing] ### `block_resources` —— 最有效的提速手段
CLAIM: 可选值：`image` `media` `font` `stylesheet` `script` `xhr` `fetch` `websocket` `other`。
REALITY: 这 9 个值只在 Playwright 家族按 `resource_type` 精确拦截（src/ipclick/adapters/browser_adapter.py:226-235 `context.route("**/*")` + `route.request.resource_type in blocked`）。DrissionPage 走的是 URL 后缀通配（src/ipclick/adapters/drission_adapter.py:293-306 `_RESOURCE_PATTERNS`），只覆盖 image / media / font / stylesheet / script，且靠扩展名匹配；`xhr` / `fetch` / `websocket` / `other` 映射到空 pattern，填了通过校验但一条都拦不掉——而 DrissionPage 是 Windows 默认引擎。
FIX: 在可选值后面加一句：`xhr` / `fetch` / `websocket` / `other` 只在 playwright / patchright / camoufox 上有效；DrissionPage 按 URL 后缀拦，只认前五类，且没有扩展名的请求拦不到。

## 9 [LOW/wrong] ## 两步安装 的报错示例
CLAIM: FAILED_PRECONDITION: 引擎 camoufox 的浏览器本体未就绪，请执行 python -m camoufox fetch
REALITY: gRPC 码对（src/ipclick/services/errors.py:55 `AdapterError → FAILED_PRECONDITION`），但这句文本仓库里不存在。实际是 src/ipclick/adapters/browser_engines.py:332-336 拼出来的 `浏览器引擎 'camoufox' 不可用（包已装，浏览器本体未就绪）：<路径> 不存在，需要 python -m camoufox fetch。安装：pip install "ipclick[camoufox]" && python -m camoufox fetch`（路径来自 :184-193 `_camoufox_browser_ready()`）。Adapters.md「常见报错」表里也是这句改写过的文本。
FIX: 换成真实报错原文（可以截短路径），这样用户能拿报错去搜。两页一起改。

## 10 [LOW/wrong] ## 排查 — 最后一句
CLAIM: Web 管理端的总览页也会显示每个引擎的三态：**未安装 / 包已装但本体未就绪 / 就绪**。
REALITY: 是四态，且标签不一样。src/ipclick/web/templates/base.py:239-247 `component_badge()` 返回 `未装` / `缺本体` / `本体未知` / `可用`；`本体未知` 对应 `browser is None`，也就是包装了但探不出本体——DrissionPage 在 PATH 上找不到 Chrome 时就是这个状态（src/ipclick/adapters/browser_engines.py:239-257 返回 `None`）。EngineStatus.label（同文件 :276-284）另有一套措辞：`包未安装` / `包已装，浏览器本体未就绪` / `包已装，本体未知` / `可用`。
FIX: 改成四态并用界面上真实的文案：`未装` / `缺本体` / `本体未知` / `可用`，并说明「本体未知」多半是 DrissionPage 在 PATH 上没找到 Chrome，可以用 `[BROWSER].executable_path` 指过去。

## 11 [LOW/unclear] ## 排查 — `ipclick config-info` 那两行
CLAIM: ipclick config-info     # 看"浏览器引擎"与"本体是否就绪"两行
REALITY: 实际输出的标签是 `引擎:` 和 `浏览器本体:`（src/ipclick/cli/main.py:289-290），同一段还会打 `页面上限:`（:293，带 auto 标注）和 `允许页内 JS:`（:294），后两行排查浏览器问题时同样有用。
FIX: 引号里的字改成命令真实打印的 `引擎:` / `浏览器本体:`，并提一句同段还有 `页面上限:` 和 `允许页内 JS:`。

## 12 [LOW/unclear] ## 四个引擎怎么选 表格 camoufox 行
CLAIM: camoufox | Firefox | 最彻底（改的是内核层） | 浏览器本体：**自带一份，约 1 GB**
REALITY: 和本页下一节自相矛盾。pip 包只有几 MB，那 1 GB 的 Firefox 要单独 `python -m camoufox fetch` 下到 `~/.cache/camoufox`（src/ipclick/adapters/browser_engines.py:90 `INSTALL_HINTS["camoufox"]`、:175-193 `_resolve_camoufox_binary()` / `_camoufox_browser_ready()`；default_config.toml:345-346）。本页「两步安装」和「装引擎」两节说的都是「不随 pip 包一起装」。
FIX: 这一格改成「自己那份 Firefox，需 `python -m camoufox fetch` 单独下（约 1 GB，装在 ~/.cache/camoufox）」——「自带」两个字容易被读成 pip 装完就有了。

## 13 [LOW/unclear] ## 装引擎：也可以在 Web 端点按钮
CLAIM: `/components` 页列出四个渲染引擎的**两级**安装状态（Python 包 / 浏览器本体），可以就地装包、下载本体、卸载。
REALITY: 四个引擎里只有三个能在页面上「下载本体」。src/ipclick/components.py:70-78 DrissionPage 的 `browser_command=""`（它用本机已装的 Chrome），src/ipclick/web/templates/components.py:214-219 只在 `component.get("browser_command")` 非空时才渲染「下载浏览器本体」按钮。
FIX: 补一句「DrissionPage 用本机已装的 Chrome，没有「下载本体」这一步，页面上只有装包 / 卸载两个按钮；它的本体状态是探测 PATH 上有没有 Chrome/Chromium/Edge」。
