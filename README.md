# 国内 AI 变化日志：DeepSeek、元宝、Kimi、文心哪天变了什么

做 AI 搜索监测、GEO 或者自己采回答的人，最怕平台悄悄改了，报表上看着像涨跌。这里一条条记：**哪天、哪家、变了什么、你的程序要改哪。** 每条都有官方原文，或者前后两份实测。豆包也在盯，核实一条加一条。

最近更新：2026-12-30 · [下载 CSV](changes.csv) · 想第一时间知道，点右上角 **Watch**

| 日期 | 平台 | 变了什么 | 你要改哪 |
|---|---|---|---|
| 2026-12-22 | Kimi<br>网页、App | K3.2 Flash 上线，这是 Kimi 第一个 Flash 模型 | 每条记录写明当时选的是哪一档，和 12 月 22 日以前的数据分开看。官方没说 Flash 是不是默认。 |
| 2026-12-13 到 12-18 | 百度 AI 搜索<br>网页（搜索结果页的 AI 回答） | AI 回答的来源大多不再带发布日期 | 按发布日期算“AI 引用的内容有多新”，12 月中旬起会大面积缺值，趋势在这里断开。缺日期就记成“没有”，别当成旧内容，也别算进平均。还有少数来源带日期，逐条判断。 |
| 2026-12-08 到 12-18 | DeepSeek<br>App、联网接口 | 来源网址末尾开始带 #1 这类序号 | 去重和比对网址前，先去掉末尾的 #数字；原网址自带锚点的，序号写成 %231 接在后面，也要去掉。不去掉，已经被引用的页面会算成没被引用。 |
| 2026-12-14 | DeepSeek<br>网页、App、接口 | 换成 DeepSeek-V4.1-Flash-1214 | 看趋势在这天断开，前后不是同一个模型答的。接口里的模型名一直叫 deepseek-flash，看不出换过，要自己记日期。 |
| 2026-11-13 | DeepSeek<br>接口 | 官方接口能打开联网搜索，自动搜网页并附引用作答 | 接口的回答从这天起也能带来源。和 App、网页的分开记，开没开搜索、开没开思考都写进每条记录。 |
| 2026-11-13 | 腾讯元宝<br>App（iOS 2.93.0） | 多款商品集中展示，点开到商品列表页 | 按“一段文字配一张卡”写的解析要重查，确认每款都取到、顺序没乱。点开的是列表页，别当成某一款商品的链接。 |
| 2026-11-11（App），11-16（接口） | 千问<br>App、官方接口 | App 的“千问Go!”用上 Qwen4-Max 预览版，官方接口随后上线正式版 qwen4-max | App 的每条记录写明是不是用“千问Go!”问的，两种回答分开比。接口里模型名写 qwen4-max-preview 的，11 月 25 日起答的是正式版，前后也要分开看。 |
| 2026-11-11 | 元宝搜索（腾讯）<br>网页 so.qq.com | 新入口上线：结果页有“AI 总结”，能进“AI 模式”接着问 | 它和元宝 App、元宝网页不是同一个页面，数据单独记。能搜到公众号文章和视频号内容，做这两样的品牌值得单看。 |
| 2026-11-04 | 腾讯元宝<br>App、电脑版、网页 | 可以选 Hy4 模型 | 同一道题选的模型不同，回答不能放在一起算。没记模型的旧数据，11 月 4 日前后分开看。 |
| 2026-10-17 | DeepSeek<br>网页、接口 | 官方说网页端和接口的搜索都用自研搜索引擎，会过滤 SEO 作弊、GEO 操纵和低质 AI 内容 | 自己的文章突然从来源里消失，先查是整个网站都没了，还是只少这一篇；整站都没了，先看内容是不是批量铺的，别急着改单篇。官方没写网页端是哪天换过去的。 |
| 2026-10-17 | DeepSeek<br>网页、App | 换成 DeepSeek-V4.1-Flash-1017，官方说输出更短 | 10 月 17 日前后分开看。回答变短，点到的品牌可能变少，比之前先看回答长度。 |
| 2026-06-25 停止提问，07-26 迁走 | 文心（百度）<br>网页 | 文心一言官网 yiyan.baidu.com 关闭提问，现在打开会跳到 chat.baidu.com | 还写着 yiyan.baidu.com 的脚本和报告要换网址。7 月以前的“文心一言”和之后的“文心”分开记。 |

