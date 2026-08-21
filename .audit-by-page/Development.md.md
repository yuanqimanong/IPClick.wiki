## 1 [LOW/missing] 第 18-20 行
CLAIM: **不能用 `--all-extras`。** `[camoufox]` 与 `[playwright]` 在 `[tool.uv].conflicts` 里声明为互斥（camoufox 钉着 `playwright<1.61`）
REALITY: 版本描述对得上（uv.lock 里 camoufox 那组解出 playwright 1.60.0，而 `[playwright]` extra 要 `>=1.62.0,<2.0.0`，pyproject.toml:44），但 `conflicts` 里是**两组**不是一组：`[{extra="camoufox"},{extra="playwright"}]` 和 `[{extra="linux"},{extra="playwright"}]`（pyproject.toml:66-69）。而 `win = ["ipclick[drissionpage]"]` / `linux = ["ipclick[camoufox,patchright]"]` 这两个聚合 extra 全文没提，pyproject 一共 provides 7 个 extras（uv.lock:886）。
FIX: 补上第二组冲突，并顺带介绍 `win` / `linux` 两个按平台的聚合 extra——不然读者看到 `--extra linux --extra playwright` 也失败会不知道为什么。

## 2 [LOW/missing] 第 107-148 行「项目结构」树
CLAIM: （树里）cluster/ 只列了 node/pool/balancer/forwarder/tokens；web/ 只列了 server/snapshot/pages/templates/editable
REALITY: 树里每个文件都带注释，读者会当成完整清单，但漏了不少实际存在且分量不轻的模块：cluster/ 还有 client.py、discovery.py、probe.py（「测试连接」两层探测就在这里）、status_page.py；web/ 还有 assets.py（876 行，CSS + 两段 JS + `csp()`，正是 Web-Console 安全那一节的实现）、auth.py、curl_parser.py、deploy.py、installer.py（组件安装的六条守则全在这）。
FIX: 至少把 `web/assets.py`（样式与两段脚本、CSP 哈希的唯一来源）、`web/installer.py`（受限子进程安装）、`cluster/probe.py`（连通性 + 内部鉴权两层探测）补进树里——这三处都有 wiki 正文在引用它们的行为。

## 3 [LOW/unclear] 第 154-158 行
CLAIM: **`rpc/options.py` 是 keepalive 的唯一来源。**……现在服务端的下限由客户端间隔推导，改一处就够。
REALITY: 两个下限里只有一个是推导的：`MIN_PING_INTERVAL_WITHOUT_DATA_MS = KEEPALIVE_TIME_MS // 2`（src/ipclick/rpc/options.py:18）确实跟着客户端间隔走，而 `MIN_TIME_BETWEEN_PINGS_MS: Final = 10_000`（options.py:16）是写死的常量，改 `KEEPALIVE_TIME_MS` 不会带着它动。
FIX: 改成「其中 `min_ping_interval_without_data` 由客户端 keepalive 间隔推导（取一半）；`min_time_between_pings` 仍是写死的 10 秒，它只要小于客户端间隔就安全」。

## 4 [LOW/unclear] 第 63-71 行 CI 表格
CLAIM: | `checks` | ……装齐可选 extras，好让 basedpyright 能解析它们的 import | …… | `docker` | 构建镜像并冒烟测试 |
REALITY: `checks` 装的是 `--group lint --group proto` 加四个 extra（niquests/camoufox/patchright/drissionpage，.github/workflows/ci.yml:44-47）——刻意不含 playwright，正是上文说的互斥；「装齐」和前文「不能 --all-extras」放在一起容易读反。`docker` 做的事也比「构建镜像并冒烟测试」多：先建 `ENGINE=none` 的 slim 镜像快速验 Dockerfile（ci.yml:150-156），再建默认镜像，最后跑 `ipclick component list` 断言输出里 patchright 是「就绪」以确认浏览器本体真被打进去且非 root 读得到（ci.yml:172-180）。
FIX: `checks` 一栏写「装 lint/proto 两组 + 四个可选 extra（不含 playwright，与 camoufox 互斥）」；`docker` 一栏补上「先建 slim 镜像快速失败，再建默认镜像并断言 `component list` 里渲染引擎显示『就绪』」。
