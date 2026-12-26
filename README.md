# v5（私有文档加密发布页）

本仓库为个人私有文档的**纯密文静态发布仓**，由私有源仓库自动构建并强制推送，**请勿在本仓库内手动修改任何文件**。

## 用途说明
- **访问入口**：[`https://rainbowhorse.site/v5/`](https://rainbowhorse.site/v5/)（已开启强制 HTTPS，访问需输入解锁口令）
- **博客隔离**：本仓库作为独立 GitHub Project Pages 运行，与主博客仓库 `mx-go/mx-go.github.io` 完全隔离，主博客执行 `hexo d` 不会覆盖此处内容。
- **隐私保护**：
  - `index.html` 仅包含轻量解锁壳，独立密文文件（`a.*.bin` / `g.*.bin`）均采用 **Gzip + AES-256-GCM（PBKDF2-SHA256 31 万次迭代）** 加密，仓库内不含任何明文内容与口令。
  - 已配置 `robots.txt` 与 `noindex, nofollow`，禁止搜索引擎收录。

## 如何更新或修改口令
请回到**私有源仓库**（`mx-go/review-vault`）按其 README 操作：
- **更新内容**：在私有源仓库本地目录运行 `./deploy.sh`
- **更换口令**：按私有源仓库 README 执行口令轮换命令
- **设备锁定**：在已解锁页面点击右上角 `🔒`，或访问 `https://rainbowhorse.site/v5/?lock=1`