## 怎么看出来的

- **Kimi，2026-12-22**：Kimi 公告：“预计 24 小时内可以覆盖全量用户”。 [原文](https://www.kimi.com/news/kimi-k3-2-flash)
- **百度 AI 搜索，2026-12-13 到 12-18**：12 月 2 日到 13 日 322 条回答里 4,074 个来源，91% 带发布日期；18 日到 26 日 257 条里 4,996 个来源，只有 4% 带。两段时间都出现过的 39 个网页，之前都有日期，之后 38 个没有。12 月 30 日打开百度结果页复看，4 条回答 71 个来源里 4 个带日期。AskCrawl 实测。
- **DeepSeek，2026-12-08 到 12-18**：12 月 2 日 328 条回答里 4,340 个来源，52% 带序号；18 日起 99%（129 个里 128 个）。两段时间都出现过的 68 个网页，25 个从不带变成带，没有反过来的。AskCrawl 实测。
- **DeepSeek，2026-12-14**：官方更新日志：“官方网页端、APP 与 API 模型已同步变更为新模型”。 [原文](https://api-docs.deepseek.com/zh-cn/updates/)
- **DeepSeek，2026-11-13，联网搜索**：官方更新日志：“打开 deepseek_web_search 工具后，模型可根据提问自动发起网页或图片搜索并附引用作答”。 [原文](https://api-docs.deepseek.com/zh-cn/updates/)
- **腾讯元宝，2026-11-13**：App Store 版本说明：“商品推荐展示升级，多款商品集中呈现，浏览对比更方便，点击即可直达商品列表页”。 [原文](https://apps.apple.com/cn/app/id6480446430)
- **千问，2026-11-11 和 11-16**：千问官方 11 月 11 日宣布 App 接入预览版（北京商报报道）；阿里云模型发布记录：“该模型已于 2026 年 11 月 25 日下线，原模型 ID 的请求自动路由至 Qwen4-Max”。 [发布记录](https://help.aliyun.com/zh/model-studio/newly-released-models) · [北京商报报道](https://m.21jingji.com/article/20261111/herald/dd518ec107983b77da1379529bcb921b.html)
- **元宝搜索（腾讯），2026-11-11**：腾讯新闻刊载的发布稿。 [原文](https://news.qq.com/rain/a/20261111A09JD100)
- **腾讯元宝，2026-11-04**：腾讯发布稿；iOS 2.92.0 版本说明写着“Hy4 模型上线”。 [原文](https://news.qq.com/rain/a/20261104A074Z600)
- **DeepSeek，2026-10-17，自研搜索**：官方更新日志：“针对 SEO 作弊、GEO 操纵和低质 AIGC，我们通过严格的识别机制进行过滤”。 [原文](https://api-docs.deepseek.com/zh-cn/updates/)
- **DeepSeek，2026-10-17**：官方更新日志：“官方网页端与 APP 模型也已同步更新至新版本”。 [原文](https://api-docs.deepseek.com/zh-cn/updates/)
- **文心（百度），2026-06-25 停止提问，07-26 迁走**：媒体转述的停用说明；12 月 26 日实际打开，跳到 chat.baidu.com 的“百度文心助手”。 [原文](https://finance.sina.com.cn/tech/digi/2026-06-25/doc-inieqwta2511877.shtml)

## 自己怎么查

DeepSeek 来源网址带序号这条，用下面几行就能把网址还原：

```python
import re

def clean(url: str) -> str:
    # https://example.com/a#1 → https://example.com/a；https://example.com/a#top%231 → https://example.com/a#top
    return re.sub(r"(?:#|%23)\d+$", "", url)
```

想知道自己盯的平台变没变：同一批题，隔几天原样再问一次，先比来源个数、带不带日期、有没有商品卡这些**格式**，再比品牌。格式突然整批变，多半是平台改了；只有个别题变，多半是回答本来就在变。

[AskCrawl](https://www.askcrawl.com/zh/) 用一个接口拿豆包、DeepSeek、元宝、千问、Kimi、文心等平台的真实回答、来源和商品卡，平台改版由我们跟着改。[看支持哪些入口](https://www.askcrawl.com/zh/engines/) · [中文 GEO 监测接口](https://www.askcrawl.com/zh/geo-monitoring-api/)

## 发现了别的变化

开一个 [Issue](https://github.com/askcrawlhq/china-ai-changelog/issues)，写上平台、哪天看到的、前后各一张截图或一段原文。核实后加进来，注明是你发现的。

## English

Dated changes in Chinese AI assistants (DeepSeek, Yuanbao, Kimi, Qwen, Baidu and others) that affect anyone tracking AI answers. The CSV has English columns.

| Date | Platform | Change | What to do |
|---|---|---|---|
| 2026-12-22 | Kimi | K3.2 Flash launched, Kimi's first Flash model | Record which mode each answer used and keep data from before 22 December apart. |
| 2026-12-13 to 12-18 | Baidu AI Search | Most sources in Baidu's AI answers no longer carry a publish date | Break any content-freshness trend here. Record a missing date as missing, not as old content, and leave it out of averages. |
| 2026-12-08 to 12-18 | DeepSeek | DeepSeek source URLs now end with an index such as #1 | Strip a trailing #number (or %231 after an existing anchor) before you match or de-duplicate URLs. |
| 2026-12-14 | DeepSeek | Web, app and API all moved to DeepSeek-V4.1-Flash-1214 | Break your trend line here. The API model name stays deepseek-flash, so log the date yourself. |
| 2026-11-13 | DeepSeek | The official API can now search the web and cite sources | Keep API answers apart from app and web answers, and log whether search and thinking were on. |
| 2026-11-13 | Yuanbao (Tencent) | Yuanbao app groups products together and links to a product list page | Re-check parsers that expect one card per paragraph; the link is a list, not one product. |
| 2026-11-11 (app), 11-16 (API) | Qwen (Alibaba) | Qwen4-Max preview reached the Qwen app's Qwen Go! mode; the official API then added qwen4-max | Log whether an app answer used Qwen Go!. API calls to qwen4-max-preview have been answered by qwen4-max since 25 November, so split data there. |
| 2026-11-11 | Yuanbao Search (Tencent) | Tencent opened Yuanbao Search (so.qq.com) with AI summaries and an AI mode | Treat it as its own surface, separate from the Yuanbao app and website. |
| 2026-11-04 | Yuanbao (Tencent) | Yuanbao added the Hy4 model | Record the model for each answer; split older data at 4 November. |
| 2026-10-17 | DeepSeek | DeepSeek says web and API search both run on its own engine, which filters SEO spam, GEO manipulation and low-quality AI content | If your pages vanish from sources, check whether the whole site is gone before you edit a single article. |
| 2026-10-17 | DeepSeek | Web and app moved to DeepSeek-V4.1-Flash-1017, with shorter output | Compare answer length first: shorter answers may name fewer brands. |
| 2026-06-25, moved 07-26 | ERNIE (Baidu) | Baidu closed yiyan.baidu.com; it now redirects to chat.baidu.com | Update any script that still points at yiyan.baidu.com. |

## 引用

数据可以自由使用，注明“AskCrawl 国内 AI 变化日志”和链接即可（CC BY 4.0）。
