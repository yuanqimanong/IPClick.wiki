## 1 [HIGH/wrong] 🚧 已知限制 · 最后一条（README.md:539）
CLAIM: **请求之间不共享 cookie jar**，每次请求相互独立
REALITY: 默认适配器恰好相反，而且是共享得不受控。TaskService 进程级缓存适配器实例（src/ipclick/services/task_service.py:103、150-157），CurlCffiAdapter 又按 (proxy, verify, impersonate) 缓存并复用 curl_cffi Session（src/ipclick/adapters/curl_cffi_adapter.py:68、163 `session = self._sessions.get((proxy, verify, impersonate))`），Session 自带 cookie jar，全项目没有任何一处清空它。实测（本地 server 连发两次 TaskService.Send）：req1 收到的 Cookie 头为空，req2 带上了 req1 的 `Set-Cookie`（cookie_seen="sid=abc123"）。只有浏览器系是每请求独立 context（src/ipclick/adapters/browser_adapter.py:215），DrissionPage 会显式清 cookie（src/ipclick/adapters/drission_adapter.py:271）。
FIX: 这一条要从「缺失的功能」改写成「现存的坑」，方向是反的：「- **cookie 按 session 复用，不按调用方隔离**。curl_cffi / niquests 适配器按 (代理, 证书校验, 指纹) 缓存 Session，同一组合的请求共用一个 cookie jar，缓存活到进程结束——A 的 `Set-Cookie` 会跟着 B 的请求发出去，链路记录里也看不出来。要隔离就换 proxy / impersonate 组合，或走浏览器适配器（每请求独立 context，DrissionPage 每次清 cookie）。目前没有「每次请求干净开始」这个开关。」

## 2 [HIGH/wrong] 🐳 Docker · 第三条命令（README.md:513）
CLAIM: docker run -d -p 9528:9528 -p 9527:9527 --name ipclick ipclick:latest  # 再带上 Web 管理端
REALITY: 只发布端口起不来管理端，两道门都关着：镜像 CMD 是 `CMD ["ipclick", "run"]`（docker/Dockerfile:124），不带 `-w`；`[WEB].enabled` 默认 false（src/ipclick/configs/default_config.toml:440），而 `serve(web=None)` 不覆盖它（src/ipclick/server.py:88-89，`_start_web` 在 132-134 直接 return）。即便开了，`[WEB].host` 默认 127.0.0.1（default_config.toml:448、src/ipclick/web/server.py:70），容器里只听自己的回环，`-p` 映射照样打不通。实跑 `uv run ipclick config-info` 输出「Web port 9527 ← 浏览器打开这个（未启用，用 run -w 开）」。
FIX: 把这一行换成真能用的形式，并顺手讲清为什么必须 0.0.0.0：
```bash
# 再带上 Web 管理端：容器里必须显式开，而且要听 0.0.0.0——
# 默认只听 127.0.0.1，那是容器自己的回环，-p 映射进不去
docker run -d -p 9528:9528 -p 127.0.0.1:9527:9527 --name ipclick ipclick:latest \
  ipclick run -w --web-lan
```
再补一句坑：管理端是明文 HTTP，端口只绑宿主回环（`127.0.0.1:9527:9527`）最省事；真要对外，先配 `[SECURITY].auth_token`，因为「试一试」能代发任意请求。

