## 1 [MEDIUM/wrong] 第 230-240 行「把 4xx 当成正常结果」
CLAIM: resp = d.get(url, allowed_status_codes=[200, 404])
…这也会让适配器**不再为这个状态码重试**——省掉三次无意义的等待。
REALITY: 404 本来就不重试，这个例子省不掉任何等待。默认重试状态码集合是 `DEFAULT_RETRY_STATUS_CODES = frozenset({429, 500, 502, 503, 504})`（src/ipclick/adapters/settings.py:10），判定在 `retries_status`：`status in self.retry_codes and status not in self.allowed_status_codes`（src/ipclick/adapters/retry.py:104-108）。也就是说 `allowed_status_codes` 只对 429/5xx 才有「顺带免掉重试」的效果。
FIX: 要么把例子换成 429（如 `allowed_status_codes=[200, 429]`，说明这样就不会等三轮退避），要么保留 404 例子但把那句话改成「对 429/5xx 还会顺带免掉重试；404 本来就不在默认重试集合里」。

## 2 [LOW/wrong] 第 133-141 行「下一个大文件（带断点续传）」
CLAIM: def progress(received: int, total: int) -> None:
    pct = received / total * 100 if total else 0
REALITY: `total` 可能是 **-1**，这个守卫挡不住。回调拿到的是 `expected`，即 `response.content_length`（src/ipclick/resume.py:159、165），而 proto 里明确写着 `int64 content_length = 7;  // -1 表示服务端也不知道总长度`（src/ipclick/dto/proto/task.proto:134）；resume.py 自己也到处用 `expected >= 0` 判有效（resume.py:190-193）。目标站点不给 Content-Length 时，这个示例会打印负百分比和负的总 MB 数。
FIX: 守卫改成 `if total > 0 else`，并在总长未知时只显示已收字节，例如 `pct = received / total * 100 if total > 0 else -1`，再按 `pct < 0` 分支打印「已收 X MB / 总长未知」。

## 3 [LOW/unclear] 第 189-195 行「让请求从别的机器发出去」
CLAIM: d = create_client()          # [GENERAL].mode = "cluster" 时给集群客户端
resp = d.get("https://example.com")
REALITY: 这是全文唯一一个不关客户端的例子。`create_client()` 返回 `ClusterDownloader` 或 `Downloader`（src/ipclick/factory.py:51-66），两者都实现了 `close()` 与 `__enter__/__exit__`（src/ipclick/sdk.py:336-349），会持有 gRPC channel。别处的例子都规规矩矩用了 `with`。
FIX: 改成 `with create_client() as d:`，与本页其余例子保持一致。

## 4 [LOW/unclear] 第 146-155 行「边下边处理，不落盘」
CLAIM: with Downloader() as d:
    with d.stream("https://example.com/data.ndjson") as s:
        …handle(json.loads(line))
REALITY: 这段用了 `json` 和 `Downloader`，但代码块里没有任何 import——`json` 的 import 只出现在上面「抓一个 JS 渲染的页面」那个独立代码块里（Recipes.md:26）。本页开头写的是「按场景组织的**可直接抄的**代码」，而这一段抄下来就是 NameError。
FIX: 补上 `import json` / `from ipclick import Downloader` 两行，或在页首统一声明「以下片段省略 import」。
