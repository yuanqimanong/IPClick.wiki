## 1 [HIGH/wrong] ## 自定义适配器 的代码示例
CLAIM: class MyAdapter(DownloaderAdapter):\n    adapter_name = "my_adapter"\n\n    def download(self, task, **kwargs): ...
REALITY: 第一个位置参数是 URL 字符串，不是 task 对象。src/ipclick/adapters/base.py:107-131 抽象签名是 `download(self, url: str, *, method=..., headers=..., ...) -> Response`；src/ipclick/services/task_service.py:315 的调用是 `adapter.download(request.url, **self._build_download_kwargs(request))`。本项目里 `task` 是一个真实存在的、完全不同的概念（src/ipclick/dto/models.py:118 `DownloadTask`），照这个例子写 `task.url` 必然 AttributeError。示例也没有返回 `Response`，而 retry 装饰器（src/ipclick/adapters/retry.py:132-137 `stamp()`）会直接对返回值取 `.elapsed_ms`。
FIX: 把参数名改成 `url`，签名写成 `def download(self, url: str, **kwargs) -> Response:`，并让示例体返回一个 `Response`（`from ipclick.dto.response import Response`）。

## 2 [HIGH/wrong] ## 自定义适配器 注册后那一段
CLAIM: 注册后 `adapter="my_adapter"` 就能用了。注意这是**服务端**行为——注册要在服务端进程里做，客户端只是传一个名字。
REALITY: 客户端传不了这个名字。src/ipclick/dto/proto/task.proto:13-31 `adapter` 字段是封闭枚举 `AdapterType`，没有字符串逃生口；src/ipclick/dto/models.py:230-231 `to_protobuf()` 走 `IPClickAdapter.from_str(self.adapter)`，src/ipclick/dto/models.py:46-53 对未知名字直接 `raise ValueError(f"未知的适配器名称: {name!r}，可选值: ...")`。Web「试一试」也走同一条（src/ipclick/web/pages/sandbox.py:222-225）。所以自定义适配器只能在服务端进程内直接调用，走不了 gRPC。
FIX: 明确写清边界：`register_adapter()` 只影响服务端进程内的注册表，gRPC 的 adapter 字段是封闭枚举，自定义名字**无法**通过 SDK / Web 端请求到；要让客户端能选，得改 `task.proto` 的枚举并重新生成。

## 3 [HIGH/wrong] ### `allowed_status_codes`
CLAIM: 告诉适配器哪些状态码算"正常结束"。默认下 429/5xx 会触发重试；如果你就是要探测 404，把它列进来可以省掉三次无谓重试。
REALITY: 三处不对。(1) 默认不是空：src/ipclick/dto/models.py:182-183 `if not self.allowed_status_codes: self.allowed_status_codes = [200, 404]`，所以示例里的 `[200, 404]` 就是默认值，是个空操作。(2) 404 本来就不会重试：src/ipclick/adapters/settings.py:10 `DEFAULT_RETRY_STATUS_CODES = frozenset({429,500,502,503,504})`，src/ipclick/adapters/retry.py:104-108 `retries_status()` 只对 `status in retry_codes` 返回 True——404 从来没被重试过，省不下任何一次。(3) 它不影响「算不算正常结束」：src/ipclick/dto/models.py:371-373 与 src/ipclick/dto/response.py:65-73 的 `ok` / `is_success` 仍然严格只认 2xx。
FIX: 改成：这一项只做一件事——把列进来的状态码从重试名单里摘掉；只对本来会重试的码（默认 429/500/502/503/504）有意义，比如 `allowed_status_codes=[200, 503]`。同时写明默认值是 `[200, 404]`，以及它**不会**让 `resp.ok` 变 True。Recipes.md「把 4xx 当成正常结果」一节有同样两句错话，一起改。

## 4 [HIGH/wrong] ## 常见报错 表格第 5 行
CLAIM: | `本节点没有开启服务端转发…无法指定目标节点` | Web 端点名了目标节点，但本进程 `forward = "off"` |
REALITY: 全仓库没有这条报错（grep `无法指定` / `没有开启服务端转发` 只命中 src/ipclick/server.py:205 的一句无关文本），而且行为反了：`forward = "off"` 时 Web「试一试」照样能点名节点。src/ipclick/web/pages/sandbox.py:202-218 `_send_to_node()` 在没有 `send_to_node` 时走 `_direct_send()` → `ctx.call_node()` 直连目标节点；src/ipclick/web/templates/sandbox.py:263-274 对这种情况的提示正是「本机未开服务端转发，选中某一台时由本页**直连**它发一次请求（用集群内部令牌）」。
FIX: 删掉这一行，或改写成事实：`forward = "off"` 时选目标节点不会报错，页面会用集群内部令牌直连那台机器执行一次；点名失败时看到的是 `转发到节点 X 失败 —— UNAVAILABLE/UNAUTHENTICATED …`（src/ipclick/web/pages/sandbox.py:57-75）。

## 5 [MEDIUM/wrong] ## 装没装：现查，不用重启
CLAIM: "这台机器上哪些适配器能用"是**每次现查**的，走 `importlib.util.find_spec()`——不执行模块代码，纯文件系统级探测。
REALITY: 探测结果是缓存的，不是每次现查。src/ipclick/utils/module_probe.py:11-26 `installed()` 把结果存进 `_installed_cache` 并直接复用，只有 :50-55 `invalidate()` 会清；清的时机就是 src/ipclick/adapters/registry.py:44-47 `refresh()` → `browser_engines.refresh()` → `module_probe.invalidate()`，也就是文档下一段说的「点一下「刷新状态」」。段落自己前后矛盾。
FIX: 改成「走 `importlib.util.find_spec()` 探测（不执行模块代码），结果带缓存；Web 端的「刷新状态」会清掉这份缓存重新探测，所以装完 / 卸完点一下就生效，不用重启服务」。