## 3 [HIGH/wrong] 🤖 命令行 · 输出契约（README.md:363）
CLAIM: 每个文档都带 `ok` 和 `exit_code`，和进程退出码一致。
REALITY: 只有 `fetch`、`status`、`node probe` 的成功路径和所有 `fail()` 失败路径带 `exit_code`（src/ipclick/cli/output.py:66、src/ipclick/cli/agent.py:283、384-385、719）。成功路径**没有**这个键的有：`trace list`（agent.py:540）、`node list`（agent.py:669-675）、`component list`（agent.py:756-761）、`config show`（agent.py:911）、`config get`（agent.py:938）、`skill show/install/path`（src/ipclick/cli/skill_cmd.py:25-34、56-65、73-76）。实跑确认：`ipclick component list --json` 顶层键为 ['ok','toolchain','components']，`node list --json` 为 ['ok','forward','self_id','load_balancer','count']，`config show -s SERVER --json` 为 ['ok','section','config']，`skill path --json` 为 ['ok','path','exists']——全无 exit_code。README 自己在 351-357 行推荐的六条命令里，四条都在这份名单上。
FIX: 把契约收敛到代码真做到的那一半（Wiki 的 CLI 页就是这么写的）：「每个文档都带 `ok`。`fetch` / `status` / `node probe` 还额外带 `exit_code`，与进程退出码一致；其余命令请读进程退出码——`exit_code` 这个键不一定在，`jq -e .exit_code` 会空手而归。」如果想保留原来的强承诺，那就该改代码（在 `emit()` 里统一补 `exit_code`），而不是让 README 单方面许诺。

## 4 [MEDIUM/wrong] 🚀 快速开始 · 启动服务端（README.md:80-81）
CLAIM: # 同一目录起第二个实例：gRPC 与 Web 两个端口都要岔开
ipclick run --port 9528 --web-port 9531 -w
REALITY: 9528 就是 gRPC 的默认端口（src/ipclick/ports.py:6 `DEFAULT_GRPC_PORT = 9528`、src/ipclick/configs/default_config.toml:147 `port = 9528`），这条命令只岔开了 Web 口，gRPC 口仍与第一个实例撞车，第二个实例会在绑定时失败——正好是这段注释想避免的事。
FIX: 把两个端口都真的挪开，并把「同一目录」真正的麻烦一并说了（配置文件与链路库也按端口分）：
```bash
# 同一目录起第二个实例：gRPC 与 Web 两个端口都要岔开
ipclick run --port 9529 --web-port 9531 -w
```
「配置文件也按端口找：`ipclick init --port 9529` 生成 `ipclick-9529.toml`，`run --port 9529` 会优先读它（src/ipclick/config_loader/loader.py:42-47）。`[TRACE].sqlite_path` 里的 `{port}` 同理——两个实例写同一个库不报任何错，链路会静默混在一起。」

## 5 [MEDIUM/unclear] 🚀 快速开始 · 启动服务端（README.md:71-72）
CLAIM: # 指定端口和地址
ipclick run --host 0.0.0.0 --port 9528
REALITY: gRPC 端默认就是 `[::]`（src/ipclick/server_settings.py:18 `DEFAULT_HOST = "[::]"`、configs/default_config.toml:147，实跑 `ipclick config-info` 打「Server host:  [::]」），已经监听所有网卡；`--host 0.0.0.0` 不是「打开对外」而是把监听**收窄成只 IPv4**。真正默认只听本机的是 Web 端（default_config.toml:448 `host = "127.0.0.1"`）。editable.py:90 的字段提示也是这么解释的：「默认 [::] 监听全部网卡。填 127.0.0.1 就只有本机连得上」。README 全篇没写 gRPC 的默认监听地址，这个例子会让人以为对外必须加 0.0.0.0，而 `--port 9528` 又正好是默认值，整条命令等于什么都没改。
FIX: 把默认值写出来，并把这个例子改成它真正的用途——收窄而不是放开：
```bash
# 换端口。gRPC 默认监听 [::]（所有网卡，v4/v6 都收），一般不用动 --host
ipclick run --port 9529

# 只让本机连（--host 也能指定某张网卡；填 0.0.0.0 是「只收 IPv4」，不是「打开对外」）
ipclick run --host 127.0.0.1
```
并在下面那段端口说明里补一句坑：「两个默认值方向相反：gRPC 默认对外（`[::]`），Web 默认只听 `127.0.0.1`——别按一个记。」

