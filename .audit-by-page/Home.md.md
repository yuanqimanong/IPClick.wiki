## 1 [LOW/unclear] ## 三分钟跑起来（第 24 行）
CLAIM: 控制台会打出 Web 管理端地址与登录信息。
REALITY: 紧邻上一行的 `ipclick init` 已把随机密码写进 .env（src/ipclick/cli/main.py:101-102），.env 会被自动加载（src/ipclick/config_loader/loader.py:53），因此 `run -w` 的横幅只打地址与用户名，密码那行是「（取自环境变量或配置文件，此处不再打印）」（src/ipclick/web/auth.py:46-49、175-188）。读者按「登录信息」预期看到密码会找不到。
FIX: 改成「控制台会打出 Web 管理端地址与用户名；密码就是 `init` 写进 `.env` 的那个（没配密码时才会随机生成并打印）」。
