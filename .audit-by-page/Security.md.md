## 1 [HIGH/missing] 第 15-49 行「1. SSRF 防护」整节
CLAIM: 整节只讲了对**请求 URL** 的三道检查（scheme / 元数据 / 内网），并说「**在发出去之前**就被拦掉」
REALITY: 准入只在入口检一次，**重定向目标不复检**。src/ipclick/services/task_service.py:194 `validate_url(request.url, self.url_policy)` 是唯一一次调用（全项目 grep 只有这一处业务调用），之后适配器带着 `allow_redirects=True` 默认值去请求（task_service.py:291-294、curl_cffi_adapter.py:157、niquests_adapter.py:169），各适配器都没有重定向钩子。于是一个公网 URL 302 到 `http://169.254.169.254/` 就绕过了整套策略。
FIX: 在本节末尾加一条明确的坑：「**准入只检你传进来的那个 URL，重定向目标不复检。** 目标站点回 302 指向 `169.254.169.254` 或内网地址时，适配器会跟着跳过去（`allow_redirects` 默认 true）。真正不可信的调用方面前，`block_private_networks = true` 只是必要条件不是充分条件——要么对这类请求显式传 `allow_redirects=False` 自己逐跳校验，要么把服务端放进一个出网受限的网络命名空间/安全组里，让内网地址在网络层就不可达。」

## 2 [HIGH/wrong] 第 246-247 行「生产环境清单」结尾
CLAIM: ```toml\n[CLUSTER.status_page]\nhost = "127.0.0.1"\n```
REALITY: 这个配置节不存在，写进 ipclick.toml 不会有任何效果——src/ipclick/configs/default_config.toml:127-142 说明它在 0.5.0 已整节删除（当时那三个键没有任何一处代码读）。状态页只能在代码里起：src/ipclick/cluster/status_page.py:203 `start(self, port: int, host: str = "127.0.0.1")`，默认就只监听本机。
FIX: 从清单里删掉这两行，改成一句提醒放在清单下方：「集群状态页没有配置节，是库 API（`StatusPageServer(...).start(port)`），默认只监听 `127.0.0.1`——自己起它的时候别把 host 改成 `0.0.0.0`，它会把内网节点地址和拓扑整份吐出来。」

## 3 [MEDIUM/wrong] 第 48-49 行
CLAIM: 「不在白名单里的协议会得到 `ValidationError`，**在发出去之前**就被拦掉。」
REALITY: 抛的是 `URLNotAllowedError`（它继承 `ValidationError`，src/ipclick/exceptions.py:36-37，所以不算全错，但异常名不对）：src/ipclick/utils/url_util.py:105-107。更要紧的是客户端那一侧的表现现在有确定答案：服务端把它映射成 `PERMISSION_DENIED`（src/ipclick/services/errors.py:53），SDK 再还原成 `URLNotAllowedError`（src/ipclick/sdk.py:237-243）——注释写明「不还原的话会被 request() 吞成 status_code == -1，看起来和"目标站点连不上"一模一样」。Troubleshooting.md:94 也已经用 `URLNotAllowedError` 做标题。
FIX: 把异常名改准，并把「拒绝在调用方长什么样」补上：「不在白名单里的协议会得到 `URLNotAllowedError`（`ValidationError` 的子类），在发出去之前就被拦掉。**SSRF 拒绝在客户端是抛异常，不是返回错误响应**：服务端回 `PERMISSION_DENIED`，SDK 还原成 `URLNotAllowedError` 抛出来——`d.get()` 只会把 `TransportError` 吞成 `status_code == -1`，这一类不吞。所以它和"目标站点连不上"能一眼分开：一个要改 `[SECURITY]` 策略，一个要查网络。」

## 4 [MEDIUM/missing] 第 37-41 行 `allowlist` 示例
CLAIM: ```toml\nblock_private_networks = true\nallowlist = ["10.0.0.5", "internal-api.corp"]   # 确实要放行的\n```
REALITY: allowlist 是**URL 主机名的精确字符串匹配**，且优先于所有其他检查：src/ipclick/utils/url_util.py:117-119 `if host.lower() in policy.allowlist: return`（注释：白名单代表明确授权，必须先于元数据和内网地址检查）。不支持 CIDR、不支持通配符——实测 `allowlist=['10.0.0.0/8','*.corp']` 时 `http://10.1.2.3/` 和 `http://sub.corp/` 仍然被拒。也不看解析后的 IP：写 `internal-api.corp` 放行的是这个名字，不是它指向的地址。
FIX: 在示例下面加一句约束：「匹配规则是**主机名精确相等**（小写化后比字符串），不认 CIDR、也不认 `*.corp` 这种通配——`10.0.0.0/8` 只会放行字面量为 `10.0.0.0/8` 的主机，等于什么都没放行，而且不会报错。要放行一个网段就把里面确实要用的地址逐个列出来。另外它比元数据、内网检查**先**判定，所以往 allowlist 里写 `169.254.169.254` 就等于把元数据防护对这个地址关掉了。」