## 6 [MEDIUM/contradiction] 🚀 快速开始 · 吞吐上不去？（README.md:110-111，另见 90-92）
CLAIM: 实测并发 100 时：单进程 196.6 → 331.1 QPS，四进程 → 544.6 QPS；1000 并发的成功率从 25.8%（异步客户端）回到 100%。
REALITY: 仓库里同一组结论用的是另一套数字，四份副本互不相同：src/ipclick/configs/default_config.toml:160「起 4 个进程实测吞吐从 313 QPS 涨到 663 QPS」、src/ipclick/web/editable.py:123「实测 1→4 进程吞吐 313→663 QPS」；成功率那条，editable.py:136 说 **500** 并发掉到 25.8%，而 default_config.toml:180 说 **500** 并发掉到 68.7%，README 又把 25.8% 挂在 **1000** 并发上。同段的「单进程只能用出 1.5 个核」在 default_config.toml:158 是 1.45 个核。读者对不上，也看不出哪份是最近一次压测。
FIX: 认一份为准（配置注释离代码最近，适合当唯一事实来源），README 只引用不重述：「实测四进程比单进程吞吐翻一倍（313 → 663 QPS）；并发上限打开后，此前 500 并发掉到六成的成功率回到 100%——完整压测条件与曲线见 [性能与容量](https://github.com/yuanqimanong/IPClick/wiki/Performance)。」顺带把 editable.py:136 的 25.8% 与 default_config.toml:180 的 68.7% 统一掉，否则界面提示和配置注释还是各说一套。

## 7 [MEDIUM/missing] 🚀 快速开始 · 吞吐上不去？（README.md:94-100）
CLAIM: 要用满多核就起多个工作进程，靠 SO_REUSEPORT 共享同一个端口……processes = 4
REALITY: 多进程只在 Unix 上有效：`resolve_processes()` 在没有 `os.fork` 的平台打一条 warning 后**降级为单进程**（src/ipclick/server_settings.py:127-136），`multiprocess.fork()` 在 Windows 直接抛 ConfigError（src/ipclick/multiprocess.py:25-29），configs/default_config.toml:23-28 把「仅 Unix 可用」列为三个约束之首，另外两条是「Web 管理端只在 0 号进程里起」和「每个进程各有一份适配器与连接池，内存按进程数线性涨」。README 这段是全篇唯一的性能建议，却没写平台门禁——Windows 上照做只会得到一条 warning 和原来的吞吐（这正是 #12 那次修复的由来）。
FIX: 在 toml 片段后补一段坑：「**仅 Unix**：多进程靠 `os.fork`，Windows 上填大于 1 不报错，只打一条 warning 然后按单进程跑（要在 Windows 上吃多核就起多个实例、各占一个端口）。另外两件事顺带记住：Web 管理端只在 0 号进程里起（它有会话和安装任务状态），每个进程各有一份适配器与连接池，内存大致按进程数线性涨。」

## 8 [MEDIUM/missing] 🚀 快速开始 · 什么放哪儿（README.md:147）
CLAIM: `.env` 里只有这 6 项
REALITY: 这 6 项与 `secrets.SECRETS` 逐条对得上（src/ipclick/secrets.py:23-55，实跑 `ipclick -e env` 输出也是这六个），但 `.env` 认的不止 6 个：`load_dotenv()` 把文件里每一行都写进 `os.environ`（src/ipclick/config_loader/dotenv.py:109-128），随后 `ENV_OVERRIDES` 会读 `IPCLICK_HOST` / `IPCLICK_PORT` / `IPCLICK_MAX_WORKERS` / `IPCLICK_MODE` / `IPCLICK_LOG_LEVEL` / `IPCLICK_CLUSTER_SELF_ID`（src/ipclick/config_loader/loader.py:17-24、27-39）。随包生成的 `.env` 模板自己就写着这六个部署参数「同样支持，但那些不是机密，是给容器编排注入的，刻意不预置在这里——**见 README**」（src/ipclick/secrets.py:163-165），而 README 一个字都没提，这条指路是断的。
FIX: 把这句改成「`.env` 里的**机密**只有这 6 项」，再补一句把断掉的指路接上：「另有六个**非机密**的部署参数也能走环境变量或 `.env`：`IPCLICK_HOST` / `IPCLICK_PORT` / `IPCLICK_MAX_WORKERS` / `IPCLICK_MODE` / `IPCLICK_LOG_LEVEL` / `IPCLICK_CLUSTER_SELF_ID`——它们是给容器编排注入的，模板里刻意不预置：`.env` 只放机密，混进普通配置项就会让人忘了它不该进版本库。」若不想在 README 展开，就把 secrets.py:163-165 的「见 README」改成指向 Wiki 的[命令行 · 环境变量]。

## 9 [LOW/wrong] 🤖 命令行 · 开头（README.md:347）
CLAIM: 除了部署用的 `init` / `run` / `health`，还有一组**结构化输出**的命令……全部支持 `-J/--json`。
REALITY: 部署那一组是**四条**：`init`、`run`、`health`、`config-info`（src/ipclick/cli/main.py:67、131、209、230），四条都没有 `--json`——`json_option` 只挂在 agent.py 与 skill_cmd.py 的命令上（src/ipclick/cli/output.py:27-36）。README 自己在 163-170 行反复推荐 `config-info`，这里却把它漏在名单外，读者容易把它算进「支持 --json」那一组。
FIX: 改成「除了部署用的 `init` / `run` / `health` / `config-info`（这四条只给人看，没有 `--json`），还有一组**结构化输出**的命令……」

## 10 [LOW/unclear] 🤖 命令行 · 响应体（README.md:379）
CLAIM: `--json` 时 `body` 默认截断到 64 KiB，并给出 `body_truncated: true`
REALITY: 上限是 `DEFAULT_BODY_LIMIT = 64 * 1024`（src/ipclick/cli/output.py:24），但它量的是**字符数**不是字节：文本按 `decoded[:limit]` 截，提示语写「已截断到 65536 字符（共 N）」（src/ipclick/cli/agent.py:138-144），`--max-body` 的帮助也是「响应体的字符上限；0 = 不限制」（agent.py:165-171）。抓中文页面时 64K 字符约 190 KB 字节，差三倍；二进制则量的是 base64 之后的长度（agent.py:120-131）。
FIX: 改成「`--json` 时 `body` 默认截到 **64K 字符**（不是字节——中文页面按字节算会大出两三倍），并给出 `body_truncated: true`；二进制量的是 base64 之后的长度。」

## 11 [LOW/broken-link] 文档索引表（README.md:14-29）与 🛠️ 开发（README.md:541-560）
CLAIM: 📚 **完整文档在 [Wiki](…)**（下接 14 行索引表）
REALITY: 表里 14 个链接的目标页全部存在，但 Wiki 实际有 16 个内容页：索引漏了 `Recipes`（示例集）与 `Development`（开发与发布），两者都在 Wiki 侧栏里（_Sidebar.md 的「开始」与「参考」两组）。README 的「🛠️ 开发」一节也没有指向 Development 页，于是这两页只能从侧栏偶遇。
FIX: 索引表补两行：「| [示例集](https://github.com/yuanqimanong/IPClick/wiki/Recipes) | 常见任务的可抄片段 |」「| [开发与发布](https://github.com/yuanqimanong/IPClick/wiki/Development) | 本地环境、测试、发版 |」；并在「🛠️ 开发」末尾加一句「完整的开发与发布流程见 [开发与发布](…/Development)」——这一节也就能顺势瘦下来。

## 12 [LOW/unclear] 🖥️ Web 管理端 · 六个页面 表格下方的引注（README.md:247）
CLAIM: > 节点管理并在 `/config?tab=cluster` 里——它本来就是集群配置的一部分。`/nodes` 会自动跳过去。
REALITY: 行为描述是对的（src/ipclick/web/server.py:276-277：`if path == "/nodes": return self._redirect("/config?tab=cluster")`），但「并在」是错字，整句读不通。
FIX: 改成「节点管理**就在** `/config?tab=cluster` 里——它本来就是集群配置的一部分。`/nodes` 会自动跳过去。」
