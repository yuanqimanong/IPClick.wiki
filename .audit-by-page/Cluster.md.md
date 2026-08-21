## 1 [HIGH/wrong] 第 210-221 行「集群状态页」整节的 TOML
CLAIM: ```toml\n[CLUSTER.status_page]\nenabled = false\nport = 9529\nhost = "127.0.0.1"\n```
REALITY: 这个配置节**不存在**，写了完全没有效果。src/ipclick/configs/default_config.toml:127-142 明确写着「这里**刻意没有** [CLUSTER.status_page] 这一节 …… 0.5.0 之前它有 enabled / port / host 三个键，但全项目没有任何一处读它们」。状态页只是库 API：src/ipclick/cluster/status_page.py:203 `def start(self, port: int, host: str = "127.0.0.1") -> bool`，port 是必填位置参数、没有 9529 这个默认值。src/ipclick/cluster/node.py:236-250 的 _KNOWN_KEYS 里也没有 status_page，它只会被丢进 extra。Web-Console.md:454 已改对了（「代码里 StatusPageServer(...).start()，**没有配置节**」），本页还是旧的。
FIX: 把 TOML 块换成代码块，并说清「为什么没有开关」：
```python
from ipclick.cluster import ClusterDownloader
from ipclick.cluster.status_page import StatusPageServer

with ClusterDownloader() as d:
    StatusPageServer(d.snapshot).start(9529)   # 第二个参数是 host，默认只监听 127.0.0.1
```
再补一句取舍：0.5.0 之前确实有 `[CLUSTER.status_page]` 三个键，但没有一处代码读它们——一个开了没反应的开关比没有这个开关更糟，所以整节删掉、只留库 API。`port` 必填（没有默认 9529），`host` 默认 `127.0.0.1`：它会暴露内网节点地址与拓扑。

## 2 [HIGH/wrong] 第 192-208 行「### K8s」示例
CLAIM: `forward = "on"` + `[CLUSTER.discovery] mode = "dns"`（示例里没有任何静态 `nodes`）
REALITY: 这份配置下服务端转发**静默不生效**。src/ipclick/cluster/node.py:176-179：`forwarding_enabled` = `self.forward == "on" and bool(self.nodes)`，而 nodes 只来自静态 `[CLUSTER].nodes`（node.py:195-201），DNS 解析出来的节点不进这里。实测 `ClusterConfig.from_config({'forward':'on','discovery':{'mode':'dns',...}})` → `forwarding_enabled=False`。于是 src/ipclick/server.py:277-280 直接构造普通 `TaskService`，压根不走转发。即使 nodes 非空，转发用的池也是 src/ipclick/cluster/forwarder.py:77 `NodePool(self.cluster, tls=...)`——discovery=None，落到 src/ipclick/cluster/pool.py:35 的 `StaticDiscovery(config.nodes)`，永远不会重解析 DNS。DNS 发现只对客户端（client.py:40-47）和 Web 观测 / 限流分片（server.py:159-166、400-419）生效。
FIX: 把 K8s 示例改成客户端分发形态（这也是它本来该有的样子）：Pod 里的服务端不配 `forward`，`[CLUSTER.discovery]` 写在**调用方**那一侧，由 `ClusterDownloader` 解析 headless Service 直连每个 Pod。并加一句坑：服务端转发只读静态 `[CLUSTER].nodes`，`forward = "on"` 碰上纯 DNS 发现会**静默退化成本地执行**（`forwarding_enabled` 要求 nodes 非空），日志里也不会有「服务端转发已启用」那一行——想在 K8s 里用转发就得把节点列表显式写出来，或者干脆用客户端分发。

