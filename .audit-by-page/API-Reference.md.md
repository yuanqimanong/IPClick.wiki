## 1 [HIGH/wrong] ### 其它（第 134-139 行）
CLAIM: with downloader() as d: ...   # 上下文管理器
REALITY: `downloader` 是 `_LazyDownloader` 的**实例**，不是工厂函数，类里没有 `__call__`（src/ipclick/factory.py:104-172，`downloader: DownloadClient = _LazyDownloader()`，`__slots__ = ()`）。实测 `with downloader() as d: pass` 直接抛 `TypeError: '_LazyDownloader' object is not callable`。SDK-Usage.md:52 里的写法（`downloader.get(...)`，不加括号）才是对的。
FIX: 改成 `with downloader as d: ...`（`_LazyDownloader` 有 `__enter__`/`__exit__`，factory.py:161-165），或者干脆删掉这一行，只保留 `downloader.get(url)` 的直接用法。

## 2 [HIGH/wrong] ## 异常 → 表格 `URLNotAllowedError` 行 + 表后那句加粗结论（第 206、217-218 行）
CLAIM: `URLNotAllowedError` | URL 被 SSRF 策略拦下（`ValidationError` 的子类）…… **只有瞬时传输故障返回 `status_code == -1`，其余一律抛异常。**
REALITY: 服务端把 `URLNotAllowedError` 映射成 `PERMISSION_DENIED`（src/ipclick/services/errors.py:53），而客户端 `ClientBase._rpc_error` 只处理 UNAUTHENTICATED / INVALID_ARGUMENT / FAILED_PRECONDITION / RESOURCE_EXHAUSTED / UNAVAILABLE，其余一律落到 `return TransportError(...)`（src/ipclick/sdk.py:227-242）；`Downloader.request` 又 `except TransportError` 并 `return DownloadResponse.from_error(...)`（sdk.py:401-403），`from_error` 写死 `status_code=-1`（dto/models.py:352-362）。实测构造一个 PERMISSION_DENIED 的 RpcError，`_rpc_error` 返回的是 `TransportError`。也就是说被 SSRF 策略拦下的请求既不抛 `URLNotAllowedError`，也不抛任何异常，而是安静地返回 `status_code == -1`——正是这条分界线声称刻意避免的那种误导。
FIX: 要么在 `_rpc_error` 里补 `PERMISSION_DENIED -> URLNotAllowedError` 的映射后文档才成立；要么先按现状改文档：注明 SSRF 拒绝目前也表现为 `status_code == -1`（`error` 里带「被 URL 策略拒绝」），并把「其余一律抛异常」限定为 UNAUTHENTICATED / INVALID_ARGUMENT / FAILED_PRECONDITION / RESOURCE_EXHAUSTED 这四类。

## 3 [HIGH/wrong] ## 服务端 API → 自定义适配器（第 255-266 行）
CLAIM: class MyAdapter(DownloaderAdapter):\n    adapter_name = "my_adapter"\n    def download(self, task, **kwargs): ...\n…注册要在**服务端**进程里做，客户端只是传一个名字。
REALITY: 两处都错。(1) 抽象方法签名是 `download(self, url: str, *, method="GET", headers=None, cookies=None, params=None, data=None, json=None, files=None, proxy=None, timeout=60, max_retries=3, retry_delay=2.0, verify=True, allow_redirects=True, stream=False, impersonate=None, automation_config=None, automation_script=None, allowed_status_codes=None, kwargs=None) -> Response`（src/ipclick/adapters/base.py:107-131），服务端的调用是 `adapter.download(request.url, **self._build_download_kwargs(request))`（services/task_service.py:315）——没有 `task` 这个参数。(2) 适配器在 wire 上是 protobuf 枚举 `AdapterType`（dto/proto/task.proto:53），服务端用 `_adapter_display_name(request.adapter)` 从枚举值反查名字（task_service.py:75-79、192），所以 `"my_adapter"` 这个名字客户端根本发不出去——`IPClickAdapter.from_str("my_adapter")` 会抛「未知的适配器名称」（dto/models.py:46-53）。`register_adapter(MyAdapter)` 本身签名是对的（adapters/registry.py:113）。
FIX: 把示例签名改成 `def download(self, url: str, **kwargs) -> Response:`（返回 `ipclick.dto.response.Response`），并把最后一句改成实话：适配器名走 protobuf 枚举，自定义适配器只能**顶替**已有枚举名（如 `adapter_name = "niquests"`）才能被客户端选中；要一个全新的名字必须先改 `.proto` 的 `AdapterType` 与 `IPClickAdapter`。

## 4 [MEDIUM/wrong] ## 断点续传（第 222-228 行）
CLAIM: result.resumed          # 是否从断点接着下的
REALITY: `ResumeResult.resumed` 就是 `return self.attempts > 1`（src/ipclick/resume.py:41-44），只表示「传输尝试超过一次」。从头重下（`restarts` 自增，resume.py:144-146/177-179/198-200）时它同样为 True，所以它答不了「是不是从断点接着下的」。
FIX: 改成 `result.resumed  # 传输尝试超过一次（断过；不代表一定是续传成功）`，并把 `result.attempts` / `result.restarts` / `result.status_code` / `result.path` / `result.headers` 一并列出——真正判断「续上了」是 `attempts > 1 and restarts == 0`。