## 5 [MEDIUM/missing] 第 25-45 行 `block_metadata_endpoints` / `block_private_networks` 两小节
CLAIM: 两节只说了「拦截什么」，没写这两个开关打开后对 DNS 解析失败的处理
REALITY: 任一开关打开时，解析不出地址就**直接拒绝**（fail-closed）：src/ipclick/utils/url_util.py:121-127，注释「安全开关开启时不能因 DNS 临时失败而跳过检查」，报错是「无法解析主机 'x'，为避免绕过 SSRF 准入已拒绝请求」。实测 `block_private_networks=true` 下访问一个不存在的域名，得到的就是 `URLNotAllowedError` 而不是普通的连接失败。另外拦的元数据地址是三个具体值：url_util.py:15-21 = `169.254.169.254`、`100.100.100.200`（阿里云）、`fd00:ec2::254`（AWS IPv6）。
FIX: 在这两节后面补一段：「**打开任一开关后，解析不出的域名会被直接拒绝**（报「无法解析主机 …，为避免绕过 SSRF 准入已拒绝请求」），而不是放过去让适配器再试——否则 DNS 抖一下就能绕过准入。副作用是：内网 DNS 不可达时，报错会是 `URLNotAllowedError` 而不是超时，别去查目标站点。元数据名单是三个字面地址（`169.254.169.254`、阿里云 `100.100.100.200`、AWS IPv6 `fd00:ec2::254`），并且 `block_private_networks` 覆盖 link-local，开了它等于连带覆盖这三个。」

## 6 [MEDIUM/missing] 第 202 行「Web 管理端」要点列表
CLAIM: 「- CSRF、`HttpOnly` + `SameSite=Strict`、登录限速」
REALITY: 限速的具体数值本页和 Web-Console.md 都没有：src/ipclick/web/auth.py:18-19 `MAX_FAILED_ATTEMPTS = 5`、`LOCKOUT_WINDOW = 300.0`；auth.py:144-158：300 秒滑动窗口内累计 5 次失败即锁定该来源 300 秒，并且是「从触发阈值的最近一次失败开始算完整锁定期」；auth.py:160-163 登录成功清零。会话 TTL 是 12 小时（auth.py:16 `DEFAULT_SESSION_TTL = 12 * 3600`），凭据比对用 `hmac.compare_digest`（auth.py:52-56）。
FIX: 把数值写出来：「- CSRF、`HttpOnly` + `SameSite=Strict`、会话 12 小时过期；**登录限速是 300 秒窗口内 5 次失败锁 300 秒**（按来源锁，登录成功即清零）。这套数值不可配——能配就意味着能被调成形同虚设。」

## 7 [LOW/missing] 第 63-80 行「2. 鉴权」
CLAIM: 整节只讲了令牌怎么配、留空会告警
REALITY: 令牌比对是常量时间且**刻意不提前退出**：src/ipclick/auth.py:75-85 `token_matches` 用 `hmac.compare_digest` 逐个比完所有有效令牌，注释「不在首个命中处提前退出，使多令牌轮换时的比较路径保持稳定」；Web 端凭据同理（web/auth.py:52-56）。这正是本页「讲取舍」的调子该收录的一条，尤其它和上面「令牌轮换」写数组那节直接相关。
FIX: 在「令牌轮换」小节后加一句：「比对本身是常量时间（`hmac.compare_digest`），而且配了多个令牌时**不会在第一个命中处提前返回**——否则"命中的是数组里第几个"会从耗时里漏出来。所以轮换期并存两三个令牌不会带来时序侧信道，代价只是每次多比几次。」

## 8 [LOW/wrong] 第 175 行
CLAIM: 「`ipclick init` 生成的 `.env` 是 600 权限，并自动追加到 `.gitignore`。」
REALITY: 只在**已有** `.gitignore` 时才追加：src/ipclick/cli/main.py:110-118——`if gitignore.exists()` 才写入 `.env` 一行，否则走 else 分支只往 stderr 打「提示：本目录没有 .gitignore —— 请务必确保 .env 不会被提交」，**不会新建**。600 权限那半句对（main.py:104-108），但只在 POSIX 上有意义。
FIX: 改成：「`ipclick init` 生成的 `.env` 是 600 权限（POSIX），并且**在已有 `.gitignore` 时**把 `.env` 追加进去；目录里没有 `.gitignore` 的话它只打一条提示、不会替你新建——这时得自己确认 `.env` 不会被提交。」