## 3 [HIGH/missing] 第 136-141 行「健康检查与故障转移」列表最后一条
CLAIM: 「一次请求最多换 `max_failover` 个节点」
REALITY: 只有**读方法**才会换节点。src/ipclick/cluster/forwarder.py:42 `_FAILOVER_SAFE_METHODS = frozenset({"GET", "HEAD", "OPTIONS"})`；forwarder.py:128-134：非幂等请求（POST/PUT/PATCH/DELETE）遇到节点故障时直接把下游状态透传给调用方并返回错误响应，日志是「为避免重复执行，不再换节点或本地兜底」。也就是说 `max_failover` 对 POST 完全不起作用。
FIX: 把这条改成两句：「一次请求最多换 `max_failover` 个节点（`max_failover = 2` 意味着最多试 3 台，forwarder.py 里是 `max_failover + 1` 次尝试）。**但只有 `GET` / `HEAD` / `OPTIONS` 会换。** POST/PUT/PATCH/DELETE 在结果未知时既不换节点也不本地兜底，直接把错误返回给调用方——下游可能已经执行完了只是回复没赶上，重投一次就是重复下单。要让写请求也有冗余，得由调用方自己判断幂等性后重试。」

## 4 [MEDIUM/missing] 第 112-126 行「## 节点发现」
CLAIM: 「DNS 模式下扩缩容不用改配置，也不用重启——新 Pod 起来，下一轮解析就带上了。」
REALITY: 只有客户端分发形态成立。src/ipclick/cluster/client.py:40-47 显式把 discovery 传给 NodePool，所以 `ClusterDownloader` 会定期重解析；而服务端转发用的池在 src/ipclick/cluster/forwarder.py:77 创建时不传 discovery，src/ipclick/cluster/pool.py:35 回退成 `StaticDiscovery(config.nodes)`。src/ipclick/cluster/pool.py:152-155（`replace`）也印证了这个分工：「节点来自 DNS 发现，本次只更新策略与阈值，不改节点列表」。
FIX: 在两种模式的说明后面加一行边界：「**`dns` 只对客户端分发生效。** 服务端转发的节点池是从静态 `nodes` 建的，不会重解析域名——DNS 发现在服务端只用于 Web 管理端的节点观测和限流分片。」顺便说明 DNS 模式下节点 id 是解析出来的 `host:port`（discovery.py:108），不是你能自己命名的。

