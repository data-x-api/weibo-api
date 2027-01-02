# Weibo API: search posts, export comments and reposts, the hot search list, topics and users

English | [简体中文](README.md)

The Weibo API from DataXAPI searches Weibo posts by keyword or date and reads posts, comments, reposts, likers, accounts and the hot search board as JSON. There are 19 endpoints from $0.002 a call, and you need no Weibo account, app review or cookie. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-weibo-api) ($0.10 of free trial credit, up to 50 calls here, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-weibo-api) · [Prices](https://dataxapi.com/pricing/?ref=gh-weibo-api) · [Connect your AI in one command](#let-your-ai-use-it-one-command)

## What you can do

| Task | Endpoint | Price | Guide |
|---|---|---|---|
| Search posts by keyword | [`weibo.posts.search`](https://dataxapi.com/apis/weibo/posts/search/?ref=gh-weibo-api) | $0.002 a call | [Read](https://dataxapi.com/guides/weibo-api-python/) |
| Search posts within dates | [`weibo.posts.timerange.search`](https://dataxapi.com/apis/weibo/posts/timerange/search/?ref=gh-weibo-api) | $0.03 a call |  |
| Export the comments under a post | [`weibo.posts.comments.list`](https://dataxapi.com/apis/weibo/posts/comments/list/?ref=gh-weibo-api) | $0.002 a call |  |
| The hot search list now | [`weibo.trends.list`](https://dataxapi.com/apis/weibo/trends/list/?ref=gh-weibo-api) | $0.002 a call |  |
| Reads and discussions of a topic | [`weibo.topics.search`](https://dataxapi.com/apis/weibo/topics/search/?ref=gh-weibo-api) | $0.002 a call |  |
| Posts of an account | [`weibo.users.posts.list`](https://dataxapi.com/apis/weibo/users/posts/list/?ref=gh-weibo-api) | $0.002 a call |  |

## Let your AI use it: one command

Works for Claude Code, Codex, Cursor and WorkBuddy. [Sign up](https://dataxapi.com/signin/?button=gh-weibo-api) (free trial, no card), install Node.js 20 or later, open the client once and quit it, then run:

```bash
npx -y dataxapi@latest connect
```

Check the code in your browser and approve. There is no key to copy. It backs up your config and adds only the DataXAPI entry; add `--undo` to remove it. Open the client again and ask:

> What is on the Weibo hot search board now, and what are people saying about the first entry?

Looking up endpoints and prices is free, so you can have it quote first. For other clients, see [manual setup](#use-it-in-claude-cursor-or-chatgpt-mcp).

## No code: export free on the site

Open the page, paste a link and save the CSV. **No sign-up**, free, with a daily limit:

- [Weibo comment export](https://dataxapi.com/tools/weibo-comment-export/?ref=gh-weibo-api): the first 100

To export while you browse, use the [browser extension](https://dataxapi.com/tools/browser-extension/?ref=gh-weibo-api): one click saves comments, posts and search results to Excel, pay per use past the free part.

## Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-weibo-api), put it in `DATAXAPI_API_KEY`, then:

```bash
# Weibo realtime search: $0.002 a call
curl -G "https://api.dataxapi.com/v1/weibo/posts/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=新能源汽车'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.weibo.posts.search(query="新能源汽车")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

To watch accounts, keywords and posts on Weibo every day without code, use [social-media-monitor](https://github.com/data-x-api/social-media-monitor): it reports what is new and what is growing fast, and posts it to Slack or Discord.

## What you get

A real call of 2026-12-25, `weibo.trends.list`: 50 items for $0.002. Some of them:

| Rank | Content | Heat |
|---:|---|---:|
| 5 | 和父母同住免费的才是最贵的 | 91,635 |
| 17 | 后会友期大结局提前 | 41,361 |
| 18 | 谷爱凌冬天爬长城 | 40,259 |
| 20 | 央视起底社保挂靠代缴 | 38,506 |
| 29 | 现在就出发 | 27,823 |

Fields of each item: `name`, `rank`, `heat`.

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

## All 19 endpoints

| Group | Endpoint | What you get | Price | ID |
|---|---|---|---|---|
| Posts | [Weibo realtime search](https://dataxapi.com/apis/weibo/posts/search/?ref=gh-weibo-api) | Get a page of Weibo posts for search terms, newest first: text (a long post is cut short here), author and follower count, likes, comments, reposts, video plays, pictures, topics. | $0.002 a call | `weibo.posts.search` |
| Posts | [Weibo search by date](https://dataxapi.com/apis/weibo/posts/timerange/search/?ref=gh-weibo-api) | Search Weibo by keyword within a start and end time, any span since 2018: text (long posts in full), author, time, likes, comments, reposts, pictures and topics. Newest or most popular first. | $0.03 a call | `weibo.posts.timerange.search` |
| Posts | [Weibo post comments](https://dataxapi.com/apis/weibo/posts/comments/list/?ref=gh-weibo-api) | Get a page of comments on a Weibo post by post ID: text, commenter, likes, reply count, time posted, IP location. | $0.002 a call | `weibo.posts.comments.list` |
| Posts | [Weibo post reposts](https://dataxapi.com/apis/weibo/posts/reposts/list/?ref=gh-weibo-api) | Get a page of the reposts of a Weibo post by ID or link, newest first: who reposted it, what they said, when and from where, the reposter's followers and verification, the repost's own reposts, comments and likes, and which repost it was made from (enough to draw how the post spread). | $0.002 a call | `weibo.posts.reposts.list` |
| Posts | [Weibo post detail](https://dataxapi.com/apis/weibo/posts/get/?ref=gh-weibo-api) | Get one Weibo post by ID: the whole text (of a long post too), author, likes, comments, reposts, reads (plays on a video post), pictures, topics, IP location. | $0.002 a call | `weibo.posts.get` |
| Posts | [Weibo video transcript (video to text)](https://dataxapi.com/apis/weibo/posts/transcript/get/?ref=gh-weibo-api) | Give a Weibo video post's link, share text or ID and get what is said in its video: the whole text, each sentence with its start and end time, and ready SRT subtitles, with the post's text, author and length; speakers can be told apart. Charged a call, plus by the minute of video when its speech is recognised. A video of up to 5 minutes comes back as text; one over 5 minutes and up to 2 hours is answered at once with a job: call again with it a little later for the text, charged by its actual minutes and only when the text is delivered. | $0.002 a call, plus $0.0038 a minute of video | `weibo.posts.transcript.get` |
| Posts | [Weibo post likers](https://dataxapi.com/apis/weibo/posts/likers/list/?ref=gh-weibo-api) | Get the accounts that most recently liked a Weibo post by post ID, about 50 at a time: name, bio, avatar, verification and its kind, follower and following counts, number of posts, the gender and region their profiles give. | $0.002 a call | `weibo.posts.likers.list` |
| Posts | [Weibo video and image downloader](https://dataxapi.com/apis/weibo/posts/media/get/?ref=gh-weibo-api) | Give a Weibo post by ID, link or share text and get its video in each quality the platform has (up to 4K where there is one, each with width, height, bit rate, size, whether it is watermarked and when it expires) and its cover, or each picture at its largest size. Video and picture posts only: a text post is answered as having no files. The addresses need no headers; once they expire, another call gives new ones. | $0.002 a call | `weibo.posts.media.get` |
| Accounts | [Weibo user posts](https://dataxapi.com/apis/weibo/users/posts/list/?ref=gh-weibo-api) | Get a page of the posts on a Weibo user's profile (their own and their reposts) by user ID, newest first: text (a long post is cut short here), likes, comments, reposts, video plays, pictures, topics, IP location, whether pinned. | $0.002 a call | `weibo.users.posts.list` |
| Accounts | [Weibo user followers](https://dataxapi.com/apis/weibo/users/followers/list/?ref=gh-weibo-api) | Get a page of the accounts following a Weibo user, 20 a page: name, bio, avatar, verification and its kind, follower and following counts, number of posts, when the account was opened, the gender and region their profiles give. | $0.002 a call | `weibo.users.followers.list` |
| Accounts | [Weibo user profile](https://dataxapi.com/apis/weibo/users/get/?ref=gh-weibo-api) | Get a Weibo user's profile by user ID: name, bio, avatar, verification, follower and following counts, number of posts. It also gives what the verification says, the profile's totals of reposts, comments and likes, gender and region. | $0.002 a call | `weibo.users.get` |
| Accounts | [Weibo user search](https://dataxapi.com/apis/weibo/users/search/?ref=gh-weibo-api) | Get a page of Weibo users for search terms: ID, name, avatar, profile link. | $0.002 a call | `weibo.users.search` |
| Comments | [Weibo comment replies](https://dataxapi.com/apis/weibo/comments/replies/list/?ref=gh-weibo-api) | Get a page of replies to a Weibo comment by comment ID: text, replier, likes, what it answers, time posted, IP location. | $0.002 a call | `weibo.comments.replies.list` |
| Trends and hot lists | [Weibo hot search board](https://dataxapi.com/apis/weibo/trends/list/?ref=gh-weibo-api) | Get Weibo's current hot search list, 50 terms, with rank, heat and label (new, hot and the like). | $0.002 a call | `weibo.trends.list` |
| Trends and hot lists | [Weibo historical hot search snapshot](https://dataxapi.com/apis/weibo/trends/snapshot/list/?ref=gh-weibo-api) | Get a Weibo chart at or before a time in the past 30 days with ranks, heat and capture time. | $0.003 a call | `weibo.trends.snapshot.list` |
| Trends and hot lists | [Weibo daily hot search history](https://dataxapi.com/apis/weibo/trends/daily/list/?ref=gh-weibo-api) | Read daily peak heat, best rank and time on the chart for up to ten 50-row pages. | $0.004 a call | `weibo.trends.daily.list` |
| Topics | [Weibo topic search](https://dataxapi.com/apis/weibo/topics/search/?ref=gh-weibo-api) | Search Weibo topics by terms, a page at a time: the topic's name, its page, what it is about, reads, discussions and cover. | $0.002 a call | `weibo.topics.search` |
| AI search | [Weibo AI Search answers and videos](https://dataxapi.com/apis/weibo/ai_search/get/?ref=gh-weibo-api) | See which videos Weibo AI Search recommends alongside the answer and its sources. Options include full or mention-only screenshots. | From $0.02292, at most $0.04584 with every option | `weibo.ai_search.get` |
| Backup versions of the endpoints above | [Weibo hot search board (backup)](https://dataxapi.com/apis/weibo/backup/trends/list/?ref=gh-weibo-api) | The backup of the Weibo hot search board, to call when the original cannot serve: the same parameters and result, at a higher price. | $0.03 a call | `weibo.backup.trends.list` |

## Use it in Claude, Cursor or ChatGPT (MCP)

The one-command way is [above](#let-your-ai-use-it-one-command). To set it up by hand, get a key first. Claude Code:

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

## Questions

### Do I need a Weibo account?

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

### How is this different from the Weibo open platform?

The [open platform](https://open.weibo.com/wiki/%E5%BE%AE%E5%8D%9AAPI) lists reads about the user who authorises your app: the posts they published, and [only their own comments](https://open.weibo.com/wiki/2/comments/show). DataXAPI reads public posts by keyword, any post's comments and any account's posts.

### My Weibo scraper got blocked: what now?

2 routes need no scraper: Weibo's own business data API, for companies and partly paid, or a per-call data API such as weibo.posts.search, about 10 posts a page at $0.002. On the second, weibo.posts.comments.list gives about 20 comments a page at the same price, with one key and no account or cookie of yours. DataXAPI reads Weibo with 10+ endpoints, from $0.002 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/weibo-scraper-blocked/?ref=gh-weibo-api

### Weibo MCP server for Claude and Cursor

DataXAPI's MCP server has 10+ Weibo endpoints: live search, whole posts, comments and replies, likers, accounts and followers, and the hot search list. In Claude, Cursor or ChatGPT you ask in a sentence at $0.002 a call, with no Weibo account of yours. The $0.1 trial credit is spent at each endpoint’s price. Failed calls are free.

The whole answer: https://dataxapi.com/answers/weibo-mcp/?ref=gh-weibo-api

### Collecting Weibo comments and Xiaohongshu notes for a thesis, without coding

Have an AI call the API and make the table. Connect DataXAPI to Claude or Cursor and say “export the comments under this Weibo post to a spreadsheet”; it fetches page by page and writes a CSV. A page of Weibo comments is $0.002 (about 20), a page of Xiaohongshu note search $0.02. The $0.1 trial credit is spent at each endpoint’s price. Failed calls are free.

The whole answer: https://dataxapi.com/answers/social-media-data-for-thesis-research/?ref=gh-weibo-api

### Brand monitoring on Chinese social media: Weibo, Douyin, Xiaohongshu

Four steps, on one key for all 3 platforms: search Weibo, Douyin and Xiaohongshu for your brand terms on a schedule; pick out the posts with the most engagement; read their comments for what people say; raise an alert when something moves. With DataXAPI, 10 brand terms checked daily on all three come to $12.6 a month. The $0.1 trial credit is spent at each endpoint’s price. Failed calls are free.

The whole answer: https://dataxapi.com/answers/chinese-social-media-brand-monitoring/?ref=gh-weibo-api

### Am I charged when a call fails?

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

### How do I get the next page?

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

## Related repositories

- [social-media-export](https://github.com/data-x-api/social-media-export): export posts and comments from 15 platforms by keyword to CSV and JSON
- [social-media-monitor](https://github.com/data-x-api/social-media-monitor): watch accounts and keywords every day, reports to Slack or Discord
- [hot-search-archive](https://github.com/data-x-api/hot-search-archive): the hot search lists of Weibo, Douyin, Zhihu, Bilibili and Kuaishou, archived every day, free to download
- [wechat-rss](https://github.com/data-x-api/wechat-rss): WeChat Official Accounts as RSS feeds
- Other platforms: [Douyin](https://github.com/data-x-api/douyin-api), [Xiaohongshu (RedNote)](https://github.com/data-x-api/xiaohongshu-api), [WeChat](https://github.com/data-x-api/wechat-api), [WeChat Channels](https://github.com/data-x-api/wechat-channels-api), [Bilibili](https://github.com/data-x-api/bilibili-api), [Zhihu](https://github.com/data-x-api/zhihu-api), [Kuaishou](https://github.com/data-x-api/kuaishou-api), [AI answers](https://github.com/data-x-api/ai-answers-api), [E-commerce](https://github.com/data-x-api/ecommerce-data-api), [TikTok](https://github.com/data-x-api/tiktok-api), [X (Twitter)](https://github.com/data-x-api/x-twitter-api), [YouTube](https://github.com/data-x-api/youtube-api), [Reddit](https://github.com/data-x-api/reddit-api), [Instagram](https://github.com/data-x-api/instagram-api), [Ad libraries](https://github.com/data-x-api/ad-library-api)
- [Guides and every endpoint's page](https://github.com/data-x-api/dataxapi)

## License

MIT

<sub>Endpoints and prices from the DataXAPI catalog b69f90945cac4a0f, price book 202; [dataxapi.com/apis](https://dataxapi.com/apis/?ref=gh-weibo-api) has the current ones.</sub>
