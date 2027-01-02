# 微博数据 API · 微博数据采集接口（Weibo API）：微博搜索、评论、转发、热搜榜、用户

简体中文 | [English](README.en.md)

用代码或 AI 取微博的公开数据：按关键词或时间段搜微博，导出评论和转发，取热搜榜、话题阅读量和任意用户的微博。19 个接口，一把 [DataXAPI](https://dataxapi.com/zh/?ref=gh-weibo-api) Key 都能调，按次付费，$0.002 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：注册送 $0.10 试用，在这里最多 50 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-weibo-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-weibo-api) · [一条命令接进 AI](#让-ai-直接用一条命令接好)。最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 能用来做什么

| 想做的事 | 用哪个接口 | 价格 | 教程 |
|---|---|---|---|
| 按关键词搜微博 | [`weibo.posts.search`](https://dataxapi.com/zh/apis/weibo/posts/search/?ref=gh-weibo-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/weibo-api-python.md) |
| 搜某一段时间里的微博 | [`weibo.posts.timerange.search`](https://dataxapi.com/zh/apis/weibo/posts/timerange/search/?ref=gh-weibo-api) | $0.03 一次 |  |
| 导出一条微博的评论，带 IP 属地 | [`weibo.posts.comments.list`](https://dataxapi.com/zh/apis/weibo/posts/comments/list/?ref=gh-weibo-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/export-weibo-comments.md) |
| 取微博热搜榜 | [`weibo.trends.list`](https://dataxapi.com/zh/apis/weibo/trends/list/?ref=gh-weibo-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/hot-lists-to-one-table.md) |
| 查一个话题的阅读量和讨论量 | [`weibo.topics.search`](https://dataxapi.com/zh/apis/weibo/topics/search/?ref=gh-weibo-api) | $0.002 一次 |  |
| 取一个用户发过的微博 | [`weibo.users.posts.list`](https://dataxapi.com/zh/apis/weibo/users/posts/list/?ref=gh-weibo-api) | $0.002 一次 |  |
| 看一条微博被谁转发 | [`weibo.posts.reposts.list`](https://dataxapi.com/zh/apis/weibo/posts/reposts/list/?ref=gh-weibo-api) | $0.002 一次 |  |

## 让 AI 直接用：一条命令接好

WorkBuddy、Claude Code、Codex、Cursor 都能这样接。[先注册](https://dataxapi.com/zh/signin/?button=gh-weibo-api)（免费试用，不用绑卡），电脑装好 Node.js 20 以上，把要接的客户端打开过一次再退出，然后在终端运行：

```bash
npx -y dataxapi@latest connect
```

核对浏览器里的验证码，点同意就接好了，不用复制 Key。它先备份原来的配置，只加 DataXAPI 这一项；想撤销，末尾加 `--undo`。重开客户端，直接说：

> 看看现在微博热搜第一条在说什么，取 50 条相关微博，总结大家的看法

查接口和价格免费，可以让它先报价再取。别的客户端看[手动配置](#接进-aimcp)。

## 不写代码：网页上先免费导出

打开网页，贴一条链接就能导出，存成 CSV。**不用注册**，免费，每天次数有限：

- [微博评论导出](https://dataxapi.com/zh/tools/weibo-comment-export/?ref=gh-weibo-api)：前 100 条

边看边导，装[浏览器插件](https://dataxapi.com/zh/tools/browser-extension/?ref=gh-weibo-api)：在网页上点一下，评论、作品和搜索结果存成 Excel，超出免费的部分按次付费。

## 快速开始

1. [注册拿 Key](https://dataxapi.com/zh/signin/?button=gh-weibo-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
# 微博实时搜索：$0.002 一次
curl -G "https://api.dataxapi.com/v1/weibo/posts/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=新能源汽车'
```

用 Python 是这样：

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.weibo.posts.search(query="新能源汽车")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 新能源汽车` |

## 真实返回长什么样

2026-12-25 真跑的一次微博热搜榜（`weibo.trends.list`），返回 50 条，花了 $0.002。其中几条：

| 名次 | 内容 | 热度 |
|---:|---|---:|
| 5 | 和父母同住免费的才是最贵的 | 91,635 |
| 17 | 后会友期大结局提前 | 41,361 |
| 18 | 谷爱凌冬天爬长城 | 40,259 |
| 20 | 央视起底社保挂靠代缴 | 38,506 |
| 29 | 现在就出发 | 27,823 |

每条带的字段：`name`、`rank`、`heat`。

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 全部 19 个接口

| 类别 | 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|---|
| 内容 | [微博实时搜索](https://dataxapi.com/zh/apis/weibo/posts/search/?ref=gh-weibo-api) | 按搜索词取一页微博，新发的在前：正文（长微博在这里是截短的）、作者和粉丝数、点赞、评论、转发数、视频播放数、图片、话题。 | $0.002 一次 | `weibo.posts.search` |
| 内容 | [微博按时间搜索](https://dataxapi.com/zh/apis/weibo/posts/timerange/search/?ref=gh-weibo-api) | 按关键词和起止时间搜微博，可以查 2018 年以来的某段时间：正文（长微博给全文）、作者、发布时间、点赞、评论、转发数、图片、话题。可以按时间或热度排。 | $0.03 一次 | `weibo.posts.timerange.search` |
| 内容 | [微博评论](https://dataxapi.com/zh/apis/weibo/posts/comments/list/?ref=gh-weibo-api) | 按微博编号取一页评论：正文、评论者、点赞数、回复数、发布时间、IP 属地。 | $0.002 一次 | `weibo.posts.comments.list` |
| 内容 | [微博转发列表](https://dataxapi.com/zh/apis/weibo/posts/reposts/list/?ref=gh-weibo-api) | 按微博编号或链接取一页转发，新的在前：谁转的、转发时说了什么、转发时间和 IP 属地，转发者的粉丝数和是否认证，这条转发自己的转、评、赞数，以及它是从哪条转发再转出来的（可以用来画传播路径）。 | $0.002 一次 | `weibo.posts.reposts.list` |
| 内容 | [微博详情](https://dataxapi.com/zh/apis/weibo/posts/get/?ref=gh-weibo-api) | 按微博编号取一条微博：全文（长微博也是全文）、作者、点赞、评论、转发、阅读数（视频微博是播放数）、图片、话题、IP 属地。 | $0.002 一次 | `weibo.posts.get` |
| 内容 | [微博视频转文字（文案提取、逐字稿）](https://dataxapi.com/zh/apis/weibo/posts/transcript/get/?ref=gh-weibo-api) | 给一条带视频的微博的链接、分享文字或编号，返回视频里说的话：全文、每一句的起止时间和现成的 SRT 字幕，连同正文、作者和时长；可以区分说话人。每次收费，识别语音的另按视频分钟数收。5 分钟以内的视频直接返回文字；超过 5 分钟、2 小时以内的先回一个凭证（job），过一会儿带着它再调这个接口取文字，按实际分钟数收，只在取到文字时收。 | $0.002 一次，另按视频每分钟 $0.0038 | `weibo.posts.transcript.get` |
| 内容 | [微博点赞用户](https://dataxapi.com/zh/apis/weibo/posts/likers/list/?ref=gh-weibo-api) | 按微博编号取最近给这条微博点赞的账号，一次约 50 个：昵称、简介、头像、是否认证和认证类型、粉丝数、关注数、微博数，资料里填的性别和地区。 | $0.002 一次 | `weibo.posts.likers.list` |
| 内容 | [微博视频和图片下载地址](https://dataxapi.com/zh/apis/weibo/posts/media/get/?ref=gh-weibo-api) | 给一条微博的编号、链接或分享文字，返回视频的各档清晰度（到 4K 的有几档给几档，带宽高、码率、大小、是否带水印和过期时间）、封面，或者每张图片的最大尺寸地址；只对视频微博和图片微博，纯文字的按没有文件返回。地址不用带请求头，过期了再调一次即可。 | $0.002 一次 | `weibo.posts.media.get` |
| 热榜和趋势 | [微博热搜榜](https://dataxapi.com/zh/apis/weibo/trends/list/?ref=gh-weibo-api) | 取微博当前的热搜榜，50 个词，带名次、热度和标签（新、热等）。 | $0.002 一次 | `weibo.trends.list` |
| 热榜和趋势 | [微博热搜历史快照](https://dataxapi.com/zh/apis/weibo/trends/snapshot/list/?ref=gh-weibo-api) | 查近 30 天指定时间前最近一榜，约每 2 分钟记录一次，返回实际快照时间、榜位、热度和标签，一次最多 50 条。 | $0.003 一次 | `weibo.trends.snapshot.list` |
| 热榜和趋势 | [微博每日热搜明细](https://dataxapi.com/zh/apis/weibo/trends/daily/list/?ref=gh-weibo-api) | 按日取热搜词、峰值、最高名次、首末上榜时间和累计在榜分钟，每页 50 条，最多 10 页。 | $0.004 一次 | `weibo.trends.daily.list` |
| 话题 | [微博话题搜索](https://dataxapi.com/zh/apis/weibo/topics/search/?ref=gh-weibo-api) | 按搜索词取一页微博话题：话题名、话题页链接、简介、阅读数、讨论数、封面。 | $0.002 一次 | `weibo.topics.search` |
| 账号 | [微博用户微博](https://dataxapi.com/zh/apis/weibo/users/posts/list/?ref=gh-weibo-api) | 按用户编号取一页该用户主页上的微博（原创和转发），新的在前：正文（长微博在这里是截短的）、点赞、评论、转发数、视频播放数、图片、话题、IP 属地、是否置顶。 | $0.002 一次 | `weibo.users.posts.list` |
| 账号 | [微博用户粉丝列表](https://dataxapi.com/zh/apis/weibo/users/followers/list/?ref=gh-weibo-api) | 按用户编号取一页关注该微博用户的账号，每页 20 个：昵称、简介、头像、是否认证和认证类型、粉丝数、关注数、微博数、注册时间，资料里填的性别和地区。 | $0.002 一次 | `weibo.users.followers.list` |
| 账号 | [微博用户资料](https://dataxapi.com/zh/apis/weibo/users/get/?ref=gh-weibo-api) | 按用户编号取微博用户资料：昵称、简介、头像、是否认证和认证说明、粉丝数、关注数、微博数，主页上的转评赞总数、获赞总数，性别和地区。 | $0.002 一次 | `weibo.users.get` |
| 账号 | [微博用户搜索](https://dataxapi.com/zh/apis/weibo/users/search/?ref=gh-weibo-api) | 按搜索词取一页微博用户：编号、昵称、头像、主页链接。 | $0.002 一次 | `weibo.users.search` |
| 评论 | [微博评论回复](https://dataxapi.com/zh/apis/weibo/comments/replies/list/?ref=gh-weibo-api) | 按评论编号取一页回复：正文、回复者、点赞数、回复的是哪一条、发布时间、IP 属地。 | $0.002 一次 | `weibo.comments.replies.list` |
| AI 智搜 | [微博智搜回答与视频](https://dataxapi.com/zh/apis/weibo/ai_search/get/?ref=gh-weibo-api) | 取微博智搜的回答、引用来源和相关视频，查看推荐了哪些内容。可选整屏截图或仅提到品牌时截图。 | $0.02292 起，选项全开一次最多 $0.04584 | `weibo.ai_search.get` |
| 备用版：原接口取不到时改调 | [微博热搜榜（备用版）](https://dataxapi.com/zh/apis/weibo/backup/trends/list/?ref=gh-weibo-api) | 微博热搜榜的备用版，原接口取不到时改调：参数和返回相同，价格更高。 | $0.03 一次 | `weibo.backup.trends.list` |

## 接进 AI（MCP）

一条命令接好的办法在[上面](#让-ai-直接用一条命令接好)。要自己配，先拿 Key。Claude Code：

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor、Cherry Studio、WorkBuddy 等支持远程 MCP 的客户端：

```json
{
  "mcpServers": {
    "dataxapi": {
      "url": "https://api.dataxapi.com/mcp",
      "headers": {
        "Authorization": "Bearer dx_..."
      }
    }
  }
}
```

接上以后直接用中文问，比如：看看现在微博热搜第一条在说什么，取 50 条相关微博，总结大家的看法。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

### 微博数据接口哪里有？帖子、评论、热搜怎么取

微博开放平台的读取接口围绕授权用户，评论接口只返回授权用户的评论；要搜公开微博、读任一微博的评论和点赞、任一账号的微博和粉丝、热搜榜，用第三方数据接口。DataXAPI 有十几个微博接口，每次 $0.002 起。试用金 $0.1，按所选接口单价扣费，失败不收费。

完整说明：https://dataxapi.com/zh/answers/weibo-data-apis/?ref=gh-weibo-api

### 微博爬虫被封之后怎么办

不再自己爬，还有 2 条路：微博开放平台的商业数据 API，面向企业接入者，部分收费；或者按次计费的数据接口，比如 weibo.posts.search，一页约 10 条，$0.002。后者用 weibo.posts.comments.list 取评论，一页约 20 条，价钱一样，一把 Key，不用你的账号和 Cookie。DataXAPI 有十几个微博接口，一次 $0.002 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/weibo-scraper-blocked/?ref=gh-weibo-api

### 写论文要采集微博评论、小红书笔记，不会写代码怎么办？

让 AI 替你调接口、整理成表。把 DataXAPI 接进 Claude 或 Cursor，说“把这条微博下的评论导出成表格”，它一页页取、写成 CSV。微博评论一页 $0.002（约 20 条），小红书笔记搜索一页 $0.02。试用金 $0.1，按所选接口单价扣费，失败不收费。

完整说明：https://dataxapi.com/zh/answers/social-media-data-for-thesis-research/?ref=gh-weibo-api

### 微博 432 错误是什么意思

432 是用户反馈的微博移动端接口（m.weibo.cn）返回的 HTTP 状态码，显示为 432 Client Error。我们没有查到微博的公开说明；weibo-crawler 的作者认为是被暂时限制，或者是 Cookie 的问题。用数据接口不用处理它：账号的微博一页 $0.002，不用你的 Cookie。DataXAPI 有十几个微博接口，一次 $0.002 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/weibo-432-client-error/?ref=gh-weibo-api

### 微博视频的播放量怎么用 API 取？

1 个字段：metrics.views 在原创视频微博上就是播放（观看）次数，微博详情 weibo.posts.get、用户微博列表和微博搜索都有，$0.002 一次；转发别人视频的微博为 null，那个数是原视频的。DataXAPI 有十几个微博接口，一次 $0.002 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/weibo-video-play-count/?ref=gh-weibo-api

### 微博 MCP：在 Claude、Cursor 里查微博和热搜

DataXAPI 的 MCP 服务里有十几个微博接口：实时搜索、微博全文、评论和回复、点赞用户、账号和粉丝、热搜榜。接进 Claude、Cursor 或 ChatGPT 后用一句话查，每次 $0.002，不用你的微博账号。试用金 $0.1，按所选接口单价扣费，失败不收费。

完整说明：https://dataxapi.com/zh/answers/weibo-mcp/?ref=gh-weibo-api

### 要不要平台账号、Cookie 或扫码？

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

### 调用出错扣钱吗？

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

### 数据有多新？

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

### 怎么翻页？

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## 相关仓库

- [social-media-monitor](https://github.com/data-x-api/social-media-monitor)：每天自动盯微博账号、关键词和单条微博，有新的、涨得快的推到飞书、企业微信、钉钉、Slack、Discord
- [social-media-export](https://github.com/data-x-api/social-media-export)：按关键词批量导出 15 个平台的帖子和评论，存成 CSV、JSON，断了接着取
- [hot-search-archive](https://github.com/data-x-api/hot-search-archive)：微博热搜历史，连同抖音、知乎、B 站、快手的热榜：每天存档，可以直接下载
- [wechat-rss](https://github.com/data-x-api/wechat-rss)：把公众号变成 RSS 订阅
- 其他平台的接口：[抖音](https://github.com/data-x-api/douyin-api)、[小红书](https://github.com/data-x-api/xiaohongshu-api)、[公众号和微信](https://github.com/data-x-api/wechat-api)、[视频号](https://github.com/data-x-api/wechat-channels-api)、[B站](https://github.com/data-x-api/bilibili-api)、[知乎](https://github.com/data-x-api/zhihu-api)、[快手](https://github.com/data-x-api/kuaishou-api)、[AI 回答](https://github.com/data-x-api/ai-answers-api)、[电商](https://github.com/data-x-api/ecommerce-data-api)、[TikTok](https://github.com/data-x-api/tiktok-api)、[X（推特）](https://github.com/data-x-api/x-twitter-api)、[YouTube](https://github.com/data-x-api/youtube-api)、[Reddit](https://github.com/data-x-api/reddit-api)、[Instagram](https://github.com/data-x-api/instagram-api)、[广告库](https://github.com/data-x-api/ad-library-api)
- [全部教程和问答](https://github.com/data-x-api/dataxapi/tree/main/docs/zh)

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 b69f90945cac4a0f、价格版本 202；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-weibo-api) 为准。</sub>