## 5 [MEDIUM/wrong] 第 43-44 行「四条性质」第 3 条
CLAIM: 「**入口自己也干活**（只要它在 `nodes` 里）。子节点全挂时入口会自己兜底，而不是让请求失败。」
REALITY: 只对读方法成立。src/ipclick/cluster/forwarder.py:128-134：非幂等请求碰上节点故障时走 `propagate_rpc_error` + 返回错误响应，不进入 forwarder.py:152-154 的本地兜底分支。另外 forwarder.py:145-150：入口自己不在 nodes 里（self_id 没识别出来）时，转发全失败会直接 `UNAVAILABLE`，也没有兜底。
FIX: 改成：「**入口自己也干活**（只要它在 `nodes` 里，且 `self_id` 识别成功）。子节点全挂时入口会自己兜底——但仅限 `GET` / `HEAD` / `OPTIONS`，写请求宁可报错也不重投，见[故障转移](#健康检查与故障转移)。」

## 6 [MEDIUM/wrong] 第 143-145 行「什么才算"节点故障"」
CLAIM: 「只有 gRPC 的 `UNAVAILABLE`（连接压根没建起来）会把节点标记为不健康。`DEADLINE_EXCEEDED`、`INVALID_ARGUMENT` 这些**不会**」
REALITY: 把「摘除」和「换节点」混成一件事了。src/ipclick/cluster/forwarder.py:421-424 `should_mark_unhealthy` 确实只认 `UNAVAILABLE`（这半句对）；但 forwarder.py:44-52 `_NODE_FAULT_CODES` = {UNAVAILABLE, DEADLINE_EXCEEDED, RESOURCE_EXHAUSTED, INTERNAL, UNKNOWN}，这五个都会触发**换节点重试**（forwarder.py:125-136）。`INVALID_ARGUMENT` 不在里面，属于 forwarder.py:137-139 那条路：原样透传给调用方，既不换节点也不摘除。
FIX: 拆成两层写：「**摘除**（标记不健康、后续不再派活）只由 `UNAVAILABLE` 触发——连接压根没建起来。**换节点重试**的范围宽一些：`UNAVAILABLE`、`DEADLINE_EXCEEDED`、`RESOURCE_EXHAUSTED`、`INTERNAL`、`UNKNOWN` 都会换一台再试（受方法白名单约束）。`INVALID_ARGUMENT`、`PERMISSION_DENIED` 这类**原样透传给调用方**——参数写错、URL 被策略拒了，换台机器结果一样。这么分的理由：抓一个慢站点会把每台都打到 `DEADLINE_EXCEEDED`，如果超时也算摘除，一个慢站点就能把整个集群摘空。」

## 7 [MEDIUM/unclear] 第 139 行
CLAIM: 「**连续** `failure_threshold` 次失败才摘除 …… 用连续计数而不是单次判定，是为了避免一次网络抖动就让流量反复横跳」
REALITY: 这个迟滞只管**探活**这条路。src/ipclick/cluster/node.py:118-137 `record_probe` 才走阈值；真实流量失败走的是 `mark_unhealthy`，**一次就摘**：src/ipclick/cluster/client.py:130-137（客户端分发下任何 `TransportError` 立刻 `mark_unhealthy`），src/ipclick/cluster/forwarder.py:125-127（转发下 `UNAVAILABLE` 立刻 `mark_unhealthy`）。node.py:146-152 的 `mark_unhealthy` 直接置状态，不看计数。
FIX: 加一句边界：「注意这个迟滞只作用于后台探活。**真实请求失败是一次就摘**——客户端分发下任何传输错误、服务端转发下 `UNAVAILABLE`，都会立刻把那台标记为不健康，然后靠 `recovery_threshold` 次连续探活成功再加回。取舍是：探活是旁路，抖一下无所谓；真实请求失败说明这条路当下真的不通，让下一个请求继续踩上去没有意义。」

## 8 [MEDIUM/wrong] 第 78-85 行「节点身份（`self_id`）」的解析顺序
CLAIM: 「解析顺序：1. `[CLUSTER].self_id`  2. 环境变量 `IPCLICK_CLUSTER_SELF_ID` …… 3. 按 `[SERVER]` 的监听端口 + 本机地址自动识别」
REALITY: 1 和 2 的优先级写反了：环境变量**覆盖**配置文件。src/ipclick/config_loader/loader.py:23 把 `IPCLICK_CLUSTER_SELF_ID` 映射到 `("CLUSTER", "self_id")`，loader.py:29-39 的 `_apply_env_overrides` 直接 `config.setdefault(section, {})[key] = value` 写覆盖。实测：文件里 `self_id = "from-file"`、环境变量 `=from-env`，加载结果是 `from-env`。src/ipclick/secrets.py:159 写的全局优先级也是「命令行 > 真实环境变量 > .env > 配置文件 > 默认值」。
FIX: 把 1、2 互换，并点明这正是「多台机器共用一份配置」能成立的原因：「1. 环境变量 `IPCLICK_CLUSTER_SELF_ID` ← 多台共用一份配置时用这个，它会**盖掉**文件里的值；2. `[CLUSTER].self_id`；3. 按 `[SERVER]` 的监听端口 + 本机地址自动识别（forwarder.py 的 `resolve_self_id`）。」

## 9 [MEDIUM/missing] 第 84-85 行
CLAIM: 「识别不出来会打警告，且**本节点只转发不执行任务**——这是安全的降级 …… 但会白白浪费一台机器的算力」
REALITY: 后果比「浪费算力」重：src/ipclick/cluster/forwarder.py:145-150，`self.cluster.node_by_id(self.self_id) is None` 时转发全部失败后不再本地兜底，直接给调用方 `UNAVAILABLE` + 「入口节点未加入执行池」。也就是说这台机器同时失去了「兜底」能力。另外 forwarder.py:360-364：显式写了 `self_id` 但它不在 nodes 里，也只是打一条 warning，本节点同样不参与轮询。
FIX: 补上第二个后果：「除了浪费一台机器的算力，它还丢掉了兜底能力——子节点全挂时入口不会自己执行，而是直接返回 `UNAVAILABLE`（错误里会写「入口节点未加入执行池」）。另外 `self_id` 写了但不在 `nodes` 里也是同一个下场，只有一条 warning，别忽略。」

## 10 [MEDIUM/unclear] 第 89-93 行「集群鉴权」的公式，以及第 187 行的部署示例
CLAIM: 「token = HMAC-SHA256(secret, "ipclick-node:" + node_id)」；示例里 `Downloader(host="10.0.0.1", port=9528, token="<n1 的派生令牌>")`
REALITY: 公式漏了后半截，照它算不出真正的令牌。src/ipclick/cluster/tokens.py:18-24：`base64.urlsafe_b64encode(mac.digest()[:24]).decode().rstrip("=")`——取前 24 字节再 base64url、去掉补齐符，结果是 32 个字符（实测 `derive_token('s3cret','n1')` = `aYkO158AlBvkrE3tj7cSMExnA71dptV9`）。而且全项目没有任何 CLI 能打印它（`derive_token` 只在 tokens.py 内部和 probe/forwarder/client 里被调用），所以「<n1 的派生令牌>」这个占位符读者填不出来。
FIX: 把公式补全，并给一条能直接跑的命令：
```
token = base64url(HMAC-SHA256(secret, "ipclick-node:" + node_id)[:24])   # 去掉 = 补齐，32 个字符
```
```bash
python -c "from ipclick.cluster.tokens import derive_token; print(derive_token('<secret>','n1'))"
```
再点一句：多数情况下你不需要手算——`ClusterDownloader` 会自己为每个节点派生（client.py:87）；只有用普通 `Downloader` 直连某台转发入口时才要手动填这一串。

## 11 [MEDIUM/missing] 第 54-70 行「## 配置」的 `[CLUSTER]` 清单
CLAIM: 清单里列了 forward / self_id / forward_timeout / load_balancer / 阈值 / probe / max_failover / nodes，没有 `allow_remote_install`
REALITY: `[CLUSTER].allow_remote_install` 是这一节里唯一的授权类开关，默认 false：src/ipclick/configs/default_config.toml:88-94，src/ipclick/services/components.py:49-52（`enabled` 读的就是它）、components.py:26-30（关着时 `Component` RPC 直接 `PERMISSION_DENIED`，提示「它等于"能调本节点的人可以在本机跑 pip"，所以默认是关的」）。它决定了主控能不能替子节点装/卸可选组件、下浏览器本体。
FIX: 在 `[CLUSTER]` 清单里加上 `allow_remote_install = false   # 允许主控远程装/卸本机的可选组件`，并在正文补一小段取舍：集群里逐台 SSH 上去装适配器很烦，子节点上打开这一项就能由主控代劳；代价是「能调本节点 gRPC 的人可以在本机跑 pip」（包名走白名单常量，只有 IPClick 自己声明的那五个 extras），所以默认关、且必须由那台机器的主人自己按下。关着时子节点会回 `PERMISSION_DENIED` 并说明该改哪一项。

## 12 [MEDIUM/missing] 第 8-20 行「客户端分发」与第 136-141 行「故障转移」
CLAIM: 「✅ 故障转移在客户端做，最快」；故障转移一节只提了 `max_failover`
REALITY: 客户端分发的两个粒度限制没写：src/ipclick/cluster/client.py:167-173 `batch()`——「将一批任务固定派发到同一健康节点」，整批走一次 `_with_failover`，中途换节点会把整批重发；client.py:163-165 `stream()`——「流开始后的中断不会跨节点续传」，只有**建流**这一步受故障转移保护。
FIX: 在客户端分发那节的限制里补两条：「❌ 批量是**整批打给同一台**——`batch()` 一次挑一个节点，故障转移的粒度是整批而不是单个任务，所以别用一个巨型批次去追求分散；❌ 流式只有**建流**会转移——流开始后断掉不会跨节点续传，要断点续传用 `ipclick.resume.download_to_file`。」

## 13 [LOW/wrong] 第 289 行 `UNIMPLEMENTED` 那一行
CLAIM: 「`UNIMPLEMENTED` | **鉴权是通的**，只是对端还是 0.3（那个版本没有 Ping）」
REALITY: 代码给出的版本界限是 0.4：src/ipclick/cluster/probe.py:180「连得上、鉴权也通过，但对方版本低于 0.4（没有 Ping 接口），拿不到它的详细信息」。Web-Console.md:346-347 已经改成不点版本号的写法。
FIX: 改成「只是对端版本低于 0.4（那之前没有 `Ping`）」，与页面里实际弹出的那句话对齐；或者干脆照 Web-Console 的写法只说「对方不认识这个方法」，免得版本号将来又漂。
