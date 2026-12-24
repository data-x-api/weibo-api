# 微博数据接口（Weibo API）：微博搜索、详情、评论、热搜榜、用户

**微博数据 API · 微博搜索 · 微博评论采集 · 微博热搜榜 · 微博用户主页**

这个仓库是 [DataXAPI](https://dataxapi.com/zh/?ref=gh-weibo-api) 的微博接口说明和能直接跑的脚本：17 个接口，一把 Key，按次付费，$0.002 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：试用最多 333 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-weibo-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-weibo-api) · [接进 AI（MCP）](#接进-aimcp) · [English](#english)

最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 全部 17 个接口

### 内容

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [微博实时搜索](https://dataxapi.com/zh/apis/weibo/posts/search/?ref=gh-weibo-api) | 按搜索词取一页微博，新发的在前：正文（长微博在这里是截短的）、作者和粉丝数、点赞、评论、转发数、视频播放数、图片、话题。 | $0.002 一次 | `weibo.posts.search` |
| [微博评论](https://dataxapi.com/zh/apis/weibo/posts/comments/list/?ref=gh-weibo-api) | 按微博编号取一页评论：正文、评论者、点赞数、回复数、发布时间、IP 属地。 | $0.002 一次 | `weibo.posts.comments.list` |
| [微博详情](https://dataxapi.com/zh/apis/weibo/posts/get/?ref=gh-weibo-api) | 按微博编号取一条微博：全文（长微博也是全文）、作者、点赞、评论、转发、阅读数（视频微博是播放数）、图片、话题、IP 属地。 | $0.002 一次 | `weibo.posts.get` |
| [微博视频转文字（文案提取、逐字稿）](https://dataxapi.com/zh/apis/weibo/posts/transcript/get/?ref=gh-weibo-api) | 给一条带视频的微博的链接、分享文字或编号，返回视频里说的话：全文、每一句的起止时间和现成的 SRT 字幕，连同正文、作者和时长；可以区分说话人。每次收费，识别语音的另按视频分钟数收，没人说话不收。5 分钟以内的视频直接返回文字；超过 5 分钟、2 小时以内的先回一个凭证（job），过一会儿带着它再调这个接口取文字，按实际分钟数收，只在取到文字时收。 | $0.002 一次，另按视频每分钟 $0.0038 | `weibo.posts.transcript.get` |
| [微博点赞用户](https://dataxapi.com/zh/apis/weibo/posts/likers/list/?ref=gh-weibo-api) | 按微博编号取最近给这条微博点赞的账号，一次约 50 个：昵称、简介、头像、是否认证和认证类型、粉丝数、关注数、微博数，资料里填的性别和地区。 | $0.002 一次 | `weibo.posts.likers.list` |
| [微博转发列表](https://dataxapi.com/zh/apis/weibo/posts/reposts/list/?ref=gh-weibo-api) | 按微博编号或链接取一页转发，新的在前：谁转的、转发时说了什么、转发时间和 IP 属地，转发者的粉丝数和是否认证，这条转发自己的转、评、赞数，以及它是从哪条转发再转出来的（可以用来画传播路径）。 | $0.002 一次 | `weibo.posts.reposts.list` |
| [微博按时间搜索](https://dataxapi.com/zh/apis/weibo/posts/timerange/search/?ref=gh-weibo-api) | 按关键词和起止时间搜微博，可以查 2018 年以来的某段时间：正文（长微博给全文）、作者、发布时间、点赞、评论、转发数、图片、话题。可以按时间或热度排。 | $0.03 一次 | `weibo.posts.timerange.search` |
| [微博视频和图片下载地址](https://dataxapi.com/zh/apis/weibo/posts/media/get/?ref=gh-weibo-api) | 给一条微博的编号、链接或分享文字，返回视频的各档清晰度（到 4K 的有几档给几档，带宽高、码率、大小、是否带水印和过期时间）、封面，或者每张图片的最大尺寸地址；只对视频微博和图片微博，纯文字的按没有文件返回。地址不用带请求头，过期了再调一次即可。 | $0.002 一次 | `weibo.posts.media.get` |

### 热榜和趋势

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [微博热搜榜](https://dataxapi.com/zh/apis/weibo/trends/list/?ref=gh-weibo-api) | 取微博当前的热搜榜，50 个词，带名次、热度和标签（新、热等）。 | $0.002 一次 | `weibo.trends.list` |

### 评论

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [微博评论回复](https://dataxapi.com/zh/apis/weibo/comments/replies/list/?ref=gh-weibo-api) | 按评论编号取一页回复：正文、回复者、点赞数、回复的是哪一条、发布时间、IP 属地。 | $0.002 一次 | `weibo.comments.replies.list` |

### 账号

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [微博用户粉丝列表](https://dataxapi.com/zh/apis/weibo/users/followers/list/?ref=gh-weibo-api) | 按用户编号取一页关注该微博用户的账号，每页 20 个：昵称、简介、头像、是否认证和认证类型、粉丝数、关注数、微博数、注册时间，资料里填的性别和地区。 | $0.002 一次 | `weibo.users.followers.list` |
| [微博用户资料](https://dataxapi.com/zh/apis/weibo/users/get/?ref=gh-weibo-api) | 按用户编号取微博用户资料：昵称、简介、头像、是否认证和认证说明、粉丝数、关注数、微博数，主页上的转评赞总数、获赞总数，性别和地区。 | $0.002 一次 | `weibo.users.get` |
| [微博用户微博](https://dataxapi.com/zh/apis/weibo/users/posts/list/?ref=gh-weibo-api) | 按用户编号取一页该用户主页上的微博（原创和转发），新的在前：正文（长微博在这里是截短的）、点赞、评论、转发数、视频播放数、图片、话题、IP 属地、是否置顶。 | $0.002 一次 | `weibo.users.posts.list` |
| [微博用户搜索](https://dataxapi.com/zh/apis/weibo/users/search/?ref=gh-weibo-api) | 按搜索词取一页微博用户：编号、昵称、头像、主页链接。 | $0.002 一次 | `weibo.users.search` |

### 话题

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [微博话题搜索](https://dataxapi.com/zh/apis/weibo/topics/search/?ref=gh-weibo-api) | 按搜索词取一页微博话题：话题名、话题页链接、简介、阅读数、讨论数、封面。 | $0.002 一次 | `weibo.topics.search` |

### ai_search

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [微博智搜回答与视频](https://dataxapi.com/zh/apis/weibo/ai_search/get/?ref=gh-weibo-api) | 取微博智搜的回答、引用来源和相关视频，查看推荐了哪些内容。可选整屏截图或仅提到品牌时截图。 | $0.02292 起，选项全开一次最多 $0.04584 | `weibo.ai_search.get` |

### 备用版：原接口取不到时改调

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [微博热搜榜（备用版）](https://dataxapi.com/zh/apis/weibo/backup/trends/list/?ref=gh-weibo-api) | 微博热搜榜的备用版，原接口取不到时改调：参数和返回相同，价格更高。 | $0.03 一次 | `weibo.backup.trends.list` |

## 真实返回长什么样

**微博实时搜索**（`weibo.posts.search`，参数 `{"query":"新能源汽车"}`），录下的真实返回，个人信息换成了 …：

```json
{
  "data": {
    "items": [
      {
        "id": "…",
        "url": "https://example.com/…",
        "type": "image",
        "text": "…",
        "published_at": "2026-10-12T18:01:10.000Z",
        "author": {
          "id": "…",
          "name": "…",
          "avatar_url": "https://example.com/…",
          "verified": false,
          "followers": 2568
        },
        "metrics": {
          "likes": 0,
          "comments": 3,
          "views": null,
          "reposts": 0
        },
        "images": [
          "https://example.com/…",
          "https://example.com/…"
        ],
        "hashtags": null
      }
    ]
  },
  "page": {
    "next_cursor": "example-cursor-1",
    "cursor_expires_at": "2026-10-12T20:03:07.000Z",
    "has_more": true,
    "returned": 9
  }
}
```

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 快速开始

1. [拿一把 Key](https://dataxapi.com/zh/signin/?button=gh-weibo-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
curl -G "https://api.dataxapi.com/v1/weibo/posts/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=新能源汽车'
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 新能源汽车` |

更完整的小工具：

- [data-x-api/social-media-monitor](https://github.com/data-x-api/social-media-monitor)：每天自动盯微博账号、关键词和单条微博，有新的、涨得快的推到飞书、企业微信、钉钉、Slack、Discord

## 接进 AI（MCP）

Claude Code：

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

接上以后直接用中文问，比如“帮我看看这个关键词最近一个月在抖音上的热度”。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

**要不要平台账号、Cookie 或扫码？**

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

**调用出错扣钱吗？**

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

**数据有多新？**

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

**怎么翻页？**

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## English

The Weibo API from DataXAPI searches Weibo posts by keyword or date and reads posts, comments, reposts, likers, accounts and the hot search board as JSON. There are 17 endpoints from $0.002 a call, and you need no Weibo account, app review or cookie. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-weibo-api) (free trial of up to 333 calls, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-weibo-api) · [Prices](https://dataxapi.com/prices.json?ref=gh-weibo-api)

### All 17 endpoints

#### Posts

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Weibo realtime search](https://dataxapi.com/apis/weibo/posts/search/?ref=gh-weibo-api) | Get a page of Weibo posts for search terms, newest first: text (a long post is cut short here), author and follower count, likes, comments, reposts, video plays, pictures, topics. | $0.002 a call | `weibo.posts.search` |
| [Weibo post comments](https://dataxapi.com/apis/weibo/posts/comments/list/?ref=gh-weibo-api) | Get a page of comments on a Weibo post by post ID: text, commenter, likes, reply count, time posted, IP location. | $0.002 a call | `weibo.posts.comments.list` |
| [Weibo post detail](https://dataxapi.com/apis/weibo/posts/get/?ref=gh-weibo-api) | Get one Weibo post by ID: the whole text (of a long post too), author, likes, comments, reposts, reads (plays on a video post), pictures, topics, IP location. | $0.002 a call | `weibo.posts.get` |
| [Weibo video transcript (video to text)](https://dataxapi.com/apis/weibo/posts/transcript/get/?ref=gh-weibo-api) | Give a Weibo video post's link, share text or ID and get what is said in its video: the whole text, each sentence with its start and end time, and ready SRT subtitles, with the post's text, author and length; speakers can be told apart. Charged a call, plus by the minute of video when its speech is recognised. A video of up to 5 minutes comes back as text; one over 5 minutes and up to 2 hours is answered at once with a job: call again with it a little later for the text, charged by its actual minutes and only when the text is delivered. | $0.002 a call, plus $0.0038 a minute of video | `weibo.posts.transcript.get` |
| [Weibo post likers](https://dataxapi.com/apis/weibo/posts/likers/list/?ref=gh-weibo-api) | Get the accounts that most recently liked a Weibo post by post ID, about 50 at a time: name, bio, avatar, verification and its kind, follower and following counts, number of posts, the gender and region their profiles give. | $0.002 a call | `weibo.posts.likers.list` |
| [Weibo post reposts](https://dataxapi.com/apis/weibo/posts/reposts/list/?ref=gh-weibo-api) | Get a page of the reposts of a Weibo post by ID or link, newest first: who reposted it, what they said, when and from where, the reposter's followers and verification, the repost's own reposts, comments and likes, and which repost it was made from (enough to draw how the post spread). | $0.002 a call | `weibo.posts.reposts.list` |
| [Weibo search by date](https://dataxapi.com/apis/weibo/posts/timerange/search/?ref=gh-weibo-api) | Search Weibo by keyword within a start and end time, any span since 2018: text (long posts in full), author, time, likes, comments, reposts, pictures and topics. Newest or most popular first. | $0.03 a call | `weibo.posts.timerange.search` |
| [Weibo video and image downloader](https://dataxapi.com/apis/weibo/posts/media/get/?ref=gh-weibo-api) | Give a Weibo post by ID, link or share text and get its video in each quality the platform has (up to 4K where there is one, each with width, height, bit rate, size, whether it is watermarked and when it expires) and its cover, or each picture at its largest size. Video and picture posts only: a text post is answered as having no files. The addresses need no headers; once they expire, another call gives new ones. | $0.002 a call | `weibo.posts.media.get` |

#### Accounts

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Weibo user followers](https://dataxapi.com/apis/weibo/users/followers/list/?ref=gh-weibo-api) | Get a page of the accounts following a Weibo user, 20 a page: name, bio, avatar, verification and its kind, follower and following counts, number of posts, when the account was opened, the gender and region their profiles give. | $0.002 a call | `weibo.users.followers.list` |
| [Weibo user profile](https://dataxapi.com/apis/weibo/users/get/?ref=gh-weibo-api) | Get a Weibo user's profile by user ID: name, bio, avatar, verification, follower and following counts, number of posts. It also gives what the verification says, the profile's totals of reposts, comments and likes, gender and region. | $0.002 a call | `weibo.users.get` |
| [Weibo user posts](https://dataxapi.com/apis/weibo/users/posts/list/?ref=gh-weibo-api) | Get a page of the posts on a Weibo user's profile (their own and their reposts) by user ID, newest first: text (a long post is cut short here), likes, comments, reposts, video plays, pictures, topics, IP location, whether pinned. | $0.002 a call | `weibo.users.posts.list` |
| [Weibo user search](https://dataxapi.com/apis/weibo/users/search/?ref=gh-weibo-api) | Get a page of Weibo users for search terms: ID, name, avatar, profile link. | $0.002 a call | `weibo.users.search` |

#### Comments

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Weibo comment replies](https://dataxapi.com/apis/weibo/comments/replies/list/?ref=gh-weibo-api) | Get a page of replies to a Weibo comment by comment ID: text, replier, likes, what it answers, time posted, IP location. | $0.002 a call | `weibo.comments.replies.list` |

#### Trends and hot lists

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Weibo hot search board](https://dataxapi.com/apis/weibo/trends/list/?ref=gh-weibo-api) | Get Weibo's current hot search list, 50 terms, with rank, heat and label (new, hot and the like). | $0.002 a call | `weibo.trends.list` |

#### Topics

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Weibo topic search](https://dataxapi.com/apis/weibo/topics/search/?ref=gh-weibo-api) | Search Weibo topics by terms, a page at a time: the topic's name, its page, what it is about, reads, discussions and cover. | $0.002 a call | `weibo.topics.search` |

#### AI search

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Weibo AI Search answers and videos](https://dataxapi.com/apis/weibo/ai_search/get/?ref=gh-weibo-api) | See which videos Weibo AI Search recommends alongside the answer and its sources. Options include full or mention-only screenshots. | From $0.02292, at most $0.04584 with every option | `weibo.ai_search.get` |

#### Backup versions of the endpoints above

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Weibo hot search board (backup)](https://dataxapi.com/apis/weibo/backup/trends/list/?ref=gh-weibo-api) | The backup of the Weibo hot search board, to call when the original cannot serve: the same parameters and result, at a higher price. | $0.03 a call | `weibo.backup.trends.list` |

### Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-weibo-api), then:

```bash
export DATAXAPI_API_KEY=dx_...
curl -G "https://api.dataxapi.com/v1/weibo/posts/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=新能源汽车'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # reads DATAXAPI_API_KEY
result = dx.weibo.posts.search(query="新能源汽车")
print(result["data"])
```

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

To watch accounts, keywords and posts on Weibo every day without code, use [social-media-monitor](https://github.com/data-x-api/social-media-monitor): it reports what is new and what is growing fast, and posts it to Slack or Discord.

### Use it in Claude, Cursor or ChatGPT (MCP)

Claude Code:

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor, in `~/.cursor/mcp.json`:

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

ChatGPT and Claude on the web or desktop: add a custom connector with the address `https://api.dataxapi.com/mcp` and sign in to DataXAPI when asked. No key to paste.

Then ask in plain words, for example: "What is on the Weibo hot search board now, and what are people saying about the first entry?" Your AI can look up endpoints and prices free before it spends anything.

### Questions

**Do I need a Weibo account?**

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

**Am I charged when a call fails?**

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

**How do I get the next page?**

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

**How is this different from the Weibo open platform?**

The [open platform](https://open.weibo.com/wiki/%E5%BE%AE%E5%8D%9AAPI) lists reads about the user who authorises your app: the posts they published, and [only their own comments](https://open.weibo.com/wiki/2/comments/show). DataXAPI reads public posts by keyword, any post's comments and any account's posts.

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 f0fd0221c62c6da0、价格版本 149；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-weibo-api) 为准。</sub>
