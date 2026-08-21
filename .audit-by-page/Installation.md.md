## 1 [HIGH/contradiction] ## 从源码安装（第 120 行）
CLAIM: uv sync --all-extras --all-groups      # 推荐，用 uv
REALITY: 这条命令必定失败。pyproject.toml:66-69 声明了两组互斥 extra：`[{extra="camoufox"},{extra="playwright"}]` 和 `[{extra="linux"},{extra="playwright"}]`，uv 遇到 --all-extras 会同时点亮互斥 extra 而直接报错。docker/Dockerfile:43-44 明确写着「刻意不用 --all-extras：…--all-extras 会同时点亮两者而直接失败」，Development.md:19 也写「**不能用 `--all-extras`。**」。本页自己在第 49-50 行同样写了「代价是 **`--all-extras` 用不了**」——同一页前后自相矛盾。
FIX: 把源码安装的推荐命令改成 Development.md 里那条可用的：`uv sync --all-groups`，要可选适配器再逐个列出 `--extra niquests --extra camoufox --extra patchright --extra drissionpage`；并在这里回指第 49-50 行的互斥说明。

## 2 [MEDIUM/stale] ### 各组合的实际体积（第 61-67 行的表格）
CLAIM: `+ [niquests]` → 22；`+ [win]`（DrissionPage）→ 20；`+ [linux]`（camoufox + patchright）→ 33
REALITY: 按仓库 uv.lock 解析（Linux / CPython 3.13，含 ipclick 本体）实际是：[niquests] 24、[win] 33、[linux] ≈50。证据：uv.lock:1301 niquests 3.21.0 依赖 charset-normalizer / urllib3-future / wassima，uv.lock:2227 urllib3-future 又拉 h11 / jh2 / qh3（共 +7）；uv.lock:471-483 drissionpage 4.1.1.4 依赖 click/cssselect/drissionget/drissionrecord/lxml/psutil/requests/tldextract/websocket-client，再经 drissionrecord→openpyxl→et-xmlfile、tldextract→filelock/requests-file，共 +16；uv.lock:88 camoufox 0.5.4 加 patchright 共 +33。表中另两行（`pip install ipclick` 17、`+ [niquests,playwright]` 27）经同样方法核对是对的，说明是部分行随上游依赖变化过时（尤其 DrissionPage 4.1.1 拆出了 drissionget / drissionrecord 子包）。
FIX: 按当前 uv.lock 重算这三行（24 / 33 / 50），或改成量级表述（「+10 以内 / +15 左右 / +30 以上」）以免上游一改就过时；顺带说明数字取自 uv.lock 的 Linux 解析。

## 3 [MEDIUM/wrong] ### 复用系统已装的浏览器（第 112-113 行）
CLAIM: 设了 `executable_path` 之后，安装状态检测以它为准。camoufox 例外——它必须用自己那份打过补丁的 Firefox，指别的没有意义。
REALITY: 代码里 camoufox 并不例外，两处都吃 executable_path：src/ipclick/adapters/browser_engines.py:161-165 的 `_probe_browser()` 第一件事就是 `if resolved.executable_path:` 直接按该文件是否存在返回，**在按引擎分支（:166 `if engine == "camoufox"`）之前**；启动时 browser_engines.py:385 `options["executable_path"] = settings.executable_path or _camoufox_executable()`，配了就用配的，不会回落到打过补丁的 Firefox，也不报错。所以「指别的没有意义」这个坑没被拦住，反而会静默生效。
FIX: 改成：camoufox 也会照用 `[BROWSER].executable_path`（检测与启动都以它为准），但指向普通 Firefox 会丢掉全部反检测补丁，属于配置陷阱——engine = "camoufox" 时请把 executable_path 留空。

## 4 [LOW/missing] ### 版本区间（第 45-47 行）
CLAIM: 这一点在 `pyproject.toml` 的 `[tool.uv].conflicts` 里显式声明了出来，uv 会为两者**各解一份依赖**
REALITY: pyproject.toml:66-69 声明的是**两组**互斥，不止 camoufox/playwright：`[{extra="camoufox"},{extra="playwright"}]` 与 `[{extra="linux"},{extra="playwright"}]`。因为 `[linux]` 聚合了 camoufox（pyproject.toml:47 `linux = ["ipclick[camoufox,patchright]"]`），`ipclick[linux,playwright]` 同样解不出来，文档没提。
FIX: 补一句：`[linux]` 因为含 camoufox，同样与 `[playwright]` 互斥（pyproject 里第二组 conflicts），别同时点亮。

## 5 [LOW/unclear] ## 验证装好了（第 171-172 行的引用块）
CLAIM: 「装没装」是每次现查的（走 `importlib.util.find_spec`，不执行模块代码）。
REALITY: 探测结果是**带进程内缓存**的，不是每次现查：src/ipclick/utils/module_probe.py:16-26 `installed()` 命中 `_installed_cache` 就直接返回，只有 `invalidate()`（module_probe.py:49-55，由 src/ipclick/adapters/registry.py:44 `refresh()` / Web 端「刷新状态」触发）才会清掉。文档紧接的下一句（点「刷新状态」就能看到）描述的行为是对的，只是「每次现查」与缓存不符。
FIX: 改成「查询时用 `importlib.util.find_spec` 探测、不执行模块代码，结果缓存在进程内直到显式刷新——所以在终端装完/卸完，点一下 Web 端「刷新状态」就能看到，不用重启进程」。

## 6 [LOW/stale] ### 为什么没有 `[all]`（第 56 行）
CLAIM: 四个浏览器内核全装是 70+ 个包和上 G 的浏览器本体
REALITY: 按 uv.lock 解析（Linux / CPython 3.13），base + camoufox + patchright + playwright + drissionpage 共 61 个包（再加 niquests 才 67）。「70+」偏高。
FIX: 改成「60 多个包」，或去掉具体数字只说「包数翻三倍还多」，避免随上游依赖漂移。

## 7 [LOW/unclear] ## 系统要求 → 内存（第 136-137 行）
CLAIM: 开浏览器渲染每个引擎实例约 **600 MB**
REALITY: 这个统一数字与本页链接的 Performance.md#容量规划 不一致：那张表里 600 MB 是 Chromium 系（playwright / patchright / DrissionPage）的数字，camoufox 标的是「更高（Firefox + 一整套扩展）」。而 camoufox 恰恰是 Linux/macOS 的默认引擎（src/ipclick/adapters/browser_engines.py:102-104 `default_engine()`），代码里也把它算得更重：src/ipclick/adapters/browser_settings.py:127-133 `ENGINE_PAGE_BUDGET_MB = {"camoufox": 400, "playwright": 250, "patchright": 250, "drissionpage": 250}`。
FIX: 写成「Chromium 系约 600 MB/实例，camoufox 更高」，与 Performance 页对齐；或只留链接不复述数字。
