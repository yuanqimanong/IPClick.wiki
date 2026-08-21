## 1 [HIGH/wrong] ## 错误处理 → 会抛异常的那段（第 197-202 行）
CLAIM: d.get("file:///etc/passwd")            # URLNotAllowedError：协议不在白名单
REALITY: 客户端根本不做 URL 策略检查。`DownloadTask.__post_init__` 只看前缀：`if not self.url.startswith(("http://", "https://")): raise ValidationError("URL must start with http:// or https://")`（src/ipclick/dto/models.py:148-149）。实测抛的是 `ValidationError`，`isinstance(e, URLNotAllowedError)` 为 False。`URLNotAllowedError` 只在服务端 src/ipclick/utils/url_util.py:107 抛，唯一调用点是 src/ipclick/services/task_service.py:194。照文档写 `except URLNotAllowedError` 接不住这一条。
FIX: 把这一行的异常改成 `ValidationError`（并注明：协议白名单是服务端的事，客户端只拦非 http/https 前缀）；真正想演示 `URLNotAllowedError` 的话，得说明它是服务端 `[SECURITY]` 策略的产物，且当前 SDK 侧收到的并不是它（见下一条）。

## 2 [HIGH/wrong] ## 浏览器渲染 → ### 在页面里执行 JS（第 282-290 行）
CLAIM: script = """\ndocument.querySelector('#login').click();\nawait new Promise(r => setTimeout(r, 1000));\nreturn document.title;\n"""
REALITY: `normalize_js` 只在脚本以 `("function", "async", "(", "=>")` 开头时原样透传；否则含 `return` 就包成**非 async** 箭头函数 `() => { ... }`（src/ipclick/adapters/base.py:41-53），再交给 `page.evaluate`（browser_adapter.py:257-259）。示例既不以这些前缀开头、又在函数体顶层用了 `await`，包完就是 `() => { ... await ... }` —— JS SyntaxError。`raise_if_script_error` 会把它转成 `ValidationError`（base.py:73-81），走到 INVALID_ARGUMENT。这段脚本照抄跑不起来。
FIX: 把示例改成自带 async 前缀的形式，例如 `script = "async () => { document.querySelector('#login').click(); await new Promise(r => setTimeout(r, 1000)); return document.title; }"`；并补一句取舍：函数体写法（`return ...`）会被包成同步箭头函数，要用 `await` 必须自己写成 `async () => {...}` 或 `async function () {...}`。

## 3 [MEDIUM/wrong] ## 流式下载 → ### 断点续传（第 330 行）
CLAIM: `restarts > 0` 说明中途断过并成功续上。
REALITY: 含义正好相反。`restarts` 只在**没能续传、必须从头重下**时才自增：状态码不是 206 时（src/ipclick/resume.py:144-146）、`range_ok` 为假而已下了一部分时（resume.py:177-179）、以及响应体不完整又不支持 Range 时（resume.py:198-200）。真正「断过」的指标是 `attempts > 1`，也就是 `ResumeResult.resumed`（resume.py:41-44）。
FIX: 改成：`attempts > 1` 说明中途断过；`restarts > 0` 说明**没能续上、从头重下过**（服务端没给 206 或不支持 Range），这时之前下的字节全白费。

## 4 [MEDIUM/wrong] ## 指定适配器 → ### 指纹伪装（第 227 行）
CLAIM: 不传就用配置里的默认值。
REALITY: 配置里没有 impersonate 这一项——`grep impersonate src/ipclick/configs/default_config.toml` 无匹配。默认值在两处硬编码：客户端 `DownloadTask.__post_init__` 里 `if self.adapter == IPClickAdapter.CURL_CFFI and not self.impersonate: self.impersonate = "chrome"`（src/ipclick/dto/models.py:179-180），服务端 curl_cffi 适配器再兜一层 `impersonate or DEFAULT_CHROME`（adapters/curl_cffi_adapter.py:39、80）。改配置文件是改不动它的。
FIX: 改成「不传时客户端会自动填 `"chrome"`（curl_cffi 适配器再解析成它当前的 `DEFAULT_CHROME`），没有对应的配置项可调；要点名版本只能按请求传 `impersonate=`」。