## 6 [MEDIUM/wrong] ### 重试 — 「不会重试的东西」
CLAIM: **不会重试的东西**：`AdapterError`（依赖缺失、引擎未就绪、脚本语法错、永久性导航错误）
REALITY: 后两类抛的是 `ValidationError` 不是 `AdapterError`：src/ipclick/adapters/base.py:65-70 `raise_if_permanent_navigation_error()` 抛 `ValidationError`，:73-81 `raise_if_script_error()` 同样抛 `ValidationError`。两者都不重试是对的（src/ipclick/adapters/retry.py:188 `except (ValidationError, AdapterError): raise`），但异常类型写错了——而且这俩映射成不同的 gRPC 码：`ValidationError` 是 ValueError 子类（src/ipclick/exceptions.py:32）→ INVALID_ARGUMENT，`AdapterError` → FAILED_PRECONDITION（src/ipclick/services/errors.py:52-55）。写 `except AdapterError` 的人会漏掉一半。
FIX: 改成「`AdapterError`（依赖缺失、引擎未就绪）和 `ValidationError`（参数不合法、脚本语法错、永久性导航错误）都不重试」，并顺带写清 gRPC 码：前者 FAILED_PRECONDITION，后者 INVALID_ARGUMENT。

## 7 [MEDIUM/missing] ### 重试 — 退避公式
CLAIM: 等待时间 = `initial_backoff × exponent^已重试次数`，封顶 `max_backoff`。
REALITY: 少了抖动，而且抖动加在封顶**之后**。src/ipclick/adapters/retry.py:110-113 `delay_for()`：`capped = min(base_delay * exponent**attempt, max_backoff); return capped * uniform(*JITTER_RANGE)`，:25 `JITTER_RANGE = (0.8, 1.2)`。所以默认 `max_backoff = 30` 下单次等待实际能到 36 秒，而本页「超时」一节还要用这个公式去推最坏总耗时。
FIX: 公式后面补一句「再乘一个 0.8~1.2 的随机抖动（避免同批请求齐步重试），抖动在封顶之后施加，所以单次等待上界其实是 `max_backoff × 1.2`」。

## 8 [LOW/wrong] ## 常见报错 表格下面那句
CLAIM: 这四种说法刻意区分开：「装一下就能用」「再下个浏览器」「改配置」「改代码」
REALITY: 上面的表格是 6 行不是 4 行（httpx 已移除 / niquests 缺依赖 / camoufox 本体未就绪 / 适配器名拼错 / 服务端转发 / impersonate）。其中「服务端转发」那一行本身也不成立（见前一条）。
FIX: 删掉那一行错报错之后，把「四种」改成与实际行数一致的说法，或者干脆写「这几类刻意区分开」。

## 9 [LOW/missing] ## `niquests` — 引用块「requests 和 httpx 两个适配器不存在」
CLAIM: `requests` 和 `httpx` 两个适配器**不存在**……传这两个名字会得到一条明确的迁移提示
REALITY: 还有第三个也带专门提示：src/ipclick/adapters/registry.py:71-73 `_REMOVED_ADAPTERS["undetected_chromedriver"]` = 「不会实现（与 patchright / camoufox 能力重叠）。需要反检测的 Chromium 用 pip install "ipclick[patchright]"，需要最彻底的指纹伪装用 pip install "ipclick[camoufox]"」。它在 protobuf 里也占着 `UC = 4`（src/ipclick/dto/proto/task.proto:22，注释「未实现」）。
FIX: 这一段或「常见报错」表里加一行 `undetected_chromedriver`，说明它是「不会实现」而不是「还没做」，并指向 patchright / camoufox。

## 10 [LOW/unclear] ## 所有适配器共享的行为 开头那句
CLAIM: 不管用哪个适配器，下面这些都一样——它们实现在基类里而不是各写一遍
REALITY: 这四项里只有一部分在基类。重试是 src/ipclick/adapters/retry.py 里的 `@retry()` 装饰器，贴在每个适配器自己的 `download` 上（curl_cffi_adapter.py:119、niquests_adapter.py:128、browser_adapter.py:453、drission_adapter.py:135）；按 host 限流在服务层（src/ipclick/services/task_service.py:311 `with self.host_limiter.acquire(...)`），根本不在 `DownloaderAdapter` 里。
FIX: 改成「它们收敛在共享的一层里，而不是各写一遍：重试是统一的 `@retry()` 装饰器（`adapters/retry.py`），按 host 限流在服务层统一施加」。

## 11 [LOW/wrong] ## `curl_cffi` —— 默认
CLAIM: 不传的话用适配器自己的默认。
REALITY: SDK 侧在 DTO 里就把它填死了，走不到适配器的默认。src/ipclick/dto/models.py:179-180 `if self.adapter == IPClickAdapter.CURL_CFFI and not self.impersonate: self.impersonate = "chrome"`。适配器自己的 `DEFAULT_CHROME` 兜底（src/ipclick/adapters/curl_cffi_adapter.py:39、:64、:80）只在服务端直接构造适配器时才用得上。
FIX: 改成「不传的话 SDK 会自动填 `impersonate="chrome"`（由 curl_cffi 解析成它当前版本的 Chrome 指纹）」。
