## 1 [HIGH/wrong] ## 2. 起服务端（第 33-40 行的启动日志示例）
CLAIM: IPClick server started on 127.0.0.1:9528 with 100 workers（及紧接的「**这两条告警是有意的**：明文 + 无鉴权的服务端如果监听在非回环地址…」）
REALITY: 默认根本不是 127.0.0.1，而是监听全部网卡：src/ipclick/server_settings.py:19 `DEFAULT_HOST = "[::]"`，src/ipclick/configs/default_config.toml:147 `host = "[::]"`（`ipclick init` 生成的就是这份模板，src/ipclick/cli/main.py:90+98）。listen_addr 拼成 `[::]:9528`（server_settings.py:85-88），src/ipclick/server.py:319 打的就是这个地址。而且因为默认地址不是回环，src/ipclick/tls.py:111-121 的 warn_if_insecure 会**再多打第三条告警**「服务端监听 [::] 但未启用 TLS，链路为明文——鉴权令牌会被同网段嗅探到」（src/ipclick/server.py:349 调用）。文档把「监听非回环」写成了假设情形，实际就是默认值，且实际是三条告警不是两条。
FIX: 示例日志改成 `IPClick server started on [::]:9528 with 100 workers`，补上第三条 TLS 告警，并把结论改成「默认就监听全部网卡，所以这几条告警在默认部署下都会出现；要只对本机开放请显式设 [SERVER].host = "127.0.0.1"」。（Troubleshooting.md 的「启动就打两条告警」同源，需一并修。）

## 2 [MEDIUM/contradiction] ## 2. 起服务端 → 「带 `-w` 时还会打出 Web 管理端地址与登录信息」（第 42-55 行）
CLAIM: 密码:   N8mSKkdPbpiGzB128At3 / ⚠️ 该密码为本次启动随机生成，重启后失效。
REALITY: 照本页第 1 步先跑过 `ipclick init` 的话，这个示例输出看不到。init 已把随机密码预填进 .env：src/ipclick/cli/main.py:101-102 `env_text = example_env().replace("IPCLICK_WEB_PASSWORD=", f"IPCLICK_WEB_PASSWORD={password}")`；.env 在 load_config 时自动加载（src/ipclick/config_loader/loader.py:53 `load_dotenv()`）；于是 src/ipclick/web/auth.py:46-49 解析出 `generated=False`，announce() 走 else 分支只打「密码:   （取自环境变量或配置文件，此处不再打印）」（src/ipclick/web/auth.py:175-188），既无明文密码也无「重启后失效」那一行。
FIX: 把示例分成两种情形：跑过 `init`（密码在 .env 里，控制台只提示来源）与没跑过 `init` / 清空了密码（随机生成并打印、重启失效）；或直接换成 init 之后真实会看到的那一版。

## 3 [MEDIUM/wrong] ## 1. 生成配置（第 13-14 行）
CLAIM: **绝不能进版本库**（`init` 会自动追加到 `.gitignore`）。
REALITY: 只有当 .gitignore **已存在**时才会追加：src/ipclick/cli/main.py:110-118 —— `if gitignore.exists():` 才读行并 append `.env`；`else:` 分支只往 stderr 打一句「提示：本目录没有 .gitignore —— 请务必确保 .env 不会被提交」，**不会创建 .gitignore**。在干净新目录里照文档理解会以为 .env 已被忽略。
FIX: 改成「若当前目录已有 .gitignore，`init` 会把 `.env` 追加进去；没有 .gitignore 时只会打一句提醒，不会替你创建——这种情况请自己加。」

## 4 [LOW/unclear] ## 1. 生成配置（第 13 行）
CLAIM: **`.env`** —— 机密。600 权限
REALITY: 600 只在 POSIX 上成立。src/ipclick/cli/main.py:104-107：`if os.name == "posix" and env_path.exists(): env_path.chmod(0o600)`，随后的 `os.open(..., 0o600)` 在 Windows 上基本只影响只读位，不产生 Unix 权限位。而同一套文档（Installation.md:138-140）明确宣称支持 Windows。
FIX: 加一句限定：「POSIX 上会设成 600；Windows 上文件权限由 NTFS ACL 决定，`init` 不做额外收紧，请自行确认目录权限。」
