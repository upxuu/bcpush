# BlogsClub 主动推送 for Astro

一个工作流文件，把 Astro 博客的新文章和说说自动推送到 [BlogsClub](https://www.blogsclub.org/)。

> 非官方插件，与 BlogsClub 无隶属关系。

## 特性

- **单文件**：配置在文件顶部，复制到 `.github/workflows/` 就能用，不需要额外的脚本或依赖
- **零依赖**：不装任何 npm 包也能跑；如果仓库里装了 `github-slugger`，slug 与 Astro 生成的路由完全一致
- **只推新增**：基于 `git diff --diff-filter=A`，只有新文件会推送，修改旧文章不会重复推
- **支持任意内容集合**：文章、说说、笔记……每个集合一条 glob + 一个 URL 模板
- **批量 / 配额 / 重试**：每批最多 10 篇，单日上限可配，失败自动重试
- **可演练、可补推**：手动触发时支持 dry run 和「补推最近 N 篇」

## 快速开始

1. 把 `blogsclub-push.yml` 复制到你的博客仓库的 `.github/workflows/` 下
2. 打开仓库 **Settings → Secrets and variables → Actions**，添加两个 Secret：
   - `BLOGSCLUB_PUSH_ID`
   - `BLOGSCLUB_PUSH_KEY`
3. 修改文件顶部的配置块（站点地址、内容目录、URL 模板）
4. 提交后，往 `main` 推新文章或说说，工作流会自动推送

## 配置

配置都在文件顶部的 `env:` 块里，每一项都有注释。

| 变量 | 默认 | 说明 |
|---|---|---|
| `BLOGSCLUB_SITE` | - | 博客首页地址，不要带结尾斜杠 |
| `BLOGSCLUB_TIMEZONE` | `+08:00` | frontmatter 里没写时区的时间，按这个时区解释 |
| `BLOGSCLUB_BATCH_SIZE` | `10` | 单次请求最多几篇（接口上限 10） |
| `BLOGSCLUB_DAILY_QUOTA` | `50` | 一天最多推几篇（接口配额 50） |
| `BLOGSCLUB_COLLECTIONS` | - | 要推送的内容集合，JSON 数组，字段见下表 |

`BLOGSCLUB_COLLECTIONS` 每一项可用的键：

| 键 | 默认 | 说明 |
|---|---|---|
| `path` | - | 内容目录 glob，如 `src/content/posts/**/*.md` |
| `urlPath` | `/{slug}/` | 文章链接模板，`{slug}` 会替换成 slug，也支持 `{collection}` |
| `name` | - | 集合名，用于日志 |
| `titleField` | `title` | frontmatter 标题字段 |
| `descriptionField` | `description` | frontmatter 摘要字段 |
| `dateFields` | `["published","date"]` | 时间字段，按顺序取第一个有值的 |
| `slugStrategy` | `frontmatter` | 见下节 |
| `slugField` | `slug` | `slugStrategy` 为 `frontmatter` 时读取的字段 |
| `titlePrefix` | 空 | 标题前缀，如 `「说说」` |
| `titleFallback` | `无标题文章` | 没有标题时：`body` 取正文开头，或直接写兜底标题 |
| `descriptionFallback` | `body` | 没有摘要时：`body` 取正文开头 |

## slug 策略

Astro 内容集合的路由名由文件名经 `github-slugger` 转换而来（空格变连字符、字母转小写、去掉特殊符号等），推送的链接必须用同一套规则。

| 策略 | 行为 | 适用 |
|---|---|---|
| `frontmatter`（默认） | 优先用 frontmatter 的 `slug`，没有就按 Astro 规则处理文件名 | 大多数 Astro 博客 |
| `astro` | 始终按 Astro 规则处理文件名 | 确认不用 frontmatter slug 时 |
| `filename` | 文件名原样，不做任何转换 | 文件名本身就是合法 slug 时 |

> 例：文件名 `2026-06-06-hello world.md`，Astro 生成的路由是 `/2026-06-06-hello-world/`。用 `filename` 策略会得到带 `%20` 的链接，访问会 404。

## 手动运行

Actions 页面 → **BlogsClub 推送** → **Run workflow**：

- **backfill**：补推最近 N 篇（`0` 表示只推本次新增）
- **dry_run**：只打印请求体，不真正发送

## 工作原理

- 从 `git diff --name-only --diff-filter=A <before> <head>` 找出本次新增的内容文件
- 读取 frontmatter，拼接标题、链接、摘要和发布时间（不带时区的时间按 `BLOGSCLUB_TIMEZONE` 解释）
- 按 BlogsClub openPush 的 **BC-PUSH-V2** 规范签名：

  ```
  signature = HMAC-SHA256(PushKey, "BC-PUSH-V2\n{PushID}\n{时间戳}\n{Nonce}\n{POST 或 GET}\n{SHA256(请求体)}")
  Authorization: Bearer {PushID}.{时间戳}.{Nonce}.{signature}
  ```

- `POST https://www.blogsclub.org/openPush`，请求体 `{"articles":[{title, link, description, date}]}`，每批最多 10 篇
- 5xx 和网络错误最多重试 3 次，4xx（除 429）不重试
- 发布时间晚于当前时间的文章会跳过

## 常见问题

- **会不会重复推送？** 同一次运行里同链接只推一次；但重跑同一个工作流或再次手动补推会重复发送，接口是否去重以 BlogsClub 为准。
- **仓库没装依赖会怎样？** 不影响。脚本内置了近似实现；装了 `github-slugger` 时与 Astro 完全一致。
- **改了旧文章会推吗？** 不会，只推新增文件。
- **推送失败怎么看？** 看 Actions 日志，每批的返回都会打印。签名或参数错误（4xx）需要检查 `BLOGSCLUB_PUSH_ID` / `BLOGSCLUB_PUSH_KEY`。
- **时区怎么处理？** frontmatter 里的 `2026-12-13 16:44:32` 会当作 `+08:00` 的时间，发送为 `2026-12-13T16:44:32+08:00`。

## 文件

- `blogsclub-push.yml`：工作流模板，复制到博客仓库的 `.github/workflows/`

## 许可

未指定，使用前请自行确认。开源分发建议补充 MIT 等许可证。
