## 1 [HIGH/wrong] ## 部署那一组 → ### `init` 比 `-e` 重定向多做的事（第 53-56 行）
CLAIM: ipclick init -p 8001 && ipclick init -p 8002    # 产出 ipclick-8001.toml / ipclick-8002.toml
REALITY: `init` 的存在性检查把 `.env` 也算进去：`existing = [p for p in (toml_path, env_path) if p.exists()]`，非空且没有 `--force` 就 `raise click.Abort()`（src/ipclick/cli/main.py:80-88）。第一次 init 已经生成了 `.env`，所以第二条命令必然中止。实测：第一条 rc=0，第二条打印「已存在，跳过: .env / 要覆盖请加 --force」后 Aborted，rc=1，目录里只有 `ipclick-8001.toml`，`ipclick-8002.toml` 没生成。加 `-f` 又会连带重写 `.env`（重新随机 Web 密码）。
FIX: 换成能真跑的写法，例如 `ipclick init -p 8001`（第一次连 .env 一起生成）+ `ipclick -e toml > ipclick-8002.toml` 再手改端口；或者说清这个坑：第二个实例请用 `-d` 换目录，或先备份 `.env` 再 `init -p 8002 -f`。顺带值得说明 `-p` 只改 `[SERVER].port`（main.py:91-97），`.env` 是共用的。

## 2 [HIGH/missing] ## `--json` 契约与退出码 → 退出码表（第 154-160 行）
CLAIM: | `0` | 成功 | `1` | 失败 | `3` | 连不上服务端 | `4` | 鉴权失败 | `5` | 参数或配置被拒 |
REALITY: `Exit` 枚举里还有 `USAGE = 2`（src/ipclick/cli/output.py:13-21），而且 `fetch` 会真的返回它：适配器名拼错走 `fail(str(e), Exit.USAGE, ...)`（cli/agent.py:214-217），`-X` 方法非法、`-H`/`--cookie`/`--param` 格式不对、`--json-body` 不是合法 JSON 都走 `click.UsageError`（agent.py:210、97、228），Click 同样以 2 退出。实测 `ipclick fetch https://example.com -a curlcffi -J` 输出 `"exit_code": 2`，进程 rc=2。这一节明确是给程序 / AI 的机器契约，缺一档等于让调用方碰到最常见的手误时无从分类。
FIX: 表里补一行 `| 2 | 用法错误（适配器名 / HTTP 方法 / 头部格式 / --json-body 不合法，Click 的 UsageError 也是这个码） |`，并说明 2 与 5 的分界：2 = 命令行本身写错，5 = 参数合法但被配置或校验拒掉（`Exit.REJECTED`）。

## 3 [MEDIUM/wrong] 开头分组说明（第 3-9 行）
CLAIM: 按**阶段**分三组——这也是 `ipclick --help` 里的分法
REALITY: 根命令是朴素的 `@click.group(invoke_without_command=True)`（src/ipclick/cli/main.py:46），没有自定义 group class 或 help 分组。实跑 `python -m ipclick --help`，Commands 一栏是按字母排的平铺列表：component / config / config-info / fetch / health / init / node / run / skill / status / trace。没有任何「部署 / 调用 / 接入」的分组。（「11 个顶层命令、共 19 条」这两个数字是对的：6 个叶子命令 + trace 2 + node 2 + component 4 + config 2 + skill 3 = 19。）
FIX: 删掉「这也是 `ipclick --help` 里的分法」，改成「`--help` 只按字母平铺列出，下面这个三段分法是本文为了讲清用途加的」。或者反过来给 group 加上 help 分组，让文档成立。

## 4 [MEDIUM/wrong] ## 全部命令 → `status` 那一行（第 24 行）
CLAIM: | 调用 | `status` | 服务端在不在 + 这台机器能干什么 | `--probe-nodes`、`-c`、`--host`、`-p`、`--token`、`--timeout`、`-J` |
REALITY: `--token` 是 `server_options` 装饰器带进来的（src/ipclick/cli/agent.py:35-40），但 `status` 函数体第一件事就是把它丢掉：`_ = token`（agent.py:353）。健康检查本身免鉴权（`check_health`，agent.py:372），`--probe-nodes` 用的是集群共享密钥派生的令牌（`cluster_secret(...)`，agent.py:649-654），两条路径都不看 `--token`。给它传值不会报错，也不会有任何效果。
FIX: 从 `status` 的关键选项里去掉 `--token`，或者标注「选项存在但当前不生效：健康检查免鉴权，节点探测用 `[CLUSTER].secret` 派生令牌」——后者更符合本文风格。

## 5 [LOW/missing] ## 环境变量（第 168-174 行）
CLAIM: 机密只从 `.env` 或环境走，不进 `ipclick.toml`：IPCLICK_AUTH_TOKEN / IPCLICK_WEB_USER / IPCLICK_WEB_PASSWORD / IPCLICK_CLUSTER_SECRET
REALITY: `SECRETS` 一共六项，漏了 `IPCLICK_PROXY_AUTH_KEY`（[PROXY].auth_key）和 `IPCLICK_PROXY_AUTH_PASSWORD`（[PROXY].auth_password）——src/ipclick/secrets.py:41-42。这两项也是 `ipclick -e env` 模板会生成、`config-info` 会审计来源的机密（secrets.py:149-172、cli/main.py:263-267），SDK-Usage.md:248 也在推荐用它们。
FIX: 把这两个补进列表；顺带可以提一句非机密的部署参数（IPCLICK_HOST / PORT / MAX_WORKERS / MODE / LOG_LEVEL / CLUSTER_SELF_ID，config_loader/loader.py:17-24）也走环境变量，但刻意不预置在 `.env` 模板里。

## 6 [LOW/unclear] ## `fetch` 的选项分四组（第 90 行）
CLAIM: `fetch` 走的是和 SDK 完全相同的路径——SSRF 准入、按 host 限流、开了转发时的分发都在。
REALITY: `fetch` 永远直接构造 `Downloader(config_path=..., host=..., port=..., token=...)`（src/ipclick/cli/agent.py:233-238），不走 `create_client()`，所以 `[GENERAL].mode = "cluster"` + `forward = "off"`（客户端分发）那条路它完全不走——那需要 `ClusterDownloader`（factory.py:57-64）。服务端转发（`forward = "on"`）当然还在，因为那是收到请求的节点自己做的事。
FIX: 精确一点：「`fetch` 用的是单机客户端 `Downloader`，服务端侧的 SSRF 准入、按 host 限流、`forward = "on"` 的转发都照常生效；但它不读 `[GENERAL].mode`，所以集群的**客户端分发**模式用不上——要那个得用 SDK 的 `create_client()`。」