## 5 [MEDIUM/stale] ## gRPC 协议（第 288-297 行）
CLAIM: 服务名 `TaskService`，四个方法：Send / SendBatch / SendStream / Ping
REALITY: `service TaskService` 里有**五个** rpc：`Send`、`SendStream`、`SendBatch`、`Ping`、`Component`（src/ipclick/dto/proto/task.proto:232-249），stub 侧也是四个 + Component（dto/proto/task_pb2_grpc.py:41-56 只列了前四个客户端方法，但 proto 与服务端实现里 Component 是正式接口）。`Component` 是 0.5 加的远程组件管理（装 / 卸 / 下浏览器本体 / 查状态），默认关，靠 `[CLUSTER].allow_remote_install` 开（configs/default_config.toml:94）。
FIX: 把「四个方法」改成「五个方法」，表里补 `Component | 远程管理这台节点上的可选组件（默认关，需被操作方显式打开 [CLUSTER].allow_remote_install；关着时返回 PERMISSION_DENIED）`。这条正好符合本页「讲清取舍」的风格。

## 6 [MEDIUM/stale] ### 异步（第 129 行）
CLAIM: 接口与同步版一一对应。**服务端仍是同步的**，异步只在客户端这一侧。
REALITY: 服务端已经有异步实现：`[SERVER].async_mode = true` 时走 grpc.aio 协程模式（src/ipclick/server.py:240、370，src/ipclick/async_server.py:135，configs/default_config.toml:190-203）。默认关（实验性），但「服务端仍是同步的」已经不是事实。
FIX: 改成「服务端**默认**是同步的（一请求一线程）；`[SERVER].async_mode = true` 可切到 grpc.aio 协程模式，实验性、默认关，原因见配置注释。客户端异步与服务端并发模型是两件独立的事」。

## 7 [MEDIUM/stale] ## 命令行（第 268-286 行）
CLAIM: ipclick init … / ipclick run … / ipclick health … / ipclick config-info … （表里只有 init / run / health / config-info 四条）
REALITY: 顶层实际有 11 条命令：除了这四条，还有 `fetch`、`status`、`trace`（list/stats）、`node`（list/probe）、`component`（list/install/uninstall/browser）、`config`（show/get）、`skill`（show/install/path）——见 src/ipclick/cli/main.py:337-343 的 add_command，以及 `python -m ipclick --help` 的实际输出。另外 `run` 的选项还漏了 `--web-host` 与 `--web-lan`（main.py:143-153），`health` 漏了 `-c/--config`（main.py:212）。
FIX: 这一节要么补全（至少把「调用」那六条和 `skill` 列进去，并补 `--web-host`/`--web-lan`/`health -c`），要么改成一句「命令行只在这里给个入口，完整清单见[命令行](CLI)」，避免读者以为 CLI 就这四条。

## 8 [LOW/missing] ## 数据模型 → ### 枚举（第 186 行）
CLAIM: HttpMethod.GET / POST / PUT / PATCH / DELETE / HEAD / OPTIONS
REALITY: `HttpMethod` 还有 `TRACE = task_pb2.TRACE`（src/ipclick/dto/models.py:66），而且是活的：CLI `fetch -X` 用 `HttpMethod[method.strip().upper()]` 解析并在报错里列出全部成员（cli/agent.py:208-210），所以 `-X TRACE` 是合法输入。（同一处 `IPClickAdapter` 省掉 HTTPX / REQUESTS / UC 是对的——那三个在 proto 里标了 deprecated 或已从注册表移除。）
FIX: 补上 `TRACE`，或注明「另有 `TRACE`，协议支持但极少用」。

## 9 [LOW/unclear] ### `Downloader`（第 19-25 行）
CLAIM: tls: TLSSettings | None = None,
REALITY: `TLSSettings` 不在 `ipclick.__all__` 里（src/ipclick/__init__.py:41-66），必须 `from ipclick.tls import TLSSettings`（src/ipclick/tls.py，sdk.py:29 就是这么导的）。本页顶部的导入示例只给了 `Downloader, create_client, get_downloader, downloader`，读者按签名照写会 NameError。
FIX: 在签名下面补一行导入路径：`from ipclick.tls import TLSSettings`，并顺带说明大多数场景不用手搓它——`TLSSettings.from_config(section(config, "SECURITY"))` 已经在客户端里自动做了（sdk.py:198）。

## 10 [LOW/missing] ### `request()` —— 完整参数（第 82 行）
CLAIM: allowed_status_codes: list[int] | None = None,
REALITY: 签名默认值是对的，但实际生效的默认不是「空」：`DownloadTask.__post_init__` 里 `if not self.allowed_status_codes: self.allowed_status_codes = [200, 404]`（src/ipclick/dto/models.py:182-183），proto 注释也写「重试白名单，如 [200, 404]」（dto/proto/task.proto:81）。也就是说不传时 404 默认被当成「不必重试的正常结果」。
FIX: 在几处「值得单说的」里加一条：`allowed_status_codes` 不传时会被填成 `[200, 404]`——它是**重试白名单**而不是成功判定，`404` 默认不触发适配器内部重试（`resp.ok` 仍然是 False）。

## 11 [LOW/unclear] ## 命令行 → 表格 `run` 那一行（第 284 行）
CLAIM: `--web-port` 覆盖 `[WEB].port`（0.4，同目录起多实例时必须岔开）
REALITY: 括号里的「0.4」孤零零一个版本号，读不出是「0.4 起支持」还是「0.4 的默认端口」。配置注释里的说法是：`[WEB].port` 0.5.0 起默认 9527，0.4 是 9530（configs/default_config.toml:441-443，ports.py:11-12 的 LEGACY_WEB_PORT = 9530）。选项本身的行为（覆盖 `[WEB].port`、多实例必须岔开）与 cli/main.py:137-142 一致。
FIX: 改成「`--web-port` 覆盖 `[WEB].port`（默认 9527，0.4 是 9530）；同目录起多实例时必须岔开，否则第二个起不来」。
