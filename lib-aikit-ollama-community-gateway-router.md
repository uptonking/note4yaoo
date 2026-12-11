---
title: lib-aikit-ollama-community-gateway-router
tags: [gateway, large-language-model, litellm, new-api]
created: 2026-01-21T04:21:57.290Z
modified: 2026-01-21T04:22:29.956Z
---

# lib-aikit-ollama-community-gateway-router

# guide

# draft
- 渠道列表
  - 首先按优先级排序，其次按权重排序(目前是按添加顺序排序)

- 模型列表界面，支持调整用户分组的展示顺序

- 刷新页面会使系统崩溃429，待排查是前端问题还是后端问题
  - 复现步骤: 快速连续多次刷新任意页面如 http://localhost:4090 

- admin配置模型名映射后, 使用token的用户的日志名应该显示别名，而不是原始名称

- 日志记录
  - 搜索支持模型名模糊匹配
  - 支持按session id搜索， 可参考各种chat viewer的设计

- load-balancing
  - 优先级和权重分开设计显得繁琐
  - 可支持小数如50.8， 整数部分是优先级，小数部分的权重用来负载均衡

- ai-provier-issues
  - mistral api转换为 claude api 时, 出现异常 Expected last role User or Tool (or Assistant with prefix True) for serving but got assistant
  - 字节火山: [Transformer maxtoken field ineffective for Volcengine API with DeepSeek-v3 model ](https://github.com/musistudio/claude-code-router/issues/213)
    - The maxtoken transformer field in the configuration does not work properly when using the Volcengine API with the DeepSeek-v3 model, resulting in API call failures. However, the same configuration works correctly with the DeepSeek-R1 model.
    - 👀 仅deepseek-v3.2存在此问题, glm-4.7正常

- payment
  - 支付系统接入ldc
# ai-providers-devops
- 当2api失效时，先不要怀疑是软件没更新或平台故障了， 先去主流论坛/交流群看看是否有同样问题，可能就是风控严格了
# new-api
- 容易自动退出登录，然后点击再次登录会提示 Request failed with status code 429
  - 本地 和 云端 部署都会碰到此问题

## docs

- Multi-machine deployments must use the same database and the same SESSION_SECRET. Redis may be shared by all nodes, deployed independently per node, or omitted
# donehub/one-api
- anthropic-api
  - 有的中转站的claude反代出的api配置参数有差异， 不能走donehub的再次转发，如uu6， 但大多数中转站反代出的没问题

- openai-api

- codex-cli的渠道接入很简单, 类型选custom， 添加模型名即可, 不需要开启 v1/responses 

- there is no configuration option to enforce max context length
  - While there is a `ContextLength` field in the ModelInfo struct (model/model_info.go:12), it is only used for informational/display purposes in the web UI - it does not enforce any validation.

- exceeded retry limit, last status: 429 Too Many Requests 频繁出现问题，但无法确定哪个channel/provider
  - 因为频繁出现，说明优先级和权重高, 缩小范围
  - 然后可以观察api的使用记录，观察哪个权重高的api没有出现在使用记录中，说明这个渠道出现了问题
  - 最后可以让agent排查日志，锁定channel id

- 
- 
- 
- 

## 🔠 prompts

- project `done-hub` in current folder implements a openrouter-like llm gateway that supports to input different llm providers/channels and expose one unified llm api for users. 
- it is running locally by `./dist/one-api --config config.yaml` on my mac. the log is at folder `~/Documents/runlog/donehublocal` .

- done-hub also supports to transform llm response format between openai/claude/gemini compatible api.
- several minutes agon, i configured a channel 74(named cline_gateway__yaoo) that itself is openai-compatible api. and i use it in claude-code cli by `http://localhost:4090/claude`. but claude-code does not work. i backuped the log at `~/Documents/runlog/donehublocal/channel74`.

- 
- 
- 
- 

- several minutes ago, when when i use llm api, the error is

- please analyze related logs and code, explain to me the reason and how should i configure the api channel

- 
- 
- 
- 

# new-api

# cliproxyapi

- codex oauth 在firefox浏览器登陆第2个账号时，无法触发回callback, 但在chrome浏览器可以
# discuss-stars
- ## 

- ## 

- ## [CC Switch 在Claude Code里用gpt，如何使用xhigh的思考 - LINUX DO _202604](https://linux.do/t/topic/2054991)
- 

- [CPA使用gpt-5.4(xhigh)问题 - LINUX DO _202603](https://linux.do/t/topic/1783205)
- cpa里面的写法是gpt-5.4(xhigh)，cherry studio里面的写法又是另一种

- ## [聊一聊信息渠道，我觉得我自己很信息茧房 - LINUX DO _202604](https://linux.do/t/topic/2054193)
- 常用的信息获取渠道
  - telegram + 极搜：我觉得很难用，搜片都搜不到契合的，要翻几页来筛选，总是搜出搜一些无关紧要的聊天记录。还有TG上要么是骗子、要么是二道贩子，想找点儿一手的信息很难
  - Twitter：Twitter上的搜索功能更是:poop:，和我用过的所有产品搜索功能完全不一样，就感觉像是它不想让你搜索一样，给出的信息总是很少、无关、全是颜色广告
  - Linux.do：我自己最爱的信息获取渠道了，获取一手的教程很方便
  - NodeSeek：第二喜欢的信息渠道，交易和教程
  - V2EX：学生时代爱上，做产品经理了就远离了，现在偶尔看看大家关于技术的一些思考
  - 酷安：找玩机教程，偶尔用用
  - yandex：搜破解资源（软件、影视）
  - 常见信息渠道就不说了（Google、Reddit、国内社媒…）
  - 再补一个：ChatGPT、Claude直接搜不同国家的Linux.do、V2EX类似网站，打开网页翻译，看其他国家的人在聊什么
  - 我自我感觉检索信息的能力还行，但最近多次想找一手信息源、一手渠道买东西，屡屡碰壁，真是给我心态搞崩了，才发现自己的信息检索能力大概是存在问题的。
  - 例1：闲鱼上有 “cursor 500次” 的卖家，上个月只有一家，最近很多都出来卖了，我猜想是有渠道扩散了，并且价格比上月翻倍，我自己每天都在用，因此想找找源头看能否稳定、价格合理的购买自用，但无论如何搜，都找不到。
  - 例2：前几天传的沸沸扬扬的GPT 2大源头渠道，我都是消息流传到V站后，我才知道，并且发现很多人都悄悄的用（二手转卖），这说明：一手信息是不会在站内流通的，站内的人知道也不会出来讲，但他们是如何知道的呢？
  - 我感觉绝大多数信息都是开源的，但就是检索不到。我的问题就是：如果提高自己的信息检索能力，从而找到一手信息源？

- 你举例都是灰产信息呀，流出越快，死得越快；主导世界的可能是黑暗丛林法则，那么意味着，我们始终都在茧房里，在一个自己觉得自洽的叙事里。对我而言，有限的信息就够了，我可以不停地挖深呀。挖久了，对其他人来说就是茧房了。

- 你的身份是一个pm, 关注的领域应该是流量和产品。互联网每天都有爆炸量的信息，就像美国抓马杜罗，这些信息你也想获得一手吗？信息差一直都会有，但是能拿到你关注领域的信息不就够了吗

- 很直白的讲，你陷入思维的误区了。信息不是开源的，信息被隔离在每座孤岛。与其找信息，不如找孤岛

- 去telegram各种群聊去找一手信息，成本就是时间，从大量闲聊的垃圾信息中找有价值的即时信息

- telegram 上的搜索 bot 我一个都不用，用google site:t.me 都比那些 bot 好用

- 佬可以使用下 grok 搜索渠道能力拉满，薅的 grok heavy ，一共 12个 agent 给我搜信息，爽的很

- 极搜的检索我感觉是最急眼的，感觉除了片基本上搜不到啥，也没找到过真正好用的电报搜索引擎

- 在目前的社会格局下 信息差和钱直接挂钩 你要别人的信息渠道 等于直接问别人要他的底裤

- 我来起个头，我在百度、阿里都做过搜索。 今年因为用 Grok 然后开始了解 ai 世代的搜索工具，tavily、 exa.ai、parallel、you，每个都测试了噪声、准确度。发现 Grok 搜索能力无与伦比。 我能搜到美国人的家人、门牌号、住址；可以搜索初中群里大家联系不上的同学读书、工作的轨迹。
  - 我就决定疯狂地研究 Grok，哈哈，GPT、Claude 再智能，只要 web_search 没有 Grok 好，也无法准确感知当下的问题，现在我们在 期货 的交易中使用，结合 polymarket 可以更快地感知到价格的变动。
  - 我做了监控的网关，从春节开始一直迭代～昨天又测试了历史数据清洗，绑了银行卡，测试了开销，发现 三个小时烧了 400 刀，现在问题是准确搜索的效用很大，但是代价很高～
  - 要么增加投产比，要么降低搜索的成本。

- 如果要深挖，我目前的方法是用grok+解限词这种搭配，目前grok的检索能力还是很不错的，很容易出现自己想要的东西，就是得研究解限词。平时资源获取啥的就只能自己慢慢找了，没有特别好的方法，要么就是用AI代替你的手动时间

- 当大家发现 Grok 好用，grok2api 很多人部署了，马斯克就下手了。先是图片不能生成了，前几天大范围 429，今天只有 fast 可以用了。 信息差曝光越快，死得越快，一有注册机，基本就活不久了。

- 挖信息很浪费时间，我自己的感触：最近在家没上班每天都会蹲各类羊毛，但是薅到了其实也没多大价值，掉的也快，和上班差不多，精力换渠道罢了

- ## 建议 AI 大厂的模型接口加个签名字段吧，输出的内容可以快速验证来自官方。这个不仅是防中转站作弊，还可以有更多用途。
- https://x.com/jolestar/status/2029949873869705608
  - 再进一步，让用户也生成 keypair，给 prompt 带个签名，这样 api key 也可以干掉了，还更安全。
- 效率问题。apikey的效率比非对称签名验证要高非常多。不管哪种，走中转，实际上中转就已经能够解开了。
- 让 AI 大厂新增 GPU 服务器处理非对称密钥的解码， 估计人家不太愿意哦

- 即便如此也挡不住官方降智

- 只要是前端，基本上都可以逆向出来，只是难与不难而已

- https://x.com/geniusvczh/status/2030083754509959545
  - 不太行，因为AI说话是streaming，现在的签名算法不可能做到一边stream一边签，因为这是一种安全上的缺陷
- 最后加个 chunk 带上签名也也行呀

- streaming 输出是按 chunks 来，每个 chunk 签个名似乎也可以。

- chacha20不就行了。能解密出来的一定是用密钥签出来的
  - prefix不变第二天就被攻破了
- 有ecdh算法保证

- 可以签，   rsa 非对称加密 典型问题。但是都是中间站了， 那中间人攻击 ，官方说你咋不直接买我订阅 或者 买token

- 可以在模型生成token的那个层做标记，有对应的论文
# discuss-donehub/one-api-news
- ## 

- ## 

- ## 

- ## 
# discuss-donehub/one-api-roadmap
- ## 

- ## 

- ## 

- ## 
# discuss-donehub/one-api-issues
- ## 

- ## 

- ## 

- ## 

- ## [请求增加文心一言的联网参数web_search透传 · Issue · MartialBE/one-hub _202504](https://github.com/MartialBE/one-hub/issues/671)
  - 文心一言的联网功能都没有效果，在lobechat上面打开联网功能无效，在客户端直接使用文心一言的key有效

- [请问智谱怎么开启联网？ · Issue · MartialBE/one-hub _202401](https://github.com/MartialBE/one-hub/issues/82)
- 现在可以直接在渠道中配置插件信息了， 目前支持智谱 和 qwen的插件配置
  - 不过 智谱的API设置web_search好像有点问题，开启和关闭没区别，并没有进行联网。 它的知识库 是可以使用的。

- [接口更新 · Issue  · MartialBE/one-hub _202408](https://github.com/MartialBE/one-hub/issues/321)
  - 希望添加是否开启web_search联网，质谱的glm-4-alltools模型目前无法调用工具
- 这个鬼模型这么贵的吗，调试几下，我20大洋没了， 对接不起

- ## [codex app接入 glm-4.7 · Issue · deanxv/done-hub](https://github.com/deanxv/done-hub/issues/43)
  - 提示这个：stream disconnected before completion: failed to parse ResponseCompleted: missing field id

- ## [[Feature Request] Response API · Issue · MartialBE/one-hub _202511](https://github.com/MartialBE/one-hub/issues/868)
  - 提供对外的 Response API 接口。现在只能将上游的转为 ChatCompletions 接口。
- 现在 Codex 中使用，报错如下： stream disconnected before completion: failed to parse ResponseCompleted: missing field `cached_tokens` 

- 最新版渠道设置最下面有相关设置

- ## [有些渠道报错不会切换到低优先级渠道，比如429、504 · Issue · MartialBE/one-hub _202411](https://github.com/MartialBE/one-hub/issues/410)
  - 有时候高优先级的渠道返回错误，比如429、504等，会直接返回错误而不会切换到低优先级渠道

- 429 错误是可以重试的， one hub的重试机制是，将高优先级渠道 全部重试完毕，没有可用的情况下，才会流向低优先级，
  - 比如你重试设置3， 2优先级有4个渠道 1优先级有1个渠道， 那么除非 2优先级全部失败或者被冻结，不然永远不会重试到1优先级。
- 400错误，除了渠道类型是Claude以外都不会重试， 因为 400错误一般都是用户请求参数有问题，没有重试的必要。 而Claude重试，是因为 Claude 余额不足返回的也是 400错误，所以需要重试。

- ## [功能：需要支持内容审计，将外发及AI响应的内容记录下来 · Issue · songquanpeng/one-api _202405](https://github.com/songquanpeng/one-api/issues/1440)
- debug模式有日志，可以发es分析。不过debug会影响性能
  - 环境变量DEBUG=true开启，DEBUG=false关闭

- 我感觉内容审计放在应用端做比较好，让one-api更加纯粹一点

- 这个有隐私问题，建议放到网关层

- 自写渠道，加上百度文本审核
  - 我可能是需要的，我自己写了渠道，支持了语音生成，bert-vits2等，或者其他get post都可以兼容，但是这语音生成有好有坏，怕被拿去干坏事，了解一下5s的音频gpt-sovits就可以克隆音色了
  - 因为我要接入自己的tts api（vits-simple-api），然后看了one api的项目代码，发现有基本的支持，我寻思着得知道发过来的请求是啥，才能针对的截取要的进行返回
  - 就是我通过oneapi的tts调用路径，调用到我的渠道，然后那个渠道再调用一次token计费渠道，再返回音频，上面的截图是token计费渠道的代码
# discuss-donehub/one-api-internals
- ## 

- ## 

- ## 

- ## 

- ##  `$.parameter.cbm.max_tokens` value must be less or equal than 16384

- option 1: `{"remove_params": ["max_tokens"]}`
  - This deletes the `max_tokens` parameter from the request body before sending it to your custom OpenAI-compatible API.
  - If the provider API has a default `max_tokens` value when not specified, this would use that default instead of whatever Claude Code sends.
  - Some APIs might reject requests without max_tokens specified

- option 2: `{"overwrite": true, "max_tokens": 16384}`

- `max_tokens` is the maximum number of output tokens (completion tokens), NOT the total context length.

- [AI_APICallError: `max_tokens` must be less than or equal to `16384` · Issue · anomalyco/opencode](https://github.com/anomalyco/opencode/issues/1000)
  - It looks like groq currently only supports a max of 16384 output tokens. I can't seem to go higher in their playground. 
# discuss-new-api-xp
- ## 

- ## 

- ## 

- ## i am using self hosted new-api project to manage multiple coding-plan/llm-api-providers so that i can use all models with a single api. 
i have a channel provider pA that has rpm limit to 3, it provides deepseek-v4.1-flash, deepseek-v4-flash.
i have a channel provider pB that has rpm limit to 20, it provides deepseek-v4.1-flash.
pA and pB both have deepseek v4.1 flash model, i want to use pA as many as possible because the pA provider is cheaper, when pA reaches rpm limit, then use pB, then when pA rpm limit is gone, use pA again. the general goal is to use pA first.
Is it possible to achieve it?  do i need to disable request Affinity for provider channel?
Analyze related code/config, then explain to me the possibility and then tell me step-by-step step how to do it in the webapp of new-api.

- new-api natively supports this behavior through its Priority-based Routing combined with its Automatic 429 Retry mechanism.

- When pA reaches its 3 RPM limit, upstream responds with HTTP 429 Too Many Requests.
  - If RetryTimes >= 1, new-api catches the 429, increments the retry counter (retry = 1), and queries the next priority tier (sortedUniquePriorities[1]), which is pB. The request is seamlessly handled by pB without returning an error to your client.
  - Every new request received from a client starts with retry = 0.
  - The next request will attempt pA first. If pA’s 1-minute window has reset, pA succeeds. If pA is still returning 429, it retries to pB again.

- Do You Need to Disable Request Affinity?
  - yes
  - when session/channel affinity is active, any successful upstream response records the channel ID into cache for that session.
  - If Request Affinity is enabled and matches your requests: when pA fails with 429 and falls back to pB (which succeeds), RecordChannelAffinity saves pB as the preferred channel for that session.
  - Subsequent requests will check GetPreferredChannelByAffinity at retry = 0 and lock directly to pB, bypassing pA completely until the cache TTL (default 1 hour) expires.

- Disable Auto-Ban on pA
  - By default, channels have Auto Ban enabled. If upstream returns an error body containing keywords like "quota" or if 429 is treated as fatal, pA could be automatically disabled
  - turn OFF "Auto Ban" for channel pA, ensuring it stays permanently active to handle requests as soon as its RPM window reopens.

- 
- 
- 
- 
- 
- 

# discuss-new-api-issues
- ## 

- ## 

- ## 

- ## 
# discuss-new-api-spec/format
- ## 

- ## 

- ## 

- ## 🧩 [深度解析 AI API 里的 `/v1/messages` 、 `/v1/chat/completions` 、 `/v1/responses` ：这些后缀到底是什么，为什么要这样设计？ - LINUX DO _202606](https://linux.do/t/topic/2306861)
  - 打算从协议的设计、GPT 规范的演进，以及工程和主流厂商的不同角度，基于我的理解，解释 API 这个路径到底是什么，以及为什么我们这么写这个东西。
  - /v1/chat/completions 的核心是 messages 数组和 choices 返回值。
  - /v1/messages 的核心是 Anthropic 风格的 message 对象、content block、stop_reason。
  - /v1/responses 的核心是更通用的 input、output、items、tools、stateful response。
  - Gemini 的 models/{model}:generateContent 则是 Google API 风格：对某个模型资源执行 generateContent 方法。

- /v1/completions
  - 早期的大语言模型是文本补全类型，用户传入一段 prompt，然后让模型继续补全。
  - 这里有一个弊端，就是模型需要通过输入的文本来猜测哪一部分是系统发出的，哪一部分是用户的输入，这时就给了破限更多的机会。
  - 还有一个问题就是，你对话的历史不能结构化的输出。所有的上下文都在这整个输入中。当遇见了工具的调用，或者说多模态（比如视频、图片、声音的输入）时，就很难优雅地进行沟通。

- /v1/chat/completions 是过去几年最重要、最广泛兼容的 LLM API 协议。
  - 从一个整体的 prompt 输入变成了一个可以结构化进行处理的消息数组。

- OpenAI-compatible 的兼容程度有层级
兼容 OpenAI API，通常至少意味着它支持：
POST /v1/chat/completions
model
messages
temperature
max_tokens 或 max_completion_tokens
stream
choices[0].message.content

但不一定完整支持：

tools
tool_choice
parallel_tool_calls
response_format
JSON schema strict mode
vision input
audio input/output
logprobs
reasoning tokens
cached tokens
streaming tool-call delta
structured outputs

所以兼容可以分层理解：

Level 1：普通文本聊天兼容
Level 2：支持流式输出
Level 3：支持函数调用 / 工具调用
Level 4：支持结构化输出
Level 5：支持多模态输入
Level 6：支持复杂 agent 事件流和状态管理

- /v1/messages，Claude 的消息协议
  - Claude 的 system 通常是顶层字段， 而 OpenAI 则是将其设为了普通消息数组中的一个 role。
  - Claude Messages API 的内容可以是字符串，也可以是 content blocks。例如文本、图片、工具调用结果等都可以作为不同 block 表达。

- /v1/responses 则给出了更现代化的统一接口。
  - Responses API 中设计了一套更通用的数据结构，用于包含各种文本工具调用、工具返回的结果以及一些状态信息等，让这个内容更加抽象和宽广。
读取图片
处理音频
查询文件
搜索网页
调用函数
使用代码解释器
调用 MCP 工具
维护服务端上下文
输出结构化 JSON
返回推理摘要
产生多个中间事件

- Gemini models/{model}:generateContent
  - 反映的是对某个模型的资源执行内容的生成方法，而不是访问某一个服务。
  - Gemini 通常使用 contents、parts 这类结构，而不是 OpenAI 风格的 messages。

- /v1/embeddings 向量接口
  - 作用是把文本变成向量。它常用于：

语义搜索
RAG 检索
相似度匹配
聚类
推荐
去重
分类

- /v1/models 通常用于列出可用模型或查询模型详情。

- 流式输出也不是统一格式
# discuss-chat-mirror
- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## [请问最近还有什么在维护的 ChatGPT 网页端共享/镜像方案么？ - V2EX _202607](https://v2ex.com/t/1227501)
  - 家里四五个人的多台设备都会用 ChatGPT ，多设备登录担心封号。
  - 想要隔离不同人的对话记录。
- 初步调研了几个方案：
01. 开源方案 chatgpt-web-share PandoraNext chatgpt-next-share 都是多年未更新
02. PandoraHelper 的 wiki 页面注明 “目前 ChatGPT 相关功能不可用”
03. 闭源方案 xyhelper/chatgpt-share-server-deploy 和 jurieo/chatgpt-share-web 镜像在更新，但都需要付费使用
04. xyhelper 推荐“流量小或者小团队自用的，可使用蟑螂 v1”，但 cockroachai/cockroachai docker 镜像部署中的 xyhelper/cockroachai 镜像也已经两年未更新
05. chat2api 之类的 web2api 多处看到反馈说容易封号/降智

# discuss-2api-devops
- ## 

- ## 

- ## 

- ## 

- ## 

- ## [【警告】不要随便分享你的 cline 官key - LINUX DO _202610](https://linux.do/t/topic/3045794)
  - 昨天想起 cline pass 订阅很难跑完就分享了一下 key，昨晚看的时候还是正常的，今天上 cline 一看积分超额了。
  - 新弄了一个 key，让 DeepSeek 查了一下有坏人跑非 cline pass 模型
  - 注意了，直接分享你的 cline 可以基本可以控制你的账号，以下是排查出来的能力
  - 我已经删号了。积分超额还能删号，能接受。

- 群众里面有坏人啊，看来要分享还得是套一层 newapi 或 sub2api

- 是的，所以 OpenRouter 好像近期才把 API Key 的限权限设置管理起来

- 不是有 hub 站么…

- ## [[已失效]基于X-Codex-Turn-State绕过429与降智(CPA插件) - LINUX DO _202609](https://linux.do/t/topic/2919611)

- ## [开源共建. 虚拟机内核 claude codex to api. 全新架构. 防封. 一共测废了10+max 20个pro账号 - LINUX DO _202609](https://linux.do/t/topic/2910046)
  - 采用独家 console api. setup token 转换为 console 可用 api. 取代 oauth 获取的 at rt. 让 claude 认为你是 console api. 而不是 oauth.
  - 虚拟机采用 docker / 真虚拟机.
  - 拟真物理机指纹.— 欢迎提供方案，现在物理机指纹是在攻克的问题.
  - 虚拟机内使用 claude code 原生 subagent 转发。最大支持 20 并发.
  - 用户请求 —> 协议清洗 —>/v1/messages—> 接入 claude code subagent—>tcp 转发 —>console api endpoint.—> 透明转发给用户.
  - 遥测全量发送，让 claude 认为你是完全独立的电脑并且无其余特征.
  - https://github.com/dofastted/vm2api

- ## [cpa / sub2api 怎么做好安全管理防患于未然？ - LINUX DO _202608](https://linux.do/t/topic/2722451/3)
  - 由于好多人有 cc, codex 订阅转 API 的需求，所以会直接把账号添加到 cpa 和 sub2api ，但是这俩放到公网会一直被扫，大家有没有防护经验？（假如开了 cf tunnel access 邮箱验证还能访问 api 吗？）

- 关闭 IP 访问，只开启域名访问。我这样做，后台没看到有登录记录。

- 用 OpenResty 或者 Nginx 进行本地反代，白名单访问制度，只有指定 IP 或者域名可以指向容器就行了。
扫端口的基本都是按 IP 来扫，你套个 CDN 域名可以解决大部分问题

- 试过才知道，一般都是给自己加白的

- ## [一个不做中转就没必要了解的焚绝 - LINUX DO _202607](https://linux.do/t/topic/2548075)
- 目前oai和a/对中转的ip都有进行检阅
a/没办法只能上家宽
oai目前是比较宽松的
但是当量达到一定级别以后
- 你的ip会被封禁，只要你这里的号池补号了，就会立马401被下线
目前解决方案是，ovh等独服，都有提供ipv6
只需要把号池出口的代理绑定到ipv6即可
v6封不完

- 直接按照v6前缀封那不就寄了吗？
  - 目前来看，还没有这么做，主要是加代理以后，多了一层网络，延迟又更大了

- 到多少量会被封禁啊 累计的还是短时间内并发？
  - 我是差不多到30B左右，总的

- ipv6虽然一个/48段很多IP, 你能想到, 对方也很清楚, 不封你ip, 直接封你的asn, 嘿嘿

- ## [If you pay for OpenCode Go, 12 of 15 models break on follow-ups. Here's why superior LLMs were having errors. : r/opencodeCLI _202606](https://www.reddit.com/r/opencodeCLI/comments/1uco67e/if_you_pay_for_opencode_go_12_of_15_models_break/)
  - If you're on the OpenCode Go subscription and use anything besides Qwen, you've probably hit this: Turn 1: You ask something. It answers. Turn 2: You follow up. HTTP 400. "The reasoning_content in the thinking mode must be passed back to the API" The Go model list has 15 models. 12 of them - DeepSeek V4 Pro/Flash, Kimi K2.7/K2.6, GLM 5.2/5.1, MiMo V2.5/V2.5 Pro, MiniMax M3/M2.7/M2.5, all produce reasoning traces. Every one of them needs that field present on every assistant message in history. OpenCode strips it. Qwen 3.7 Max/Plus/Plus is the only one that doesn't hit this because it doesn't expose reasoning in the API at all.
  - So if you're paying for Go and using anything other than Qwen, multi-turn conversations are basically broken.
  - DeepSeek's docs say it straight: "Between two user messages, if the model performed reasoning, the intermediate assistant's reasoning_content must be passed back to the API in all subsequent turns."
  - Three PRs tried to fix it in OpenCode. None went through. The field is non-standar, OpenAI's spec doesn't include reasoning_content, so every tool in the chain just drops it.
-  The reason you haven't hit it is almost certainly session length and tool usage pattern. The requirement only triggers when the model performs a tool call between two user messages. Casual back-and-forth without heavy tool orchestration won't reproduce it. The moment you run 5+ parallel subagents delegating tools across turns , which is not how most people use OpenCode, it starts failing constantly.

- ## [codex风控升级！CPA作者连更3版 - LINUX DO _202606](https://linux.do/t/topic/2283110)
  - 昨天L站已经有佬发现了OAI的风控逻辑。我总结下就是 封了的会话会污染下一个账号。 昨天在 填充优先 + 会话粘性 的情况下一瞬间风控了3个号。
  - 具体操作是： 3个号刷新了有额度，打开原来 G的会话要求继续。 前几次请求是正常的，30秒后眼睁睁看着3个号 G了。
  - 这种风控策略 意味着 即使我正价开pro，踩到G的会话依旧账号就没了。
  - 因此目前的应对： 填充优先 + 会话粘性+ 前端会话G了直接新开会话
  - 而昨天也在考虑要不要把CPA换了，sub2api有额度管理。但是在github上冲浪时发现了CPA已经有大佬提了pr，是为了解决这个问题的，就一直在跟踪。
- 为啥不直接轮询+会话粘性，一直没有过问题。
  - 就这样配挂了一半的号

- ## [深度好文——一篇文章说明白OPENAI的风控黑盒机制 - LINUX DO _202606](https://linux.do/t/topic/2279952)
- 本人使用GPT两年以上，订阅过plus，business，Pro 5x，Pro 20x。试过至少6个不同的IP，折腾过无数次，被风控的经验丰富。希望本文可以为大家提供一些关于OPENAI风控的思考，减少重复与杂乱的数据使得大家眼花缭乱
- 风控解析————什么可能决定你是否被风控？
其实很简单，无非分为两类。一种是行为特征，一种是背景特征。前者指的是用户在使用中的行为特征，后者指的是用户在使用服务的非行为背景信息。我们来举例：

行为特征：
如短时间大量并发，咨询有关敏感信息与违规信息，多端同时大量使用，单次对话复杂度过高(常发生在Pro Extend Thinking的复杂对话中，指的是5.4超过2小时，5.5超过1小时的高负载任务)，新注册帐号，支付方式，支付地区等等

背景特征：
如IP纯净度较低，机器和浏览器曾被标记过，地区与时区泄露，DNS泄露，空白浏览器指纹等等

- 风控解析————我怎么知道我被风控了？
对大众来说，绝大部分情况下的风控表现为降智。模型被路由到了低级模型。包括但不限于thinking模型不思考，Pro模型未显示Pro thinking或直接不思考，emoji的明显增多，询问模型给出的低级模型回答。但在近期风控的表现有了明显改变。一方面表现在heavy thinking的思考时长缩短，但juice值不变。因LLM本身缺乏鲁棒性所以难以量化智力，不做评价。默认认为thinking模型并没有向以往一样直接不思考，而是表现在Pro模型不思考。但也有可能是近期本人并没有遭遇严重风控所导致的。

还有一种风控表现为明显的提示或拒绝服务，这种主要是由于用户多次问答了高危问题导致的。

- 风控解析————被风控了怎么办？
我们需要具体情况具体分析。首先对于行为特征，一般静置能够有效解决问题。时间大概在12h~14天不等。对于背景特征，在解决背景特征本身的情况下，有的情况下可以即时恢复，有的也会在静置后恢复。

那有没有更快的办法呢？当然是有的。请注意，风控系统是综合的评估而不是孤立的评分。
举例：DMIT机房IP|指纹浏览器做时区和webrtc优化|因单次对话复杂度过高与并发导致pro模型路由到mini模型。
实验：
静置5h依然表现出Pro模型不思考。于是切换夏威夷家宽[qq.pw]。此时注意，本人使用的是NAT家宽，刷新出现了人机认证(此处可以体现出IP已被标记，背景特征较差)，但立刻正常。

结论：
在行为特征导致的风控情况下，除了静置[静置本身也是在行为特征上下功夫]，提升背景信息的质量也是在综合风控系统提升分数的核心。但背景信息特征并不完全取决于综合的风控值，与其本身的家宽属性也有关[可见家宽真的有用]。
[反之亦然，笔者曾经也用过这家的NAT家宽，但当时IP已经较差，被风控，加上笔者没有足够好的独立家宽VPS，静置了14天才恢复正常]。

- 关于风控的经典担心————CODEX会降智吗？
据笔者的使用体验来看，不会，但是会限速。如果您的CODEX被降智，那更多可能是普遍的bug问题而不是您的账户风险。就像Android端，桌面端，CODEX都是分开的风控体系，但也有一定的关联性。CODEX的限速表现在首字token和整体速度下降，但很难完全跟本地网络质量和服务器高载的影响因素脱离，本身这种情况也并不多见。

- 逐点剖析————行为特征
01.               单次复杂度过高：
Pro Extend Thinking的复杂对话中，具体是5.4超过2小时，5.5超过1小时的高负载任务。其实具体分为两个部分：一个是思考时长[反映的是思考token耗费]，一个是输入输出内容。为什么5.5是1小时，5.4是2小时呢？其实business的限制可以放更长一些。因为Pro订阅的模型token速度更快，business速度要慢，以及5.5的算力平台较新，token速度脱离套餐本身就更快。
01.               新注册账号：
新注册账号是典型的高风险场景。新注册帐号建议至少7天后再开付费套餐或您的背景特征较优秀，也是完全没问题，但对背景特征(如IP)的要求就较高。

01.               支付方式与地区：
低价区也是风控的高峰，但这里，OPENAI对于支付地区的权重远比支付方式要高得多。Anthropic对于支付方式和支付地区抓的都严[如果想要听后续可以出Anthropic版本]。OPENAI对于低价区的风控水平明显高于其他地区，比如土区、菲区，误杀也会显著增加。

- 逐点剖析————背景特征
01. IP质量：
这或许是全网争论最激烈的一个特征。到底要不要家宽？笔者的答案是取决于需求。如果你能接受偶尔的静置，同时并不是Pro套餐，使用率也不高或是主用codex。笔者认为一个不要太离谱的机房IP就足够，但即使网络有多个IP数据库来源也并不一定就是决定性因素。机房IP质量很好不意味着就不降智[比如邻居闹腾，被OPENAI标记等等]，机房IP差[如digital ocean，臭名昭著的IP质量]也有正常使用的情况。尽可能选择好一点的原生机房IP足矣，但不值得太多的溢价。

但，如果您是重度使用者，有pro订阅，同时对业务稳定性要求极高[毕竟您也不想着急的时候没有AI用]。我推荐您购买家宽而不是双ISP机房。一方面家宽本身的网络性质权重就较高，所以如果您的需求没有那么高，足够好的质量的NAT是可以考虑的[前提是质量一定要足够好，但实际上比较难保证，包括笔者的qq.pw，邻居闹腾，而且很多人不会保护IP]，但独立的家宽VPS或许是最终解。把其他背景特征完善，您会使用的非常愉快且稳定，全身心投入到价值产出中。

02. 机器与浏览器被标记：
这种情况其实也并不多，因为很少人使用gpt的客户端，主要还是codex居多，但codex本身并不会引起风控。解决办法是不使用gpt客户端，换用指纹浏览器。当然，如果有极致需求，也可以像笔者一样，Hyper-V虚拟机运行。出问题重新换环境。

03. 空白浏览器指纹：
该风控点不会单独作为一个拉分项，但尤其是背景特征较差情况下，新账户会显著增加风险。空白的浏览器指纹意味着高度可能的自动化脚本环境。建议如果无法改变背景特征的情况下，新的指纹先浏览一些网站，不建议一直用无痕模式的浏览器长期使用账号，否则也会累计风险。

基本上就是这些内容，笔者想到哪里写到哪里。基本也覆盖全了。如果有想看Anthropic的，笔者有空会写一篇。主要基于笔者本人的各种案例，因为两年来笔者被降智麻了。

总结OPENAI的风控系统，综合是最大的特色。无论是风控系统本身还是风控中的每个参数特征，无不是互相影响，综合决策的。没有绝对的风险，也没有绝对的安全。谢谢各位看到这里。

- dmit的ip很差吗 我扔在上面的好几个plus全都跳二验了
  - 我是64段的，可能是有差别的，但DMIT整体IP质量不高

- 毕竟大家都是各取所需，一个要token，一个要好看的ipo招股书 

- ## [开源了一个OpenAI/Codex的邮箱重新登录工具 - LINUX DO _202605](https://linux.do/t/topic/2262563)
  - https://github.com/haeyupi/relogin-mail-manager
  - 最近gpt/codex登录及其不稳定，因此需要工具进行大规模批量重登，所以relogin mail manager这个工具就孕育而生了。
  - 它从你的邮箱资料中导出Outlook/Hotmail邮箱、邮箱refresh token、OpenAI密码和手机号，然后在本项目内完成邮箱验证码读取、重新登录、token保存和可选的远端上传。
  - 项目不依赖外部邮箱池服务。所有账号资料都保存在本地 SQLite 数据库中。
  - 目前我关于cpa的已经试过，sub2api还没测试过

- ## [【HelloKimi】免费无限的KimAPI+0成本+工具调用 - LINUX DO _202605](https://linux.do/t/topic/2244578)
  - 在之前，我们已经向DeepSeek，GLM清言，甚至Steam说出了"Hello"
  - 使用了HelloTools2.0工具调用方案，Trae, CY可以正常使用。
  - 支持的模型：kimi-k2-instruct-0905 、kimi-k2-instruct 好像没有2.6

- ## 🔒 [询问关于 cpa 内自动刷新账号相关内容 - LINUX DO _202605](https://linux.do/t/topic/2111797)
  - 假期五六天没开电脑，电脑处于没关机但是也没联网的状态，cpa 内的 gpt free 账号会不会回去都失效了呢？这个自动刷新的逻辑是什么
- at没失效就没事，我在其它贴里面有说过, at（access_token）或者rt（refresh_token）失效过期这个json就不行了
  - at由rt获得，能保证登录（json能用的就是通过at调用的）
  - rt不是让json失效的原因，但是它能刷新at
- at一般14天左右（不封号情况下）
  - 主要就是不知道你没联网前是放了多久at, 没联网啥也刷新不了
  - rt在at换的时候也会换一遍，理论无过期时间

- 一个auth的rt有10天的有效期，cpa会在第5天刷新。如果你的at没过期确实能用，但是rt过期了，下个周期你就得重新授权。
  - 如果你有一批号刚好是rt刷新了之后第4天23小时59分，你在第0天关机，然后过了5天01分再开机，是有可能失效的

- cpa定时检查auth，哪个到了过期前5天之内，就用rt刷新at。你不关机cpa就会不停按周期刷。

- ## [开源一个工具-CPA-SUB2_CONV（CPA/sub2 json文件转换工具——支持压缩包） - LINUX DO _202605](https://linux.do/t/topic/2190918)
  - 一个轻量的 JSON 转换工具，用来在 CPA (codex) 和 Sub2API 两种账号数据格式之间快速互转。它支持直接粘贴 JSON、上传单个 .json 文件，或者批量上传 .zip 压缩包进行转换，并可按多种规则自定义下载文件名，适合日常账号数据整理、迁移和批量处理。
  - 支持在线使用:http://conv.wangmin.xyz

- ## [我临时修复了HelloGLM（GLM2API）的工具调用问题，现在可以小范围调用工具了 - LINUX DO _202605](https://linux.do/t/topic/2149016)
- 请问和这个 glm2api 有什么区别吗？
  - 同一个项目的不同分支，这个主要是讲究轻快灵活的临时使用，上下文短，但是有工具调用。另外那个是需要你自己获取Token，上下文长，工具用不很齐全

- ## [一键将 OpenAI账户导入到sub2api - LINUX DO _202605](https://linux.do/t/topic/1665581)

- https://github.com/WTFGEDelphia/chatgpt2cpa
  - 把 ChatGPT / Codex session JSON 转成可下载的 CPA auth.json 或 sub2api sub2api-data 的本地工具。

- ## [sub2api, newapi, 9router三个如何选 - LINUX DO _202606](https://linux.do/t/topic/2303966)
- cpa、newapi、sub2api我都用过，cpa适合个人用，分发管理麻烦，newapi是什么功能都有，但是用户体验太差了，菜单做的很复杂（上手后还好），sub2api，用户体验做的最好，菜单是最方便的，模型映射那些都可以，至于大家说的封号，我4个20x的账号都没问题，分发给朋友拼车用，妥妥滴

- axonhub有个比较好用自定义路由

- ## [newapi、sub2api、cpa 有啥区别 - LINUX DO _202605](https://linux.do/t/topic/2153855)
- cpa 能做号池管理，但没有 key 分发机制和统计功能，只适合自用。
  - new api 没法管理号池，但是分发做的好，和 cpa 互补，因此通常配合使用。但是我觉得它 UI 丑丑的，用的不多。
  - sub2api 号池管理和分发 key 都挺不错，UI 也看得顺眼，不过配置起来稍微复杂一点。听说兼容性好像没有 new api 好（常用的 codex 和 cc 这种没啥问题）。

- newapi纯中转，sub2api和cpa支持反代，而sub2api也能中转用，属于即能反代又能中转

- ## [佬友们，0成本开站的方法找到了 -- huggingface spaces - LINUX DO _202605](https://linux.do/t/topic/2139475)
  - duplicate 已有的new api
- 没真人访问就关机。然后很多限制关于使用用途上

- 确实部署在上面一会就封号了，我之前部署过cpa在这里，还没部署就报错

- ## [CPA号多应该轮询还是？ - LINUX DO _202605](https://linux.do/t/topic/2132423)
- 我有很多个free，一直是填充模式，封不封感觉和路由模式没有关系，而且我一直是同一个IP，放心大胆的用吧

- 和这个没关系，和邮箱有关系，该封就封。我一直是轮询，有的号根本没轮询到也会封

- ## [有没有大佬科普下cpa和sub2api的原理和差别 - LINUX DO _202605](https://linux.do/t/topic/2108651)
- 两个我都部署过，CPA才是更轻量那个吧，纯反代，前端都要额外配，没任何权限管理。
  - sub2api更偏企业级，前端页面和权限控制更完善，要用docker compose起PostgreSQL啥的好几个服务

- Cpa性能差劲啊，低配机配置CPA经常内存爆炸

- 佬友可以去https://zread.ai/看看，智谱搞得，对开源项目的分析质量很不错

- ## [[拙见]分享一下高速中转站架构 - LINUX DO _202605](https://linux.do/t/topic/2106032)
  - cloudflare和dnsPod都可以实现类似于cdn的效果 来源于支持一个前缀多个解析 如果用到这个功能的话我建议使用dnspad因为便宜还有短信通知
  - 如果是通过cloudflare和dnsPod实现类似于CDN效果我推荐使用dmit机器CN2GIA+9929+CMIN2…叠加 每个节点最少1-2 最好是2-2
  - 这里给大家提供一种思路, 不建议任何已经在正式运营的佬这样改(对运维能力要求还是有的!!!).
  - 上面方案使用dmit自建类cdn方案 通常也在60s左右
  - 单纯使用独立服务器+号池分离+cloudflare方案在90-300s

# discuss-ai-api-gateway/router-tips
- ## 

- ## 

- ## 

- ## 

- ## [鸡出没API一键修复工具｜无需登录直接下载 ](https://apiyh.cn/)
  - 专门为 API 中转用户设计的本地守护工具。自动检查进程、端口、路由、DNS、TLS 和客户端接管状态，找到真实原因后再执行安全修复。

- ## [中转站真的用得起吗？ - LINUX DO _202607](https://linux.do/t/topic/2518728)
  - 我试过几个中转站，充进去 100 块钱，用 Claude 的模型，基本撑不到两个小时，而且还是比较谨慎地在用。
  - 按这个花销算，如果正常高强度使用，一个月没有三四千块钱估计都下不来。
  - GPT 的中转就更让我想不通了。有这个钱充中转，难道还充不起正版的 GPT Plus 或者 Pro 吗？而且 GPT 基本也不会封号，大多数情况下就是验证一下手机号，正规充值的门槛其实已经很低了。

- 你要是选择中转站，其实可以找找gpt的低价中转，不一定非要磕死在claude

- 我周围有好几个用GPT都被封了，而且申诉还不退款，直接破大防。它是日常用，用量不大，而且没有反代那些。 

- 我知道订阅最合适，但是我①没有稳定的IP，②没有外币卡，③现在各种认证接码等太麻烦，也不太想花费精力去折腾，所以，中转就变得适合我了

- 花钱买中转和自己官网开账号的是不同的人群，需求都不一样. 比如要发票报销，不想折腾网络工具，有的人用AI能给自己创造有形的价值，这时候价格会显的没那么重要。

- gpt的话，4000刀正常按量计费走中转大概在320-640（当然都是有点卡bug的，但是目前都是这些渠道），如果这k12蹬的够快，4000刀走中转站差不多就160块钱

对于超大量的话推荐自己开，8000刀以下我都推荐中转站

claude的max我接触过的对外底价就是0.6:1，站里面富可敌国基本上都是1:1，cc有手法的推荐自己开

- 你有没有发现？越是倍率低，也就是说越是便宜的，贴近官方原价的模型就说明门槛越低，越容易直接从官方获得。常见例子来说，GPT 的倍率就远低于 claude。就是因为它的封号概率也是远低于 claude。所以中转商赚的就是这个过程的钱。只要这里有难度差的存在，就会有利润产生，也自然就会有中转商的存在

- ## [【开源推广】解决在 infinite-canvas 无法直接调用薄荷站的veo3.1做视频生成 - LINUX DO _202606](https://linux.do/t/topic/2324796)
  - 使用薄荷站本身的url请求，在infinite-canvas v0.2.4中

- ## [公司最近和AWS合作，打听了一下Claude的封号政策和降智问题，想要稳定适用的佬友可以参考 - LINUX DO _202605](https://linux.do/t/topic/2269632)
- AWS目前应该是Anthropic最大的股东了，我们合作的部门也属于是2B业务的，我感觉说法还是还是比较可信：
01.          根据AWS同事方面给的信息，Anthropic在2026年4月份坏账超过1.5亿美元，其中约70%来自中文用户或东南亚IP（主要是大量羊毛号）； 1.5亿美元，确实是这么多，我还特意确认了不是人民币，就是美元
02.          根据全球用户使用特征检测到的违规账号中，约90%来自于中文用户或东南亚IP；
03.          Anthropic的老板除了广为流传的入职过百度之外，其实也入职过阿里巴巴美国总部，但是与中方上司闹掰了，还好几次被当着众人阴阳怪气；
04.          作为美国商业公司，必须严格遵守美国政策；
05.          在AI为每个账号建立的模型中，根据用户的会话内容、记忆历史推断明显不是一个正常用户，一般中转站封号都是因为这个；
06.          Anthropic每个月会使用不同的常规智能体进行不同维度的AI自检，以不同的侧重点推理违规账号，对于MAX账号会重点监控，一旦任何账号用量或使用行为异常，会转向更高级的智能体进行分析。
07.          降智原因注意有几个：1、算力使用高峰期降智；2、中文分词器问题；3、判断用户未使用官方账号或几个大渠道的API通道；4、新模型使用了某些国产模型训练并进行灰度测试。

- 给出的稳定使用建议，就5点：
01. IP、电脑时区、操作系统语言尽量使用美区；
02. 不要使用高风险IP，不要多人共用一个IP（短时间内不同ID的会话内容推断不是同一个用户，比如语言习惯，使用环境等等）；
03. 尽量不要使用中文沟通，中文账号重点监控，但是生产的中文产物不算；
04. 开启TUN模式，并且开启全局代理，直接关掉IPv6（疑似中国用户，会使用随机的国内可直连的测试服务器作为探针，加规则也没用，很多普通用户就是这点被封了）；
05. 使用苹果和Google商店付款时，请使用相同IP，并且关闭移动网络，付完款就把APP卸载；
06. 不用使用任何反代工具，除非几个人不在同一时间使用；
07. 推荐使用Kiro，Kiro直接使用AWS组织授权，只要IP稳定就不会封号，某一个号被封了，剩余用量可转移到新号（即将支持），并且支持1M上下文，然后马上就可以支持GPT和Claude所有模型。
08. 使用AWS Bedrock服务登录Claude相关服务。

- 以上检测手段都是今年确认使用过的，并且只是其中一部分容易触发的，实际检测手段在不同时段侧重点都不同。AWS那边给我们的反馈，每个月实际都会在不同时间，使用不同方式巡检，没有太大规律。
  - 实际上只要IP稳定，不要让AI分析出你在中国，也不要用不正常的开号及充值方式（怕黑产连带封号）也是能稳定使用的。

- 下面是我自己的经历：纯中文max，梯子到处飞，和朋友一起用（朋友人在美国），没改区。两月了没封。用中文但严格固定ip，自用pro，封了。感觉看个乐吧，总结的感觉和之前大伙猜测得大差不差但是封号还是到处跑，玄学因素挺大的

- ## ✨ [【开源】做了个中转站模型批量测试工具，解决「不知道哪些模型能用以及支不支持工具调用」的问题 - LINUX DO _202605](https://linux.do/t/topic/2188147)
  - 用了好几个中转站之后，发现一个共同的痛点：就是站里有哪些模型可以用、哪些支持工具调用，完全看不出来，只能一个个试。
- https://github.com/yuanzhi-yw/model-tester
  - https://yuanzhi-yw.github.io/model-tester/

- ## [反代用 CLIProxyAPI 还是 Sub2API ? - LINUX DO _202604](https://linux.do/t/topic/1972760)
- 我记得 sub2api 有粘性会话，cliproxyapi 没有？

- ## [API中转如何让模型联网？ - LINUX DO _202605](https://linux.do/t/topic/2251944)
  - 就是自己在做一些小项目的时候，发现接入的API无法联网，无法搜索网页知识，不知道该如何解决，同样的配置放到codex里能够正常联网使用。不知道有没有佬知道该如何解决？

- 你大概说的是某些模型原生没有 web_search 能力？比如 sub2api 是可以配置给他们增加 Tavily 或者 Brave 搜索来兜底。
- 这个api搜索能力需要看官方支不支持tool调用，tool调用中有没有网络搜索

- 如果模型支持websearch 可以用reponses 透传websearch，不能的话使用自部署的searchxng，或者是api，tavily，exa，grok，brave这些。送的额度也很难用完

- 直接安装groksearch mcp就行，然后grok就使用grok2api自己组号池或者站内公益站

- ## [toolcall-gateway ：让不支持function call的模型支持function call - LINUX DO _202604](https://linux.do/t/topic/1915096)
  - 分享一个从我的web2api项目抽离出来的python库(已发布pypi)：toolcall-gateway 作用：让不支持function call的模型支持function call

- [一个普通的虚拟 tool calling - LINUX DO _202605](https://linux.do/t/topic/2256408)
  - 前几天做了一个qwen2api 的tool bridge(也叫tool bridge), 效果很不理想, 几轮对话, 就卡的没边了, 遂放弃了，今天借鉴一下佬友看看

- [「开源自荐」[AnyToolCall] 去tmd原生工具调用 | 基于提示词注入的工具调用中间件  - LINUX DO _202601](https://linux.do/t/topic/1400154)

- [Toolify——为任意LLM API添加完善的Function Calling支持 - LINUX DO _202507](https://linux.do/t/topic/797373)
# discuss-llm-api-vendor-tricks
- ## 

- ## 

- ## 

- ## [反重力每次都需要开tunel，有没有方便的方式进去 - LINUX DO _202610](https://linux.do/t/topic/2884522)
- gemini 系分流规则
  - https://github.com/MetaCubeX/meta-rules-dat/blob/refs/heads/meta/geo/geosite/classical/google-gemini.yaml

- ## [GLM 在 ZCODE 调好还是 CC 或者 CX 中好 - LINUX DO _202609](https://linux.do/t/topic/2917255/10)
- zcode 里不是有 1.5 倍额度么

基本不用考虑别的了吧

可能 harness 能力有点区别，但是差距不会太大

- 感觉 zcode 也挺好，一开始觉得简陋，但是用顺手了，都不会惦记用 claude code.
说到底 5.3 系列目前他就是个小模型，而且是落后主流一代的那种，能力有限，第三方工具能带来的也就是输出格式规范不一样吧，不值得花两倍额度用第三方工具

- zcode 有个好处就是它的远程连接功能做的很好，官方服务器中转连接稳定，移动设备上可以直接链接打开，webui 跟 pc 使用没什么区别，也可以接各种 bot, 感觉相当方便了

- ## [Grok Build 自定义API配置 - LINUX DO _202607](https://linux.do/t/topic/2612432)
- [grok build搭配CPA配置自定义模型+配置思考程度教程 - LINUX DO _202607](https://linux.do/t/topic/2564131)

- [grok配置grok build搭配CPA - LINUX DO _202607](https://linux.do/t/topic/2566278)

- ## 💡 [AI 中转站大起底：什么是中转站，倍率是什么（科普贴） - LINUX DO _202607](https://linux.do/t/topic/2504277)
- 便宜渠道的风险
01.         缓存额外价格
因为你可能现在发了一堆消息给 A 号，然后在下一次对话的时候是 B 号承接。

如果 A 号被封了，就会导致缓存无法继续命中，实际成本提高。

02. 被二次利用
因为他们接入的上游并不是中转自己，可能是别人的号。

别人发现被盗用后，可能会开启截留数据。

甚至这个上游本来就是为了数据做的蜜罐，而你就是被坑骗的用户。

03. 降智
逆向会附带 IDE，也就是程序本身自带的上下文。

这会导致上下文被重复覆盖，最终表现变差。

04. 被替换模型、掺水
因为低价，所以很多人不会认真核验。

掺 Mimo 都算好的。

不过豆包模型很多时候比 OAI 这类渠道还贵，所以一般不会有人掺豆包，会亏钱。

- 
- 

- ## [Sub2API 正在毁了你的 GPT（和中转站）——Codex 降智调查之番外篇 - LINUX DO _202606](https://linux.do/t/topic/2501944)
  - 所有使用 sub2api 且未开启透传（默认不开启）时。也包括大部分中转站。
  - 暂时解决方式：如果你在意这个性能损失，且如果你是自己有账号，建议首选使用 CPA（他在各种情况包括此问题的处理都干净的多）

- 使用cpa也差不多，Hermes如果config里面不设置api_mode: codex_responses也会傻傻的。

- ## [High session usage on GLM Coding Plan with Pi - solution found : r/PiCodingAgent _202606](https://www.reddit.com/r/PiCodingAgent/comments/1uflco3/high_session_usage_on_glm_coding_plan_with_pi/)
  - z.ai coding plan endpoint supports thinking.clear_thinking parameter (ref), which defines how model processes reasoning_content blocks
  - I've double-checked relevant OpenCode code, and it turned out they set explicitlythinking.clear_thinking parameter to false for z.ai provider
  - I've tried applying similar changes to Pi locally and tested it for quite some time - anomalously high session burn rate was gone, so I suppose it was a correct fix
- the similar thing has been happening when i use cursor models in pi. (may be not the exact case)
  - In my case, the token usage metrics (x%/400k) comes back to 0 after every response to my request. And can see in cursor dashboard that for every request, the token usage is way too which means cursor-sdk is not liking the caching extension i have in pi.

- Pi and some of it's extensions have issues with changing the chat history and invalidating the cache (meaning every token has to be recalculated) if you are not careful with your settings.
# discuss-llm-api-gateway/router/proxy
- ## 

- ## 

- ## 

- ## GPT 账号跳手机验证问题整理
- https://x.com/cccchuizi/status/2061705367977906566

OpenAI 最近加强管控，ChatGPT、Codex 等全系账号频繁要求手机号验证，尤其是多账号切换、新设备登录或使用新功能的时候都会跳验证或者二次验证。

老账号用接码平台注册的，容易陷入死循环（收不到原验证码，也换不了绑定）。

用接码平台只能短期用，第二次验证很容易封号，属于饮鸩止渴。

解决方法：

01. 减少验证触发（不用额外手机号）
在网页版登录 ChatGPT → 设置 → 安全 
先绑定 谷歌验证器（Google Authenticator 或类似 App），开启二步验证。
实测一部分账号绑定以后，Codex 登录直接跳过手机号验证。  
进一步：进入高级账户安全，注册通行密钥（Passkey）。
用谷歌密码管理器或 Chrome 浏览器创建。
完成后，邮件和短信验证基本被禁用，适合长期使用。

注意：用干净的浏览器和网络环境操作，先在网页端设置好，再切换到 App 或 Codex。

02. 长期方案
自己准备一张能长期接收短信的真实运营商卡：  
giffgaff（英国号码） ：最受欢迎，月租低，甚至可以 0 月租保号，信任度高。
适合需要长期使用的账号，一个号码一般最多绑定 2-3 个账号。  
其他选择：美国 T-Mobile 实体卡、eSIM 等真实运营商号码。

03. 其他补充
接码平台：仅限测试小号或一次性使用。  
多账号：用不同浏览器容器 + 稳定网络，降低弹二次验证概率。

- ## [10个plus，每周大概能跑多少 - LINUX DO _202604](https://linux.do/t/topic/1980754)
- 5H限额15刀, 周限95刀, 自己计算倍, 反正现在plus纯垃圾了, 没什么额度

- [三天蹬爆了10个gpt plus号，分享一下实际的额度和小问题求助 - LINUX DO _202604](https://linux.do/t/topic/1994112)
  - 自组一个 plus 号池来维持，结果就是三天居然蹬完了 10 个 plus 号
  - 一个号周限 94.4$ = 216.1887M tokens
  - 按照 9 块钱一个号的均价来算的话: ~9.53￥/ 100$ ；~4.16￥/ 100M tokens
- 看好多人说 team 和 plus 额度差不多，但是 team 现在市场价更便宜，为什么不使用 team 呢
  - team 一般需要自带账号，我嫌麻烦所以包括这里也是直接去收的成品号 还有就是，我这样薅基本上就是奔着蹬完周限等封号去的，放 team 有点算炸车了吧
- plus 还是高贵一点呀，team 的周限才 60 出头。一个 plus 是 team 的 1.5 倍了
  - 但是一个team母号能拖5个子号吧。

- gpt工作时间短的问题应该只出现在gpt-5.4, 换到5.3codex就好了

- ## [Does ChatGPT Team Plan Offers Better quota compared to Plus? : r/codex _202603](https://www.reddit.com/r/codex/comments/1rzskhx/does_chatgpt_team_plan_offers_better_quota/)
- Plus and business have the same quotas. Business just gives you free pro uses per month and consolidated billing. 

- [gpt付费选择plus还是team？ - LINUX DO _202604](https://linux.do/t/topic/1939900/21)
- 建议整一个team来用，自从砍了plus额度之后team额度跟plus额度好像是一样的了，一个team母号还能拉多个子号
- 主要是team 0刀绑卡都是死得极快，plus有英区谷歌使用，现在还算稳的
- OpenAI经常搞一些给用户重置额度的活动，最近两次都没team的份儿

- ## [你们都用什么管理模型，想找cc-switch替代品 - LINUX DO _202604](https://linux.do/t/topic/1970428)
- 现在各种渠道我都用metapi整合一下，感觉蛮好用的 
- 有服务器的可以套一个 newapi 或者 sub2api，这样管理也方便，也不用频繁去改配置

- ## [中转管理系统！！中转商价格对比器 ](https://linux.do/t/topic/1673364)
  - 写了这个对比工具，并且可以链接自己的实例（new api）进行数据更新过去，管理自己的中转

- ## 🤔 [关于中转站的选择，除了富可敌国之外，还有别的选择 ](https://linux.do/t/topic/1616153)
  - 在见识充分价格竞争的市场后，我不得不怀疑 l 站的部分富可敌国商家仗着利益联盟，把持着最大流量渠道，在站内搞价格垄断，一起涨价了。
  - 后面去了闲鱼看，好家伙，各种琳琅满目的套餐，性价比不说吊打站内富可敌国，至少也是性价比非常高了。为了避免打广告，我就不说是什么套餐，具体价格多少，是哪家店了。也请各位佬不要私信我，我不会答复是哪家店的。
  - 事实上，你只需要在闲鱼简单搜索 “claude code” “codex” 这几个关键词，你就绝对能找到性价比极高的套餐，这充分证明闲鱼的中转站生意，是一个充分自由竞争的市场。对了，补充一句，购买之前一定要向老板要一个免费的试用卡，如果不愿意给你试用卡的就 pass 掉这家。如果实在要买，务必先买天卡或者最低额度的。另外，我觉得闲鱼还有一个最大优势就是平台担保 + 收货打款时长。退一万步来说，就算商家真的要跑路，他也是一个星期或者两个星期之后才能跑路，请务必不要立即点击确认收货，催你发货的你务必申请退款或者部分退款，这种百分百骗子。
  - 兼听则明，希望大家多多货比三家，不要拘泥于信息茧房当中。底下如果有人说买了个什么的套餐很划算，一律视为引流打广告的，不要信，各位也不要私信我。

- 差不多，商业模式没有任何秘密，就跟技术没有秘密一样，cc退款流, codex试用白嫖流不就是目前大部分中转的盈利模式么, 这种模式只是踩在了风口上，过了风口，体验都得大打折扣，用户充值了就是真正赚钱。
  - 一旦形势危急了，掺点假，反正用户余额减少就是赚到，即使发生退款，少数可以接受（还能顺便树立点口碑），大量挤兑就可以找各种理由淡化，毕竟在商家眼里真正欠用户钱的是Claude和gpt，不关他事，不服可以报警，不过不一定有用

- 确实，淘宝有一家纯血 claude，我看就 0.75 倍率，我测了几天都是纯血。原来离开 l 站，外面一片海阔天空
  - 有没有可能你看分组倍率而没有看实际的模型定价，我是遇到过很多家分组倍率低，但是他把模型原本计费价格定高了。拿 opus 为例，1 倍率的情况下是模型计费是 5 和 25，那么 0.75 的倍率下，模型倍率应该就是 5 *0.75=3.75 和 25* 0.75=18.75，但是咸鱼或者淘宝有些是倍率 0.7 或者 0.8 的情况下，模型定价超过了 5 和 25。

- 刚才去闲鱼逛了逛，排名靠前的几个便宜的吓人，如果他们说的一刀和站内的一刀是一样的计量的话，那大概也就是 0.1-0.15 一刀的水平，写着纯血 max 但是我打开评价就看到了有人说是反重力 + kiro，就算如此那也比站内的 kiro 便宜许多…

- 我的心态也给你一样的，直到这几天反重力反代被封杀之后，才去闲鱼扫货看看，一看吓一跳，一堆价格是 l 站二分之一的套餐，有月卡有次数卡啥的，各种套餐都任你选。

- 那我岂不是可以在闲鱼买过来倒卖？不用怎么折腾

- 本质就是要多次少冲，几十几十的冲就能避免损失大的

- 佬友的监督一文不值，我 88 还没退款呢，三周了。都一样，毫无约束力的情况下或者官方 max，或者找便宜的

- 富可敌国最大的优势其实是爆雷了有佬友能帮你说两句话……

- 你把咸鱼坑踩个遍跟你把富可敌国踩个遍，有什么本质区别吗？

- 区别就是闲鱼的坑我不知道, 富可敌国的坑我知道啊
  - 闲鱼谁来帮你排除？谁帮你测？

- 好多佬友动不动几千上百的往中转站里充，在论坛上还能拉个维权群什么的，在闲鱼索赔都不好索赔。
- 至少就上次 p 站爆雷的情况来看，如果人真想跑，维权群的意义好像也有点尴尬, 不过说到底还是看人。就像淘宝有好商家，l 站也有出生一样，反正这几个月这么多事综合来看我现在对富可敌国的印象就只剩下骗子和二道贩子了

- 闲鱼和淘宝可以退款，有平台这一层资金不会立即到账。 而 L 站内的你买了还会被泄露 IP + 开盒，或者是被老赖和 13 岁的小赖合伙跑路，反过来还得说你网暴人家。

- 闲鱼，是很便宜, 但是渠道掺水的概率也大得多
- 咸鱼买的自己测不来, 站内的佬友们会帮忙测测
- 闲鱼也是鱼龙混杂啊，自己一家一家试真没那精力。

- 我倒是跟佬友不一样，我是从咸鱼转到 l 站的。闲鱼上的试了蛮多家都是积分制，而且网站很简陋，给人一种说不出的感觉。
  - 后来在站里才发现中转站原来有这么多花活。一开始也确实是奔着社区氛围好 → 相信站里的中转站。刚开始还是用的很舒服的。后面随着 a 社那边收紧，也是闹出来很多花活。也是很心累。
- 我是从淘宝买，后来又来 L 站的，我的最大感受说淘宝和闲鱼大部分商家收费极其不透明，不是积分制就是乱七八糟看不懂的算法，前前后后体验过很多家站，L 站里富可敌国商家相对来说是最靠谱的，尽管有一些抽象行为，但起码有监督和及时曝光，淘宝闲鱼很多店都是新开的，说跑就跑，完全不敢下单

- 我在淘宝图优惠力度冲了个季卡，第二个月就出问题了，然后过了一个月了也不能退款，亏麻了。

- 就中转站而言, 我觉得至少在专业论坛, 基础的技术能力还是有的, 闲鱼 淘宝 小红书的那些, 嗯 我宁可国内模型都不想去买
  - 不过月抛类的号可以去闲鱼

- 急需一个支持完整 gemini 原生借口所有功能的中转站 有知道的佬友踢一下我
  - 薄荷

- ## 🔧 [机场公益站有没有现成的轮子 ](https://linux.do/t/topic/1592629)
- 多是golang实现

- ## [claude code anyrouter和88code能不能混着用 _202602](https://linux.do/t/topic/1568829)
- cc switch 这类工具就是应你这种需求来的，有个开关可以统一 api 入口，后端 api 服务自动负载。
  - 不过工具都有一定的学习成本，有问题得去了解工具，看工具的日志

- 可以一起用，不过如果两边切换的话，会重建缓存

- ## [多个公益站切换使用 _202601](https://linux.do/t/topic/1541285)
  - 看到新的公益站都会注册一个 ，这样就涉及到管理的问题了。
  - 用到的客户端可能有 Kilo Code, Claude Code, codex, Cherry Studio。这么多客户端我就得每个都添加一遍配置，而且存在某个公益站有时不可用的问题。
  - 为了偷懒不必配置那么多，是时候要上 API proxy 了，只要在 API proxy 上配一遍所有公益站，其他软件配置一次 proxy，后续就不需要动其他软件的配置了。
  - 搜索一遍，主要看到有两个开源项目，第一是公益站基本都在用的 New-API，第二是 github 上 3w star 的 LiteLLM。
  - new-api 分为渠道和模型配置，一开始类型不太清楚应该配置什么，两个概念也不太好理解。不过 new-api 可以方便的禁用某些渠道。
  - LiteLLM 配置模型只有一个概念，就是模型，这样容易理解一些。但是管理上就不太方便了，特别是都是 gpt-5.2，我都不知道是哪个渠道的，好像也没办法备注。LiteLLM 也没有禁用模型，只有删除，很不方便。
  - 另外 new-api 有个特色，可以针对某些渠道配置 socks 代理访问。
  - 各位佬们还有其他好的方案吗？总感觉为了这个需求要部署一个 new-api 太重了。不过有 docker 的话，部署起来也不慢。

- 我就在用 new-api，满足大部分需求，最近新出一个 AxonHub，感觉更好，但用不起来。

- 部署在 hugginface，不需要服务器

- 聚合公益站的话，要确认一下公益站允许，记得有些站点不允许聚合的
  - 黑与白会人工复核是自用还是分发的

- ## [如果有多个公益站，应该怎么管理方便一点呢 _202601](https://linux.do/t/topic/1475126)
  - 看到好多人用cch的，还有ccw，ccr什么的，太多工具一下子没研究明白
- 看具体要的管理是什么了，有各种管理工具
  - API使用上的，API格式转换，负载均衡之类的，然后还分本地和服务器的
  - 账号管理上的，账号情况检测，余额查询之类的

- 如果是 api 聚合在一起的话，octopus 和 axonhub 都可以。

- 如果是claude code/codex使用，就用cc switch。如果是api使用，就自建newapi

- 现在直接用cliproxyapi的地址，公益站在cliproxy管理，挺多坑的

- [请问有多个公益站统一接入的方案有吗? - LINUX DO _202603](https://linux.do/t/topic/1761186)
  - 部署个New API
  - 你都用ALL API Hub了不如直接一步到位上NewAPI，再转CPA有的折腾
  - 主要是可以all api hub内的账号一键导入

- ## [使用axonhub对自己已有的公益&2api进行整合+负载均衡 _202601](https://linux.do/t/topic/1397062)
  - 之前使用的是new-api+GPT Load的方式实现多个渠道模型的整合。不过最近在用站内 @looplj  佬的axonhub，感觉用起来差不多可以替代前者两个项目加起来的办法了。
  - 添加渠道（即你的API来源）: 大部分的公益站使用的都是new-api，所以我们一般选择openai的格式即可。渠道是数字越大权重越高
  - 添加模型（对外暴露的，也就是你实际调用的）: 配置我们实际要使用的模型了，也就是我们在各种cli工具/AI对话客户端中需要使用到的模型。举个例子，假设现在薄荷佬、Fovt佬、以及我自己的openrouter都有gpt-4.1-mini这个模型。那么就可以点击批量添加，然后选择好提供商，从模型ID里面选择自己需要的模型。现在已知我有三个来源，都是同一个模型。那么我们可以进行模型的关联。点击对应模型上的:link: 符号，即可进行关联。
- 如果觉得只是自用而且只是需要一个均衡负载功能的话，可以看看这个佬的项目，API转换用的是一套的。
  - https://github.com/bestruirui/octopus /AGPL/go/ts
  - 项目里面api转换就是直接抄的axonhub, 这个佬的功能太多了，我的更偏个人，功能更简单

- ## [New API 内导入的模型渠道无法使用联网功能吗？ _202512](https://linux.do/t/topic/1250898/6)
- 支持啊，但是要用gemini的格式请求，供应商类型选择gemini，newapi里也要选择是gemini、vertex

- newapi将模型请求方式改为gemini，客户端也用gemini格式，gemini模型就可以正确使用联网工具，newapi的转换功能实属有点问题，grok已经变成工具代理了

- ## [【开源】Metapi：中转站的中转站，一个 Key 聚合 New API / One API / OneHub 等多个站点，定时自动签到，适用于个人管理公益站等  _202602](https://linux.do/t/topic/1671489)
  - https://github.com/cita-777/metapi /777Star/MIT/202603/ts
  - 能不能搞一个东西，把这些中转站全聚合起来，只给下游暴露一个 Key？
  - 当然了，也有ALL-API-Hub和New-API这样优秀的项目，Metapi和这些优秀项目的定位差距在哪里呢？
  - ALL-API-Hub为浏览器插件，而Metapi可以使用Docker一键部署运行在云服务器或自家主机上，实现完全自动化的定时签到，并且有完整的SMTP通知等功能，出现错误在手机上就可以收到通知，且支持自动路由，聚合API的功能。
  - New-API更加适合团队使用或用户管理、开中转站使用，而Metapi的定位是个人使用，不用于给他人分发使用，因此 删除了用户管理功能，只有一个管理员令牌防止资源被盗用。V1.2 起还支持项目级多 Key 管理 ，每个 Key 可独立配置过期时间、费用上限、请求上限、模型白名单等，适合多项目拆分使用。有自动签到、各中转站令牌管理等功能。
  - Metapi和上面两者适用于不同用户群体，因此Metapi也兼容从ALL-API-Hub导入备份数据，方便站点较多的佬友们快速迁移体验，大家选择适合自己情况的就好~
  - MIT License，完全自托管，所有数据存储在本地 SQLite，不会向任何第三方发送数据，大家可以放心

- 问一下有模型映射吧，比如很多个站点可能模型命名都有一些出入，能用正则之类的方式批量映射成同一个模型吗
  - 这个目前还没有做，但批量自动映射感觉可能有点困难，如果说是不同上游的同一个模型怎么处理好呢 ，因为同一个站点也有提供多个一样的但是来源不同上游的模型
- octopus 有这个批量映射可以参考下
- 因为我目前在用的一个聚合项目有这个功能，感觉挺方便的，比之前用newapi聚合一个个配置好很多。主要是可以让我自己设置一个正则，来匹配模型名称，都映射到同一个模型上，比如上面的minimax-m2.1、minimaxai/minimax-m2.1，我可以设置正则(?:^|.*/)(minimax-m2.1)$来处理不管是什么前缀，都合并到模型minimax-m2.1上。

- 主要是all-api-hub因为受限于用户的浏览器进程，你如果好几天没看浏览器应该就没法自动签到了，因为浏览器不在24小时运行，all-api-hub不能提供自动路由和聚合api还有通知之类的功能 可以简单理解为我更类似于是New-API和all-api-hub的杂交结合体。

- 有签到不？
  - 有的有的，大部分比如Wong之类的正常公益站都能签到，详细功能可以看看项目的README，有一些比较严的比如随时跑路公益站加了严格人机验证的没办法，anyrouter这种简单过盾的可以签到 
  - 有些站点不希望被自动签到，加了人机验证就签不了了，而且是比较好加的，不过目前大部分站点还是没有加的，也没有禁止自动签到的说法

- 这个和cch这个好像啊

- [还有其他类似metapi聚合公益站的项目吗 - LINUX DO _202604](https://linux.do/t/topic/1888908)
  - metapi 我只用来签到的，cli用cch，cherry这种chat 用octopus
- 我现在喜欢用 ccload。因为他有个好处，API 调用实时刷新，我一眼就能判断我的龙虾有没有在工作

- ## [想对公益站做一下简单的渠道管理，用new api就可以吗？ _202601](https://linux.do/t/topic/1398557)
  - 公益站真的好多哦， 确实需要做一些简单的渠道管理，以及是不是要固定ip防止乱飘？
  - 目前是想要把公益站顶前面，有自动重试和自动更换，最后放一点官方key兜底
  - 这些需求，在国内小鸡上放一个new api就可以了吗？

- newapi 可以的， 纯自用中转，几个二开大差不差

- 个人使用 在可支援docker的状态下, 可以参考new api, axonhub

- New-api 比较像独立的站点项目 如果你有渠道想要分发的话 他会是个非常好的选项

- 今天刚写了，如果考虑负载均衡和自动重试的话，axonhub会更好。

- ## 🤔 [请问大家有没有主流Ai综合平台推荐 ](https://linux.do/t/topic/1358867)
  - Gemini学生会员，但是生图只有2k，而且感觉网页版性能受限，还是得付费。
  - 目前主要在用lovart中的Nano Banana pro 4k的生图功能，每日白嫖一点点GPT5.2做提示词反推和一些设计策划分析。偶尔会需要写一些Python脚本快速批量处理文件。
  - lovart生图没问题，但是提示词反推和生成，以及对话功能很差，而且每月220元也挺贵。
  - GPT5.2目前每天白嫖用起来确实挺好用，很想开会员
  - 买过302的token，但是功能都要手搓，playground能直接用，但是不保留记录， 关掉就没了，有点难用。
  - 求助各位大佬，有没有合适的实惠的，能调用多种不同模型的平台推荐？需要有聊天对话界面，最好能包月的。万分感谢。

- 直接买openrouter的credits也不失为一种选择
  - 最全的模型个个满血保真。除了要花钱没有缺点。

- 产品设计那些前端工具都可以，lovable什么的。生图的话lovart编辑能力无敌，提示词可以让chatgpt/claude/gemini生成好复制过去，毕竟术业有专攻
- Lovart还是不适合一般对话的

- ## [[公益] BetterClaude：更流畅的 Claude 使用体验，代理Anyrouter等公益站 ](https://linux.do/t/topic/1358893)
  - 已经有很多优秀的公益站点，比如 anyrouter、薄荷等。但由于网络环境、线路等各种客观原因，国内访问的稳定性始终不太理想。
  - BetterClaude 的初衷，就是“走完公益的最后一公里”。
  - 我们做的事情很简单： 为 所有公益站提供统一代理, 针对国内与亚太地区，适配 Cloudflare 优选线路 + 亚太 CDN
  - BetterClaude 完全基于 Cloudflare Workers 构建，并部署在全球的 **Cloudflare PPO ** 进行回源策略优化，从而尽可能 降低 BetterClaude 到任意上游服务的延迟。
  - 对所有个人用户永久免费
  - 永久支持公益站点的代理
  - ⚠️ 同时，你也可以将 BetterClaude 用于部分商业站点的代理, 需要说明的是部分商业站点明确禁止转发或代理, 因违反上游站点规则导致的账号封禁，我们概不负责
  - 在技术层面，我们会： 完整、透明地转发所有请求, 包括 客户端 IP、Headers 等信息, 确保请求格式 严格符合 Claude API 的要求

- ## [Too many LLM API keys to manage!!?! : r/LLMDevs _202502](https://www.reddit.com/r/LLMDevs/comments/1irpjjk/too_many_llm_api_keys_to_manage/)
- Check openrouter.ai
  - It’s expensive but has some really nice features like providing costs in each response. (Why actual providers don’t do that mystifies me.)

- LiteLLM does require API key from the providers

- Check out stashbase.dev, it will help you manage all your API Keys as well as other secrets.

- ## 🤔 [Why You Need an LLM Request Gateway in Production : r/LLMDevs _202504](https://www.reddit.com/r/LLMDevs/comments/1jp6ot7/why_you_need_an_llm_request_gateway_in_production/)
- I only adopt abstractions when they prove genuinely useful. Among all the possible abstractions in the LLM ecosystem, a proxy server is likely one of the first you should consider when building production applications.
- This is where a proxy server comes in. It provides one unified interface that all your applications can use, typically mimicking the OpenAI chat completion endpoint since it's become something of a standard.
  - Your applications connect to this single API with one consistent API key. All requests flow through the proxy, which then routes them to the appropriate LLM provider behind the scenes. 
  - The proxy handles all the provider-specific details: authentication, retries, formatting, and other logic.
- Four Reasons You Need an LLM Proxy Server in Production
  - Using the best available models with minimal code changes
  - Building resilient applications with fallback routing
  - Optimizing costs through token optimization and semantic caching
  - Simplifying authentication and key management

- ## 🤼 [why are llm gateways becoming important : r/LLMDevs](https://www.reddit.com/r/LLMDevs/comments/1notvwd/why_are_llm_gateways_becoming_important/)
  - 网管层 vs 应用层
- the idea (from what i understand) is that prompts + agent requests are becoming as critical as normal http traffic, so they need similar infra:
  - routing / load balancing → spread traffic across providers + fallback when one breaks
  - semantic caching → cache responses by meaning, not just exact string match, to cut latency + cost
  - observability → track token usage, latency, drift, and errors with proper traces
  - guardrails / governance → prevent jailbreaks, manage budgets, set org-level access policies
  - unified api → talk to openai, anthropic, mistral, meta, hf etc. through one interface
  - protocol support → things like claude’s multi-context protocol (mcp) for more complex agent workflows
  - what are people here using for this gateway layer these days are you rolling your own or plugging into projects like litellm / bifrost / others curious what setups have worked best

- llm gateways are critical once you need reliability and observability across multiple providers. bifrost handles routing, semantic caching, and governance in one openai-compatible api. you get health-based failover, embedding-keyed cache, and org-level policies with zero-config startup. for production teams, this means consistent uptime, traceable requests, and budget control.
  - For a brief comparison with LiteLLM: Bifrost delivers 100 percent success at 500 rps; litellm drops below 90 percent. bifrost median latency is 804 ms, litellm is 38 seconds at scale. bifrost throughput is 424 rps, litellm is 44 rps. bifrost uses 120 mb memory, litellm uses 372 mb

- honestly I’m on the other side of the equation so i have adapters that enforce defensive strategies to deal with llm responses and tools and things. But you can see right in your diagram why the other half finds value to add in the gateway. It’s written in your diagram

- We looked at using a router but it was a single point of failure.
  - We are a node shop and we went with the Vercel AI SDK. Built some custom fallbacks, simple retries, and it's built in telemetry. I haven't been yearning for an LLM router since.

- ## [What’s the Fastest and Most Reliable LLM Gateway Right Now? : r/LLMDevs _202508](https://www.reddit.com/r/LLMDevs/comments/1mh962r/whats_the_fastest_and_most_reliable_llm_gateway/)
- I’ve been testing out different LLM gateways for agent infra and wanted to share some notes. Most of the hosted ones are fine for basic key management or retries, but they fall short once you care about latency, throughput, or chaining providers together cleanly.
  - Bifrost (Go, self-hosted): Surprisingly fast even under high load. Saw around 11µs overhead at 5K RPS and significantly lower memory usage compared to LiteLLM. Has native support for many providers and includes fallback, logging, Prometheus monitoring, and a visual web UI. You can integrate it without touching any SDKs, just change the base URL.
  - Portkey: Decent for user-facing apps. It focuses more on retries and usage limits. Not very flexible when you need complex workflows or full visibility. Latency becomes inconsistent after a few hundred RPS.
  - Kong and Gloo: These are general-purpose API gateways. You can bend them to work for LLM routing, but it takes a lot of setup and doesn’t feel natural. Not LLM-aware.
  - Cloudflare’s AI Gateway: Pretty good for lightweight routing if you're already using Cloudflare. But it’s a black box, not much visibility or customization.
  - Aisera’s Gateway: Geared toward enterprise support use cases. More of a vertical solution. Didn’t feel suitable for general-purpose LLM infra.
  - LiteLLM: Super easy to get started and works well at small scale. But once we pushed load, it had around 50ms overhead and high memory usage. No built-in monitoring. It became hard to manage during bursts or when chaining calls.

- i think if you're self-hosting on kubernetes, the kgateway + agentgateway combo crushes the rest of the competition, by a pretty large margin. (it's not just a LLM gateway, they're pioneers of the kubernetes gateway api, which is the agreed upon standard for kubernetes)
  - I think the only thing they lose to other AI gateway implementations at, is the variety of use cases that are currently supported. For example, a gateway like LiteLLM will have a broad range of supported endpoints (that aren't built well, but exist).

- [Best LLM gateway? : r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/comments/1mh9r0z/best_llm_gateway/)
- Litellm is easy to setup but difficult to scale when you are building for production. I have seen litellm fail around 250-300 RPS. It is also quite resource hungry leading to unnecessary infra complexity.
# discuss-llm-api-embedding
- ## 

- ## 

- ## 

- ## 

- ## 

- ## 🤔 [求推荐embedding模型资源 - LINUX DO _202606](https://linux.do/t/topic/2326834)
- embedding 和 reranker 都是按量付费的，自己跑两个就好了，有 GPU 最好，没有 GPU，用 CPU 跑也能跑起来，就是慢点

- 自己部署的话, 穷则bge m3 embedding reranker。 富则qwen3 embedding reranker

- 这个最好自建，因为不同版本的向量模型生成的数据空间维度大小是不一致的会导致后续查询数据处理啥的有问题！要保证前后生成的向量数据一致性最好固定用一个模型版本自己部署即可。

- 硅基流动，我现在就在用qwen3系列的embedding和reranker，个人按量非常便宜，vl的不知道有没有上。
  - 另外，embedding不能随便换，每个模型的向量空间不一样，换了就会出现召回问题，reranker可以换

- 硅基的超便宜吧，现在充钱还送10%充值额度

- 这玩意就是把切片初始化到向量数据库的时候消耗最大，后期查询消耗一般。所以按量计费应该也还好。我都是本地跑embedding
- cpu跑embedding模型，那速度简直就是灾难
  - 慢是慢点，倒也到不了灾难的程度，看模型大小, 用 tei 在 cpu 下跑个 “BAAI/bge-m3” 也不是不能忍受

- 公益站的问题就是限并发很厉害，很容易就超限，宁可花点钱走商业站，反正跟对话比花不了几个钱
# discuss-llm-claude
- ## 

- ## 

- ## 

- ## 

- ## 
# discuss-llm-gpt
- ## 

- ## 

- ## 

- ## 

- ## 
# discuss-llm-gemini
- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## [￥30/月的Gemini Pro值得开吗？（日区学生优惠）  - LINUX DO _202611](https://linux.do/t/topic/3180264)
- 额度太低了，一个星期 50 刀的额度，要搭配其他权益才能说勉强回本

- 很值了，这是正规途径不怕封号。4 hydrogen 就值了，30 你用 DeepSeek 官方 api 也就 3 亿 token

- 4h 现在国模只有 deepseek 和 k3.1pro 在后端方面上限比它高点，30 已经远胜订阅所有国模 plan 了

- 节点无所谓，付款日区就行了。美区商店没试过，因为我是只有一个付款资料，绑定后直接就变成日区商店了。

- ## [Gemini学生认证后日区付费pro，周限额度有多少刀？ - LINUX DO _202611](https://linux.do/t/topic/3179992)
- 周限额 argon 单独池子 15 刀
hydrogen 100 刀 换算下来大概 4 亿 token
claude 不知道 基本不可用 太少了
但是我个人没感觉 hydrogen 和 argon 差多少 速度的差异比这个智力明显的多
不够用可以多开几个号 或者开土区的 x5

- [Google AI Pro 的 gemini-4-hydrogen 周限额是 40 刀吗  - LINUX DO _202611](https://linux.do/t/topic/3180461)
  - 之前听说 Ultra 20× 的周限额是 $800，算下来的话 800 / 20 确实是 40

- ## [gemini学生认证过后就变成了plus，而不是免费的一年pro - LINUX DO _202611](https://linux.do/t/topic/3176638)
  - 这啥情况啊，认证之前还是 pro 一年，认证通过了就变 plus 了

- 美国的学校认证的是 pro，其他区域的是 plus
- 只有美国学生才是一年的 pro，估计是认证资料不是美国大学生导致的，干脆开 paid pro 算了

- 我学生认证前也是 plus，认证之后绑卡地址写美国，就变成 pro 了

- ## [已经被风控的反重力号，加入ultra家庭组是不是依旧风控 - LINUX DO _202611](https://linux.do/t/topic/3133086)
- 顺序错了 ultra 大号挂掉之后 可以用小号拉进去继续用 我看了一下速度差不多 其实这个方向应该是反过来的，就是小号拉大号进去 哎

- ## [请问各位佬，gemini pro学生优惠套餐哪个国家购买最便宜 - LINUX DO _202611](https://linux.do/t/topic/3174403)
  - 我目前在日区，但是看政策 google flow 充不了 Ai 点数，想换到可用的低价区

- 好像只有日区稳妥一点，其他区容易风控。佬指的是付费的学生 pro 吧

- 日区 pro 一个月 4.73 刀，你还要什么自行车。

- 节点只有付款加家庭什么的重要 付完之后随便乱变应该都没事情

- 订阅是首次学生认证延续 4 年，还是会每年要做一次学生认证？
  - 这个好像是有概率的 正常是一年认证一次 但是也有可能会掉 说不准 我现在也在看要不要开个日区的 但是我看 antigravity 官方文档说 hydrogen 要下放给 jio 之类的和免费的 嗯～思考中

- 你要问 pro 最便宜当属美区了，0 元，付费的 pro 最便宜当属波区，问题是你支付不了

- 我现在也是日区付费学生优惠，我在想，如果我中途没续，停了几个月，之后还能继续以学生优惠价重新接着续费吗

- 

- ## [用Gemini 4 Hydrogen周额度消耗好快啊 - LINUX DO _202611](https://linux.do/t/topic/3167776)
- 我用 high 的时候还好，用 xhigh 做完一件事消耗 5 小时 10% 几，为什么会相差那么多
  - high 确实相比最高消耗慢了好多

- ## [什么！！！谷歌你的额度太耐用了 - LINUX DO _202611](https://linux.do/t/topic/3172745)
  - 用了一下午的 Gemini 4 Hydrogen 才发现，Gemini 4 Hydrogen 和 Gemini 4 Argon 的额度是分开计算的！！！
  - 我原以为额度就剩 31% 了，没想到一下午才用百分之 2，好耐用！而且前端能力也好强，感觉能和 Claude 碰一碰了
- 虽然觉得算不上耐用，但是 hydrogen 比 flash3.8 体感提升了非常多。很好用.

- ultra20x 都没 argon 和 carbon 分开额度计费啊？咕咕嘎嘎啥情况，分订阅的嘛？
  - 只有 Pro 分开计费

- 下午算的时候一周好像算出来是 2 亿，刚刚一看，发现好像一周可以用 5 亿，那话又说回来了，
不过它的速度好像有限制，有的佬说很快，但我这个号有点慢，任务从中午跑到现在了

- ## [Gemini SOTA 了，有没有比日区学生更划算的付费 Pro _202610](https://www.nodeseek.com/post-1016083-1)
- 土区菲区，但是好像锁卡，台区跟日区差不多

- ## [8.99开通2.5年Google AI Pro + YouTube Premium + 5TB存储「保姆级教程」 _202610](https://www.nodeseek.com/post-993918-1)
账号要属于受支持地区，年满16-18周岁，下面地区不支持（玻利维亚、阿尔巴尼亚、加拿大、香港、澳门、中国和突尼斯）

第一步，先打开https://one.google.com/ai-student

检测账号有没符合条件，如果提示：此账号不满足资格条件，无法使用面向学生的 Google AI Pro 和 YouTube Premium，就修改地区或者更换新账号

学生认证

如果已有学生认证，可以跳过这一步，没有的话需要先通过特殊渠道先做学生认证

第二步，获取 SheerID 链接

点击订阅任意一个学生套餐即可获取该链接

会得到如下地址，拿到这个地址，先复制到好一会要用到

https://services.sheerid.com/verify/67完整地址TExODM2OTQ1Njc0MDA2MDYwMTI

第三步，打开Bot链接AFF，加入完指定的群组后，完成SheerID认证

SheerID验证成功了，回到google平台操作

先订阅裸AI Pro （左）

第四步，先选Google AI Pro (5 TB，不带YouTube Premium) 每月US$0、时长1年。（第二步左图。这个看账号的，有些有，有些没）

这里可以确认是AI Pro 免费十二个月。确认订阅

再订With套餐 （右）

第五步，回来再选Google AI Pro (5 TB) with YouTube Premium 每月US$8.99。

我使用的是roogoo的乐享卡，成功订阅了Google AI Pro + YouTube Premium + 5TB 学生优惠。

- 

- ## 🌰 [哈基米4h过学生验证焚决，内含生成器 - LINUX DO _202611](https://linux.do/t/topic/3170767)
  - gemini 4 hygroden 的实力好强，网页版就能帮我生成 sheerid 材料，甚至还搞了随机生成 html，源码放在下面了。已经给三个小号认证了学生，还有订阅的时候只和支付资料地区有关，建一个美区资料就有 pro 了 
  - 优化了一下生成器，现在支持七个学校，除 Ohio University 外，另外六个自行测试
  - 还有出现材料问题的，直接把 pdf 和提示扔给哈基米，让他直接针对性修改
- 就是 html 代码，自己改下后缀，随机生成导出 pdf
- 我是让 ai 部署到 instabox 上的，没试过手动，应该也一样，反正最后提交 sheerid 用这个能过
- ip 问题吧，用美国家宽再试下
- instabox 的 ip 也挺差的，我是部署到 instabox，用的动态流量

- 是点一键随机生成，然后把 pdf 里的信息提交上去就行了吗？
  - 是的 

- 趁热，让他加个可以自定义学校，logo 的

- 这么牛逼，是自动生成学生证明材料吗
  - 是的，用我这个材料可以秒过的
- 材料失败就把错误原因和原来文档丢给哈基米，让他自己帮你改吧，网页就行
- 这种应该不是材料问题，如果材料错误他会在下面给你标出来缺少什么的

- 那咋支付的呢，卡咋解决的呢。
  - 我是绑的 bybit 过的，不过没终止换卡，三个号全绑的一张卡
  - 我一个 bybit 没换卡号绑了三个号
- 国内万事达和常见虚拟卡都能过吧， 而且好像可以一卡多绑

- 之前几个号绑一个卡，后边绑的都是不符合学生优惠条件，难度是一个卡有次数限制，没到限制没事，到上限就不符合学生优惠

- 请问学生认证的 pro 号能在 antigravity 里面用 4-h 吗？为啥我的里面是灰色的？
  - 免费学生 pro 反重力好像不能用 4，现在还是灰色

- google 账号的地区要改么，
  - 不需要，只要支付资料改到美区就有 pro 了

- 学生优惠开 ulra5x 和 20x 是什么价格呀
  - ultra 没优惠，学生只有免费 pro，和付费 pro

- 话说第一步填资料最下边的邮箱填资料中生成的邮箱，还是自己 google 邮箱也可以
  - 用生成的教育邮箱

- 可恶啊，为什么我只能领 plus，一年的 plus 但是有总比没有好，反正也不用
  - 非美区都是 plus，支付资料关闭，新建一个美区就行

- 导出的 PDF 记得看看页脚，别暴露了

- 
- 
- 
- 

- ## 💡 [[纯公益/已接Connect] 高颜值 Gemini 学生认证自助小站，L站 TL1+ 佬友专享（每人1次 · 失败不扣额度）[每天早上8点开门 先到先得] - LINUX DO _202611](https://linux.do/t/topic/3142404)
  - 每人限享 1 次成功额度（请认准主力号）：首次登录自动赠送 1 次 认证机会。因为算力与每日配额非常有限，每个 L 站账号只有这 1 次成功机会，提交前请务必确认好你要绑定的主力 Google 账号，慎重使用！
  - 100%「不成功不扣次数」保护：虽然每人只有 1 次机会，但大家不用担心废单 —— 只有真正审核通过（返回最终激活链接）才会扣除这 1 次额度。如果中途因网络波动、资料未过或审核失败，系统会自动秒退次数，换条新链接即可继续重试，直到认证成功为止！

- 为什么采用「排队制 + 每日限量发车」？
用过 SheerID 学生认证的佬友都知道，如果短时间内一窝蜂同时提交太多单，官方接口很容易触发高并发限制，导致后面的单子大面积失败。

- 

- ## 💡 [Google One 学生认证开源 - LINUX DO _202611](https://linux.do/t/topic/3133005)
  - 资料需自己准备， 找一个图片处理工具，或者用我的，在线地址生成：https://3000-agq2vyweitchtqwjyii3xk7sgq.instabox.tech/api/templates/transcript-fourpage.png?page=2
  - 这个在配置文件中配置就可以了，另外这个是免费的服务器，发现不在线了，就等十分钟会自动开机
- 这个资料生成的是不是没有一起开源啊，能不能开源共享一下

- 我刚刚用了另一个账号倒是成功了，只不过校验学生证明的时候，我用的是佬给的那个图片，结果失败了。。。
  - 我提供的图应该被风控了
  - 可以用 gpt 修改就是了

- 是不是必须绑一刀卡，0 刀卡 OK 不？有人知道吗？
  - 会预扣费，不到一刀
- 我整个 plus，日区的就扣了 100 日元，后面又退回了

- 牛逼，有空试试，这应该就是 TG 上的机器人吧，只不过自己准备了多套资料吧

- 老是失败
  - 好像生日人名要对得上

- 验证链接 怎么搞啊？
  - 把你 google 学生验证界面的网址 copy 过来

- 建议使用 US 家宽提交，我之前一直用家宽提交的成功率大约在 70% 左右 。
  - 有试过 IProyal 和 dataimpulse 的家宽，但一样卡在提交资料中，佬可以分享下家宽平台吗？
- 我用的免费家宽 (vpngate) ，只有真家宽才容易通过，我之前帮别人免费通过都是用的 这个免费家宽。

- 用哈基米 4h 的网页版生成材料，验证通过了 

- ## [手把手教你拿下 Gemini 学生订阅：解决IP、资格验证与支付难题 _202601](https://www.nodeseek.com/post-579158-1)
刚刚搞定了Gemini的学生会员，趁着余热，和大家分享一下

前提条件：

01.                                               需要有Google资格（https://www.adspower.net 验证链接），提示 "This offer is not available"，说明账号风控等级过高或地区不对。建议直接注册一个新的美区 Google 账号（亲测使用 iPad + 美区环境注册成功率极高）

02.                                               IP纯净（目前应该只有美国IP可以了），其实并不需要家宽IP（Residential IP），实测用CF节点同样可以，只要不是万人骑的烂节点即可。

03.                                               学生资格验证，这里推荐使用https://batch.1key.me 进行辅助验证，注意复制的链接要如标注所示，第一次可能会不成功，但是不刷新几次页面就可以了

04.                                               接着就是绑卡支付，如果有信用卡，直接绑定 Visa/Mastercard 信用卡即可，如果没有，去闲鱼搜索“Google 验证卡”或“虚拟卡”，大约 4元人民币 就能搞定一张用来过验证的虚拟卡

- 

- ## [Pro掉了但是还想低成本用Gemini Pro看过来，无痛切日区，30/月 _202610](https://www.nodeseek.com/post-1005453-1)
- 
- 

- ## [有没有出gemini过了学生认证可以买日区低价pro的账号啊 _202611](https://www.nodeseek.com/post-1050031-1)
- 自己过一个学生认证 然后用日本IP就能开

- 你自己paly改日区就可以啊，对了，我记得一年只能改一次区
  - 90天改一次

- ## [play商店日区可以转移到美区吗？ - LINUX DO _202611](https://linux.do/t/topic/3159279)
- 当然可以，我的 Google play 美区账号就绑定了国内外币信用卡

- 我记得我当时新建了一个美国免税州支付资料然后设成默认了，还是用一张卡

- 已换区成功，依照如下的教程。我的账号默认就是美区的，但是 play 不是，所以我改了 play 为美区，然后再切换美区就有了。不用动已有的支付信息。切换到美区之后，支付信息会默认为空，然后添加你的国内 visa 卡即可。
  - [谷歌改区简单流程 - LINUX DO _202512](https://linux.do/t/topic/1381933?utm_source=chatgpt.com)

- ## [谷歌gemini教育优惠日区还有720円的套餐吗？ - LINUX DO _202610](https://linux.do/t/topic/3091344)
- 波区的便宜，我认证了结果不让我付费，19 元左右。 是真便宜，可惜了没找到支付方式，我用 Google play 也不让支付

- 老号都有吧
  - 好像是的。。。你这只有三个月的，不是教育优惠也有这个价啊

- ## [Gemini pro被退款，已老实，上车日区4.61刀/月，约31块钱 - LINUX DO _202610](https://linux.do/t/topic/3067859)
  - 把美区资料都删了，留日区资料，去学生优惠的链接开 pro 会员，就是这个价了，包含 youtube premium lite。

- 挂日区梯子，进 play 就能切换到日区了，然后就可以了，不用删除 US 付款资料。
  - 之前用的梯子不好，换了个梯子这次能切了

- 我取消订阅，删除订阅，删掉美区 payment profile，新建一个日区的，就能 720 日元订阅了，少了部分视频去广告和 youtube music，但是省了 30 块，超值了
- 怎么删除订阅的啊佬， 我这里只有贵的那一档，没有 720 日元的
  - 先取消订阅，然后。https://myaccount.google.com/deleteservices 删除 Google one
- 同一个地址啊，我把美区 付款信息删了，日区付款信息就生效了

- 其他区已经认证过的学生可以转到日区吗？还是要那个日区的账户重新通过学生认证？
  - 不用，我学生认证不是日区的学校，直接关了美区支付资料建了日区就行了，720 日币的 YouTube 会员是 lite 的，premium 的是 1280 日币

- 土区好像更便宜，怎么不用土区的支付资料啊
  - 能便宜多少钱啊，不多的话还是日区方便点

- 谷歌要二验学生身份，这个网上找的话保险吗

- ## [gemini学生优惠日区31.39/月 - LINUX DO _202610](https://linux.do/t/topic/3067649)
挂日本节点，选择 720 日元那个
带 5t 云盘 + youbute lite
亲测国内 2233 可过

- 美区账号、美区资料可以挂日梯直接付款吗
  - 之前没买过东西直接挂日本节点应该就行
- google play 改日区就行

- 建议号不稳的新号别这样操作，跳 ip + 改支付信息很有可能导致你们的账号被封号机制一波带走

- 8.99 时候看到这个就想买，30 多块一个月有 youtube lite 和 colab 200 计算单元 挺划算，就是学生认证麻烦点。

- 我老号掉了能刷出来，不过感觉 720 和 1280 挡位没啥区别，就一个 youtube 不同
- 日区每月 720，合计人 RMB 33

- ## [可不可以买5个学生pro拼散装5x - LINUX DO _202611](https://linux.do/t/topic/3176930)
  - 今天脑洞大开想到的，既然 gemini 加入家庭是共享额度，那我是不是可以直接先分别 5 个号订阅学生 pro 5x30=150，然后拉进去同一个家庭然后就可以直接一个号用 5x 了呢
- 好像不支持一个号同时加入多个家庭吧，而且小心连坐，最近比较风控严

- 一个号不能加入多个家庭组，同一个家庭组只用车头的那个额度，而不是家庭组的 pro 大家一起用，还有就是目前 4c 只有 u 能用，colab 也是，u 的 colab 是还有个 pro 级别在的，也就是更容易开出高端机器，pro 的 colab 能开出的机器不如 u，开机器的优先级也不如 u

- 要一刀卡才能订阅成功哒，一张卡还只能两个号

- 用 4h 是可以用 5 个 pro 拼拼乐的。但是 4c 用不了，4a 额度远不如。不对，今天谷歌好像大砍 ultra 的额度了  

- Pro 的 A/C 额度是试用款，Ultra 是一个完整的 Gemini 额度池，不一样

- 只算 c 和 a 的话 5x 是 13.3 倍，拼不了的

- ## 💡 [日区 Google pro 学生会员 30 一个月，弄五个号是不是就是 ultra 5x 额度了 - LINUX DO _202611](https://linux.do/t/topic/3172871)
经坛友提醒日区 pro 可以 30 / 月，于是着手切日区，由于 8.99 退款还在走也不敢轻易删美元支付资料，做以下尝试成功

挂日本节点，全程别换 IP。
新建日本付款资料：payments.google.com → 设置 → 付款资料 → 新建，选日本，姓名照旧，地址填一个真实日本地址（邮编必须对）。注意：只新建，别关旧资料
往新资料里加卡：亲测中国大陆发的 Visa 可以直接填，账单地址填资料里那个日本地址就行。
手动切 Play 国家：play.google.com → 设置 → 拉到 “国家 / 地区和个人资料”，你会看到美国和日本两个单选。切日本就完事
验证：one.google.com/ai-student， ，也有 0 元的 plus，点击更多学生福利，就有 pro ¥720 / ¥1, 280（带油管）价格比美区好太多，跳 sheerid 就机器人走遍（反正我没跳）

- 但是 carbon 只有 ultra 才能用…

- 一张卡应该也绑不了五个号吧，五个号也要长期手机号，谷歌号也是成本，新号会弹人机。而且五个号一起用要做好隔离，IP 也是成本。ultra 可以用 carbon，还有一个号上 5X 的 colab 额度。最重要的是你怎么防封，谷歌封号也是有点猛的。

- 土区还要便宜学生 pro 只要不到 25
  - 但是没那么多 iOS 账号给你订阅，安卓手机订阅土耳其区又太难

- 那波区学生才 20 一个月不是更好。。。
  - 主要是好不好开，好开肯定划算。土区 play 就很难开
- 波区的没有 colab，感觉不如日区

- 不会封啊..5 个日区 pro, 拉家庭组，可以拉 30 个，肯定 pro 划算

- 更多选项只有 1280，没有 720，估计账号问题。
  - 不是账号问题，要先删掉已领取的 0 元 pro 就有 720jp 的选项了

- ### [Pro掉了但是还想低成本用Gemini Pro看过来，无痛切日区，30/月 _202610](https://www.nodeseek.com/post-1005453-1)
- 
- 

- ## [我想用4carbon、hydrogen 怎么买Pro套餐好 - LINUX DO _202611](https://linux.do/t/topic/3168289)
01.                           学生会员 + 升级 建议日区比较合适
02.                           pixel 随时会掉，姑姑嘎嘎一般不会封号只会掉订阅
03.                           用量大的话土区 5X 性价比很高，但是好像已经关车了（不确定）

- 土区的 20x 出掉 flow（130 附近），再出掉 colab（200 附近），按 3000 里拉算，你觉得你还要付多少钱呢？
当然，不好的消息就是，现在我这边基本没法用，推理端返回太慢了，你想用也用不了，也可能是我被风控了。
md，就是节点被风控了我 c，gcp 自己的节点哈基米都哈气，换个自己搭的甲骨文节点秒通，给我看笑了。

- 出的话风险太高了吧 这些都需要你登录的
  - flow 拉家庭组，colab 只给 colab 权限就行了，我是直接找朋友在大学那边出掉的，明确他用途就是跑深度学习。

- 只要 pro 的话，日区学生认证，720 日元，30 元一月，比较合适，对了，pro 现在用不了 carbon

- 但是学生 pro 付费那个日区 30 块 额度也太少了吧两句话就结束了
  - 只要 30 那确实挺合适的，不够我可以多搞两个，我还以为要 1280 日元

- 走苹果土区，google 调价的话苹果会通知调价，没有手动确认的话默认自动取消订阅
所以为了留存续订，常规优惠有较大可能不调

- 20x 封车了，现在就 5x 土区了，除非你收别人没买贵套餐的便宜套餐

- ## [现在gemini 模型套餐如何选择 - LINUX DO _202611](https://linux.do/t/topic/3172792)
  - 之前那种几块钱白嫖的 Pro 现在都不能使用模型了，那现在怎么开新的呀，是在这里开吗？是不是最少都得是 Pro 才可以？

- 学生认证后，可以 8.99 刀一个月 AI Pro，还送 ytb premium。换成日区更便宜
- 建议日区学生认证，连续四年每个月 30 的付费 pro

- 这东西自己怎么学生认证呀？有没有代搞 d 的？
  - 站里有开源的项目 https://linux.do/t/topic/3133005?u=ezioaurora，也有佬的公益站 https://linux.do/t/topic/3142404?u=ezioaurora，还有我帖子也发了材料生成 https://linux.do/t/topic/3170767?u=ezioaurora

- 佬 弄成功了但是 领了一年 但是不能用最新模型那 咋回事
  - 免费 pro 现在还没上，后续会上的，现在只有付费 pro 才有
- 验证通过之后，点订阅要用外卡，国内万事达或者虚拟卡都行，验证 1 刀，大概几个小时会退
# discuss-llm-api-paid-cn
- ## 

- ## 

- ## 

- ## 

- ## 

- ## [希望佬能为我推荐一个DS的token足够日用的解决方案 - LINUX DO _202610](https://linux.do/t/topic/3041379)
- 我的推荐是 workbuddy → opencode/command code → cline / 各种中转站

公益绝大部分的 ds 是旧的，不是 1017 版本，并且有明显的量化痕迹，表现为思考死循环在唱歌，会很容易吃满 maxToken 死掉会话。不建议用所有的公益中转.

- cline 推荐度比较低是有什么原因吗
  - 计费不算透明
  - 渠道不算透明
  - 缓存命中不透明不稳定
  - 上述的顺序都是按这个逻辑。其中 opencode 要比 command code 缓存命中计费更透明一些，command code 在私人的网关统计里跟它文档的计费并不完全一致.
  - 以上负面用量越大越明显，不过你用量并不算大，所以可以从低价的试试。或者干脆用腾讯的 workbuddy 周边方案.

- ## [kimi现在老套餐大概是多少额度？新套餐又是多少？ - LINUX DO _202610](https://linux.do/t/topic/2978651)
  - 我感觉老套餐砍了一波额度之后，现在一个五小时 95 缓存大概也就一千六百万 token，一周大概是八千万 token。一个月也就是 3 亿多。新套餐额度是多少？
  - 199 老套餐，dsh 这边单会话统计的，可能统计有问题，但 199 老套餐现在绝对很少。

- 我旧 699 套餐周额度大概 5 亿，9697，左右缓存命中

- 就是很少，199 的套餐兑成美元额度和 gpt plus 差不多，然后 k3 的 api 定价还比 6.1sol 贵 50%，导致性价比比 gpt 低一大截，更别说 claude 了

- ## [Kimi 新套餐的一些疑问 - LINUX DO _202610](https://linux.do/t/topic/3022778)
- 飞书群有说好像新的 199 甚至不到一个亿 / 月

- kimi 和量大管饱没啥关系，老套餐的用量 199 档位就和 glm 的 lite 差不多，现在新套餐额度更少了  
- 我 199 的套餐，感觉和 glm lite 闲时的用量差不多。

- 老套餐也偷偷降额度，699 不够两天用。

- 旧套餐 也很快用爆 我 x60 plan
- 我两个 x60 plan，量只够帮其他 ai 忙分工一下工作

- 老套餐也明显降了额度，现在一个不是很大的任务跑了我 199 套餐 30% 左右的周限

- 官网看不到用量详细的，我只能感觉这两天新开的，用的贼快
  - 可以下个 tokscale 统计下。699 都 100 美刀了，放到国外买啥订阅不行。国模越来越没有买的性价比了

- ## [为什么感觉Deepseek也不便宜? - LINUX DO _202607](https://linux.do/t/topic/2671057)
- 用下来比 codex 和 claude 还是便宜很多。国产的主要是没芯片，很多人不想买梯子

- GPT 便宜是那些中转站吧， 如果买官方的那还是很贵的， DS 使用 API 调用，主为主力，整体每个月也会花费不少的钱， 比 GLM, K3 便宜多了

- 去看第三方 codingplan 就便宜了
opencode go (5 刀 15 刀 ds 官网额度 3x)
clinepass (5 刀 12.5 刀 ds 官网额度 2.7x)
commandcode go (1 刀 10 刀 ds 官网额度 10x)
还可以用别的模型

- ds 的便宜是相当于正价官方 api 来说的。gpt 中转这种夹杂很多灰色渠道的肯定是更便宜的。正价 pro 号池的 luna 都比 ds 要贵一点吧。当然 glm 和 kimi 是最贵的，定价高，但是订阅额度比 oa 少的多

- 订阅是在薅资本主义羊毛，api 才是企业真实可持续运营价格。 做为终端用户，怎么划算怎么用，可以看看第三方 ds 订阅

- 国外的订阅都是给几十倍 api 价格的额度
- 是最便宜的 api 价，对比 coding plan 肯定是不便宜的

- 拿官方 api 对比 codingplan 和中转站是不太公平，但站在用户的角度来看，ds 其实并没有多少优势…

- 各家的 coding plan 中的模型基本都是比 deepseek 的 api 要便宜的
哪怕是 gpt plus 的 5.6 sol 也是一样的
plus 给的 codox 额度每个月可以有 5 亿 token 左右（不考虑低价区，不考虑 tibo 随机重置）
简单来说就是 coding plan 比同模型的 api 要便宜几十到百倍
现阶段要大 token 基本得上 coding plan

- 算上工作能力更贵。 别人虽然贵，但是几轮对话就能搞定。 DeepSeek 虽然便宜，但是时间和 token 的用量可是多用了很多。 V4 预览版刚出来也没有让人眼前一亮的点，拖到现在更是没眼看。

- ## 💰 [为什么中转都喜欢1¥ = 1$ - LINUX DO _202607](https://linux.do/t/topic/2519401)
- 计算方便, 不然充值倍率加模型倍率
- 只需要看倍率就知道1元钱有多少Mtoken，方便对比和计算使用量

- 方便计算呀。又不是真实的钱，鬼管你真多多少呢。只要倍率设置好。那没区别的。

- ## [盘点目前可用的GLM-5.2渠道 - LINUX DO _202606](https://linux.do/t/topic/2458733)
  - 省流：付费订阅 OpenCode Go 综合最佳；免费尝鲜可以选官方 ZCode 或 阿里云百炼。

- devin(原来的windsurf)pro订阅可以免费用到7月5号，缺点是上下文只有200k

- 火山拉完了、lite用量少、工作台想看个额度还老掉线、然后也没有详细的用量统计、当然9.9体验一下还是可以的
- 而且还巨卡，除了他家的弱智豆包其他的模型几乎不可用，简直拉完了。 买过一次之后再也不碰，成功避雷
- 实则并非，用他自家豆包也会被路由到神秘模型

- ## [GLM lite套餐和OpenCode go套餐的用量区别 - 搞七捻三 - LINUX DO _202606](https://linux.do/t/topic/2444138)
- GLM Pro、Lite套餐额度( 有佬友说Lite月限非高峰期90M，高峰30M，Pro官网标注5x Lite(但是貌似没有5倍) )
  - 根据信息简单估算：3个Go基本平替GLM Pro，价格每月 [35+5(google账号)] * 3 = 120 元 < GLM Pro(149元/月)
  - 缺点是每月需要折腾新号5刀，优点是没有高峰期倍数

- opencodego多开的话一个支付宝账号可以吗
  - 我付了3个，应该可以
- 用支付宝付呀，得用外币卡。我之前试了支付宝显示40，外币卡33，一个号的go就差7元呢
- 没有吧，我用支付宝是 35r，跟外币卡没啥区别

- ## [GLM coding plan pro用量 - LINUX DO _202606](https://linux.do/t/topic/2404260/13)
- 5小时高峰期大概2000Wtoken，平峰期大概6000Wtoken。一直高峰期使用，一周大概1亿，一直平峰期一周大概3亿。
- 一天100M pro肯定不够用，pro周限量大概是150M左右

- 5小时上午用绝对超10m的，下午不行。

- [GLM coding plan的pro版本够用吗 - LINUX DO _202606](https://linux.do/t/topic/2397814/6)
- 一个人基本够用，用满周限大概是2亿token。非高峰

- 你如果一直避开高峰期使用 基本是够的，月pro套餐大概是15亿左右把, 尽量上max, 可以不用心疼猛蹬，不过大概率抢不到

- ## [有一说一，智谱的官方套餐完全没有性价比了吧 - LINUX DO _202606](https://linux.do/t/topic/2405897)
  - 以我订阅的MAX举例，我大概非高峰期用了2亿左右的token，就用掉了周限的百分之19。估算一下一周非高峰期也就10亿token。这是469块钱。
  - 然后这么贵的价格下，在今天工作日10点开始，就处于不太可用的状态了
  - 我没想到能快到这种地步。缓存命中好像完全没用。用多少就消耗多少。搞得我都不敢在2点之后用了
  - 对比一下1200一个月的GPTPRO20x。智谱这个套餐完全不划算了吧。而且这套餐还不是想买就买的，要抢购的。甚至还要加钱上闲鱼的

- 订阅怎么都比直接用API划算，至于各家厂商的订阅互相比较，这个变量太多，也控制不好，只能自己亲自用，体感上感受，然后看划不划算了。
# discuss-中转站
- ## 

- ## 

- ## 

- ## 

- ## [关于我开了1个月不到的商业中转站，但是亏损了接近3-4万？ - LINUX DO _202610](https://linux.do/t/topic/3035608)
  - [AIAPI ](https://cn.aiapi.bot/dashboard/model-prices)
  - 在 Tibo 大人没有砍 20X 额度之前是这样的, 最终不考虑降智封号等因素 单号利润营收 2320 成本倍率≈0.07
  - 砍订阅额度, 当前单号利润在完全不降智不封号的情况下≈700 成本倍率 0.14
  - Tibo 叔叔一手超绝降智啊，亏出去多少号不说，还经常高负载不可用, 
  - 只要你持有一个旗舰或者专业套餐，可以享受超低价的 CCMAX，最低是 0.55 倍率。 这价格你去外面提着灯笼也找不到吧。
  - 除此之外我还经常想方设法发兑换码 / 套餐，各种爆金币，缓存低于 90？补了，全部退款。 在我没有任何盈利的情况下大肆挥霍，最终造成的局面就是标题，一个月亏了 3 万不止。
  - 对此我采取的措施只能改动订阅和倍率，也相对应的做出了已有余额和订阅的用户的补偿。是的你可以骂我没有契约精神，我也没想到过会走到今天这一步，我只是想让我的站点活下去。
  - 我愿意承担大部分这次涨价带来的用户损耗，用户的余额和订阅都已经出了相对应的额度上调方案，保证用户手中留存未消耗的额度 / 订阅没有过度缩水。同时开启 7 天的充值 10% 赠金。

- ## [求中转站推荐 _202608](https://www.nodeseek.com/post-885802-1)
现在claude中转大批量涨价
之前0.7 0.8 (CNY -> 1 USD)
现在都是 1.2 1.5 了 好生悲痛

有没有推荐的中转站
claude便宜点的 满血
还有国产模型 qwen3.8-max kimi-k3 GLM-5.3 这样的拿来映射用

- ## [自己实测过的AI API中转站评测与推荐 _202604](https://www.nodeseek.com/post-685232-1)
📌 PackyCode
PackyCode 大约是24年底25年初开始活跃, 是国内比较早针对Claude Code进行优化的供应商.

这个站点与开源社区互动比较频繁, 站长在x上也非常活跃, 客服响应比较快. 随着发展, 这个站已经是很多中转站的上游供应商.

2026-4-3 更新, 现在最便宜的是Sonnet4.6 是人民币¥2.4(进)12(出)/一百万Token, Opus4.6是人民币4(进)20(出)/一百万Token 质量一般.

质量较好的渠道是 Sonnet4.6 人民币 ¥7.5(进)37.5(出)/一百万Token, Opus4.6 12.5(进)62.5(出)/一百万Token , 几乎不注水

Codex现在是人民币¥1.25(进)7.5(出)/一百万Token

Gemini现在好多渠道都用不了, 或者响应速度巨慢, 用下来只有PackyCode速度是最快的, 质量还可以. 价格是 Gemini 3.1 Pro是 人民币¥6(进)36(出)/一百万Token.

他们对于国内的模型支持比较全, 支持阿里百炼的api, MiniMax(官方价格的5折), GLM(九折).

新人注册送1元, 可以先试试再决定购买. 最少充值50块, 支持开发票.

📌 RightCode
就是为编程准备的, 只支持Claude, Gemini和GPT的接口.

~价格很便宜, Kiro逆向的接口大概是官网的0.4折. Opus 4.6 反代的价格是人民币¥1.5(进)7.5(出)/一百万Token, Sonnet 4.6的价格是人民币¥0.9(进)4.5(出)/一百万Token ~ (2026/3/22更新, 但是反代渠道最近不可用)

值得推荐的渠道是 /claude 渠道, Sonnet4.6 价格是人民币¥4.5(进)22.5(出)/一百万Token, Opus4.6 价格是人民币¥7.5(进)37.5(出)/一百万Token.

质量也不错, 对的起这个价格.

~Codex有月套餐, 50人民币一个月对应每日可用60$+昨日未用完的额度, 80人民币一个月对应每天120元+昨日未用完的额度. 是目前看到最便宜的.(2026/3/29更新, team没了, 月套餐也没了)~

GPT 现在比较划算一点, GPT5.4 是人民币¥1.25(进)7.5(出)/一百万Token

Gemini系列的接口也很便宜, 大概是官网价格的1折.

有网友说有时拿别的模型掺水, 我自己试了一段时间还好.

最少可以充1元 , 获得5元的额度, 先试试效果.

文档非常清晰, 接口响应速度比较快.

📌 Poixe AI
这个站是一个从 2024 年开始做, 在中转站里, 算是干了非常久啦

整个站的风格我很喜欢, 不是审美疲劳的New API的这种风格.

支持 GPT, Claude, Gemini, DeepSeek, Doubao, Qwen , Grok 这些模型.

不同级别会员价格不一样, 充一点钱就能Vip1, 能八折.

Sonnet4.6 的价格是人民币 16.8/84 一百万 Token, Opus4.6 价格是人民币 28/140 一百万 Token.
GPT5.4 价格是人民币 14/84 一百万 Token.

价格是不便宜. 我试了下接口, 接口质量是相当好, 完全没掺水, 速度也快.
网站上提供一个免费的接口, 譬如 GPT4o这种.
支持开发票.

总体来说, 这个适合企业客户, 质量好, 价格也在这里摆着.

btw: 这个站点的域名老容易打错.

📌 DawCode
2026年新开的一个站点, 提供Claude, GPT, Gemini三种类型的API.

现在的价格是, Opus4.6 是人民币¥7.5(进)37.5(出)/一百万Token.(估计是因为最近风控严)

有套餐, 但是价格一般, 最便宜的是188一个月, 每天只有10元的额度.

提供了几个线路, 但是接口响应速度一般. 但是看监控稳定性还可以.

我试了下MAX和给Claude Code的接口, 质量还挺好.

优点是新用户注册送4块钱的额度, 每天可以签到送一些额度. 很适合进行尝试, 感觉不错再充钱

- ## 💰 [用了一个月中转发现他们的BUG渠道也没有官方20x便宜啊 - LINUX DO _202608](https://linux.do/t/topic/2771925)
  - 已知一个月 30 天，一周 7 天，pro20x 一个月一千块，由此可得 官方 = ¥1000 ≈ 13B
  - 搜集了站内佬们 pro20x sol 的 7d 数据，基本都在 $2k-$2.5k 额度，蹬满 3B 左右
  - 而从我用的 6 家中转取平均价 ¥100 ≈ 0.86B，换算后为 中转 = ¥1000 ≈ 8.6B, ¥1000 ≈ 8.6B
  - 而且我这 6 家中转全部下架了 luna，我就算想测算综合 (sol 调度 luna) 消耗都没法搞
  - 为什么突然发这个呢，因为中转今天一天都不稳定，一个任务时不时重试，闲的思考人生了 
  - 自己没卡能开是最烦的，几个平台都没下卡
- 对于用量大的，官方周限能跑完的，那肯定是官方划算。
- 中转站只是随充随用, 不用盯着额度重置的周期

- 主要是中转看上去比官方便宜，如果全部用 sol 并且不炸缓存 (上游号死了连带会话重试几次缓存率莫名其妙就跳水) 的话差不太多
  - 我寻思我好像没有必要全用 sol，可以让 luna 做 subagent 来压低开销的，中转压根不给用，这一下就拉开差距了

- 佬可以找代充 然后走菲区很便宜 980 代充收点钱 1200 左右 20x 一个月很舒服的

- 本来就是如此，尤其是有重置的情况下，不过现在基本是表演式重置，有能安装 chatgpt 的 iPhone 或者 iPod 可以试试充值点卡开。

- 办张 visa 卡也不难啊，我以为很难，结果上次玻区出来后，我自己上招行 app 在线申请办了一张秒通过，第二天快递就给我寄到了，然后成功开了玻区的 20x 

- 为什么你可以，我招行全币种白金也是 visa 啊, 我直接被拒绝支付
  - 套一层 google pay 或 apple pay 就行，GPT 是没有抽成苹果 / 安卓税的
- 他那是套一层，直接就是不行的。apple 的话还需要用礼品卡
- applepay 不行的，直接透卡号，礼品卡倒是可以
- 网页端，即使用 google/apple pay, 还是会把卡头传递给 chatgpt, 然后就拒付了，我是在 google play 里订阅的，缺点就是要多付钱.

- 之前玻区的 bug，800 上车 20x，按照一星期 2500 刀，倍率也才 0.08，老划算了 

- ## [算了一笔账， AI 中转站有那么赚钱吗？ - V2EX _202608](https://www.v2ex.com/t/1233419#reply9)
  - 好奇进去看了下几个站，充值 ¥1 = $1 ，最离谱的分组倍率还能做到 0.1x
  - 按这个计算，最划算的 ChatGPT Pro 20x 一个月保守算 8000 刀，如果排除掺水或者日抛、bug team 啥的，这价格不是做慈善吗？

- 你要是按正价去开，那肯定不盈利。他们都是一些 bug 号、试用号、各种黑卡黑冲组成的号池，成本极低

- 都是日抛和 bug team 的，现在账号都是月限能把额度全登完就算赚，有些都是小时抛

- 中转可不是靠这个赚钱的，赚的就是用工具注入偷 key 的钱

- ## [最近尝试当gpt号商了，一个月了各种踩雷！ - LINUX DO _202607](https://linux.do/t/topic/2650551)
- 最近在某平台上发现了很多的 gpt 会员白嫖成品号，经过日常使用测试稳定，我就突然感觉这个东西确实可以做，然后就抽课余时间来搞这个东西，主要经营的平台是咸鱼，淘宝也搞了一下，但是一直被警告，而且自己多平台属实应付不过来就暂时放弃了。目前经营一个月，已经积累了 200 多客户，客户粘性还可以，经常来回购，甚至直接对接了一个开发公司，目前看反馈来说应该是挺满意的（因为公司员工有人私下找我买给家人用）。讲一下我一路走来踩过的各种坑。

首先就是被各种骗钱，其实这短短一个月我已经被骗了三次，第一次的金额最大，大概是一千左右，这个纯纯是因为鬼迷心窍，利欲熏心了，当时刚起步对整个市场的行情定价不太了解，我第一个供货商给的价格还挺高的，然后这个骗子这给的价格大概是第一个供货商的三分之一，当时凌晨两三点给我激动坏了，就感觉自己要发财了，现在想想也挺傻的，真的有这么低价的货源，其他都不用干了，后面就是交了钱订货然后对面直接跑路了，因为支付方式的原因这个钱也没法追回，对于一个穷逼研究生来说，真的是一笔巨款了，当时真的心态爆炸，不过现在想想也是一个好事，起步被骗点后面就长记性了（实则还被骗）。

第二次被骗是因为我在干了一个月后经过一段时间的爆单后，咸鱼流量一直起不来了，当时我就很急，然后网上各种搜，最后目标锁定了一个什么店铺项目陪跑，收了我 300 块指导我整改店铺。结果就是收完钱给我发了一个拼夕夕几毛钱的咸鱼运营资料，然后问他什么东西都是支支吾吾啥都不会，当时也是很无奈了，后来也就天天没事消息轰炸他，就当找个陪聊了，这两天有点烦躁，我就去他的 dy 营销群私信群友注意别上当，也挺能解压的哈哈哈，继续潜伏，让骗子挣不到一毛钱。经历这两次被骗后真的意识到自己真的还是学生思维了，真正社会不是所有人都有底线的，与陌生人交易一定要小心小心再小心，大家为了钱真的可以不择手段。

第三次被骗也是因为货源商，其实这次到也不算是被骗，只能说是被坑了，因为我主营的的 gpt 成品号，我刚开始是卖带质保的，一般就是质保 15 天或者 30 天，因为我的客户有一部分用 codex 经常出现额度不够的情况，我就想找一些日抛的号一单挣个几块钱给大家应急用了，最后在这个货源商便宜买了 200 多的号吧，还没开始卖就全死了，后来和我的稳定货源老哥讲，然后他告诉我这个人的风评一直不好。不过也还是挺幸运的，一开始遇到的货源老哥，虽然贵一丢丢，但是很靠谱的，号死的快或者被批量了，一般都补给我了，我有接码的需求也直接给我开接码号了，赞赞赞！

这一个月除了被骗外最大的危机就是 OA 大规模封号了，因为最近大更新，杀号很频繁，而且我是带质保卖的，比如就是质保 15 天，封了就换号，这就导致每次 OA 杀号我都得损失一大笔，这两天 OA 直接封锁所有渠道了，现在基本全网出不来号，然后我就给客户说真干不下去了，我把售后处理完再解散群聊，只能说其实这东西本来也挣不了大钱，为了这点钱也没必要昧良心，感觉这也是我能在一个月积累两百多个客户的原因。

除了这些还有就是平台的糟心事了，平台违规这个做过咸鱼虚拟的应该都知道，其次就是白嫖怪，用完直接投诉，你不同意直接平台介入，你不仅百分百败诉，而且号可能就没了。

除了这些糟心事这两天也还有一些很让我爽的客户，有时候人与人之间的信任真的能带来很大的动力了，最后我想的就是这波扛过去稍微改变一下经营模式，针对不同的用户群体出不同的方案了。

- 这个真得为我自己洗白一下了，很多人误解就是我们这种代理号商能狂挣，实则不然，我刚开始卖 60 左右质保 15 天，其实我进货价最低的时候也是 10 来块了，遇到大封禁的时候基本每天都裤裤补号，然后有的单子到后面也是纯亏钱，当然可能是我经营模式的问题，但是真的没那么赚，还有一种就是没质保的，但是那种号按最近的行情也是十几块钱，我感觉这种虽然一单多少稳挣但是积攒不住客户，除非价格特别低，我目前是没这个实力的，其实除了源头货商，其他代理都是挣一个辛苦钱，有良心的挣少点多攒点客户，昧良心的挣点快钱。我后面也打算改一下经营模式了，让客户自己选

- 人一旦在高利诱惑下很容易上头，现在大致对市场价有了解了，不那么容易被骗了

- 如果只是用网页，不如正规冲省事。卡冲菲区 + 免税成本大概在 110 左右，ios 和谷歌可能会便宜点，但是还是卡冲稳一些
  - 感觉这样还不如用中转，用多少充多少，想聊天接进 cherrystudio 什么的也行，codex 也能聊

- ## [别只看0.01倍率，中转站计费的几个常见猫腻 - LINUX DO](https://linux.do/t/topic/2572618)
- 常见的几个地方：

充值比例
有些站是7元人民币兑换1美元额度，有些是充值1元送10个额度。站内余额只是商家定义的数字，充值后显示得多，不代表真的便宜。

输入、输出单价
以GPT-5.5、GPT-5.6 Sol为例，标准短上下文价格大致是：

输入：5美元/百万Token
缓存：0.5美元/百万Token
输出：30美元/百万Token
有些站充值送得很多，却把模型单价调高。看起来倍率很低，实际上Token一点都不耐烧。

缓存命中率
Codex这类长会话场景，缓存通常会占输入的大头，正常使用一段时间达到90%左右并不奇怪。

如果相同模型、相同客户端、相同任务，在某个站的缓存率明显低很多，就需要注意。不过不能只看一两次请求，要跑一段时间再判断。

缓存价格
正常情况下，缓存价格只有普通输入的10%左右。

但有些站把缓存也按照普通输入价格计费，相当于把缓存价格提高了10倍。即使页面显示 0.01 倍率，实际效果也可能接近 0.05，甚至更高。

分组倍率
也就是最容易看到的 ×0.01、×0.02、×0.1。但它必须结合充值比例、模型单价和缓存计费一起看，单看这个数字没有意义。

- 按Token计算更适合快速对比；按请求次数误差会更大，因为每次请求的长度不同。
  - 总之，不要只问这个站显示多少倍，而要看：实际支付1元人民币，到底能跑多少Token。
  - 这个结果，才是把充值比例、模型价格、缓存计价和分组倍率全部算进去之后的真实综合成本。

- ## [中转站运营快一个月了，中转运营现状与成本分析 - LINUX DO _202607](https://linux.do/t/topic/2642469)
- 一、市面 GPT 倍率与号池来源
当前常见倍率区间：
0.02、0.08、0.17、0.25、0.35+

不同倍率通常对应不同号池来源：

倍率	来源说明
0.02	K12 或 “爆炸车” Team 号，额度低、价格便宜，若能顺利跑完可达此成本。
0.04（部分爆炸车）	正价 Team 开多个子号，通常 1-2 小时全挂，现每号限开 40 子号，基本已衰落。
0.06–0.08	多为 Plus 号，少量爆炸车混合。Plus 拿货价约 6–8 元（卡网售价 10–14 元，2026.7.23），受提链困难、阿三扫码慢、涨价及 OAI 风控影响。
0.15–0.17	多为 Pro 号，但大概率是黑冲号或略亏本的低价 Pro，也可能混少量 Plus。
0.25 左右	Pro 号基本不亏，但盈利有限，需跑满 3 周周限才能回本。
0.35+	若能跑完 1-2 周即盈利，重置则更优。

- 二、成本与风险细节
01.                   K12 与爆炸车
K12 仍活跃，但号价从 0.1 涨至 3.5 元 / 个，且不保质量。
此类号仅适合中转，自用极易亏损，中转也大概率砸手里。
01.                   Plus 号（0.06–0.08）
当前拿货 6–8 元，1000 个号中约 80–120 个会被封禁，其余正常用完，额度约 80–120 刀 / 号。
以 6 元 / 号计算，基础倍率 0.06；定价 0.08 需覆盖封号、服务器等成本，利润微薄。
部分掺爆炸车的渠道可做到 0.06，但我暂无此渠道。
01.                   Pro 号（0.17–0.35+）
0.17 档多为黑冲或亏本 Pro，当前 Plus 稀缺下 Pro 成为主要选择。
0.25 档回本周期长，盈利有限。
0.35 + 档若跑完周限即盈利，重置更佳。
- 三、稳定性 vs 价格：两难平衡
运营越久越意识到：稳定性比低价更重要，理想状态是兼顾两者。

日常低价 Plus 号池（0.06–0.08）在风控宽松时稳定，但 OAI 风控升级时：
Pro 储备不足 → 用户并发 429
临时补新号易被封
不补则服务中断，补了成本上升却无法提价，陷入死循环。
低价站点跑路常因成本不足以支撑高价号池，而高价 Pro 池又无人使用，同样亏损。

- 四、蒸馏问题带来的额外压力
帅站目前 “肥波” 延迟极高，主因是工作室 / 高校等机构为课题研究进行批量蒸馏，大量消耗额度，而 oups 等模型几乎无人使用。
这种模式导致账号被识别为蒸馏行为而封号，或额度未正常跑完即亏损。
部分站点通过上调肥波价格、下调其他模型价格来平衡，我们仍在寻找解决方案

- 五、行业感慨
做中转能学到很多，但盈利能力远不如直接倒号。
昨日多购 4000 个 Plus 号，加价 2 元，凌晨售罄，净赚 8000 元；但今日号荒，结果导致中转服务下午两点即无号可用，世事无常，大肠套小肠。
我们站一天一般 4000 个 plus 号就完全够用了，但是偶尔有点意外 不小心买多了

以上就是最近的一些碎碎念，希望可以给有想法做中转的朋友们提供一些帮助

帅站之前一直秉承着，中转价格高，简直就是宰客的想法，现在是有一些改变的
部分同行的价格高一些或者低一些，其实就是运营的方式不同
高价往往会带来更加稳定，如果我们有更多的利润，可以用于日常养号，那在应对低价账号缺失的时候，就有足够的经验和能力来维持

- 一天 4000 个账号，plus3 天一封的话，就算按 8 块算，现金流也达到了 3.2w！ 基本每天都用完的话，每天的资金流这么大哇，能覆盖成本嘛 
  - 运气好可以

- 中转这一个，一个月纯利能有多少
  - 还没做一个月，大概纯利在 2-5 万，我是三人工作室，如果量大的话，可能可以 20-40 万, 前提是足够稳定的客户

- 我一直有个疑问，为什么有渠道的号商不自己做中转，或者做中转的不尝试研究自己产号 (这段实践 OAI 风控变动剧烈，站长们精力有限可以理解，但如果中转站这块业务稳定后，佬会有自己去研究渠道的想法吗）
  - 每个人的精力都是有限的，当你开始琢磨号商产号的时候，你就很难再分出时间去琢磨中转，你光分发账号销售就没什么精力了。同样的，做中转以后，我就很难自己琢磨手搓号了，因为花钱远比时间来的好
- 是的，我之前有渠道的时候往往不屑于友商的高定价，但是等到炸的时候才会羡慕他们平常养号的资金可以在号荒的时候抵御，平常没号荒的时候利润也舒服。做低价不一定是一条好路线。 当渠道潮水褪去，如果日常没有高价养 pro，这时候就捉襟见肘了，而且你补号的速度没封号的速度快
- 中转站主要看大封号的时候抗风险能力如何，有 bug 号的时候看不出来什么，全网断货的时候就能看出门道了。
- 为什么不把号商和中专同时运作吗？这样不是抗风险能力更好，且多一条变现渠道吗
  - 我们尝试了，发现号商和中转都不一定是最赚的，中间的这一手转售商可能才是最赚的
- 卖号的要琢磨研究技术，中转站研究运营，，两个都做的研究奔驰还是宝马

- 卖号挺赚钱的 混到源头了一天流水都挺多
  - 是的，卖号比中转赚点，量大管饱，还不用售后
  - 我们卖的号都是中转用的，无质保的，卖散客你还要教人家怎么用
- 确实，卖号的话就将封号带来的不确定性转嫁给了中转
- 搞中转站的太多了现在，不如直接搞卖号，专门卖中转站

- 目前日抛 plus 是最优解，5h 限制没了，成本挺低的

- 目前 plus 都是 3 天抛，tibo 封号时间不定，没很大的意义
- 如果你是一手的话，基本上加 2-5 元都卖的出去

- 一手中转价格就是 6-8，今天涨价市场普遍是 12-18

- 赚钱是肯定多少赚点的，毕竟资金流就摆在这里，稳定的企业客户，还有其他的高价客户，蒸馏客户，批量客户，公司客户，这些都可以带来高额收入，哪怕你一个回复赚 0.0001， 赚的是量的钱

- pro 做到 0.2 以下的方式有很多，比如还可以直接掺 plus

- 基本和我想的一样，但是其实我做个公益站试了个 Pro 发现 Pro 其实成本倍率 0.09-0.11 左右。 炸车 team 确实是目前市面上便宜 codex 的来源。
  - 如果 0.09-0.11 的话，证明你号还可以，用户也没人搞破限，但是等你体量上去了，你就会发现有的时候恶意很多，批量扫 5.4mini 的，问 duping 合成的，怎么逆向的，CC 攻击，批量注册薅羊毛，都会有各种各样的问题

- 好奇渠道都是去哪里找的啊，是飞机上吗
  - 十个飞机 9 个骗，我已经交了好几次学费了

- 你看我公益站为啥 gpt-5.6-luna 关了
  - 跟 5.4mini 一样，批量会导致账号受限，容易封，还有并发高拿去做翻译的，游戏的，订阅号没办法跟 api 一样，支持高并发
- oai 的小模型，可以很快的回复，然后又便宜，有很多人拿来作为攻击别人站点的手段，比如说我用你站点，你没限制并发，那我就 5.4mini 两万并发，你不仅所有人都没法用了，而且还会封号
- 其实可以理解为 luna 和 mini 是恶意测活最喜欢的模型

- 
- 

- ## [【帅API】公布帅API目前全部收益，以及运营方式 - LINUX DO _202607](https://linux.do/t/topic/2563086)
- 我们的号池组成主要由
  bug team（目前全网拉闸）
  首月免费plus（目前基本拉闸）
  黑冲号（基本拉闸）
  pro正价号（没限制破限一直死）
  kiro号（kiro池里面）
  ccmax号（纯小黑开号，封了就当地银行介入退款）
  一些我们确认过技术手段，并且验证过号池的上游

- 目前营业实际收入
几乎为0而且倒贴

主要原因是5.6没出之前，我们依仗着自己开的bugteam，几乎0成本的为所有用户提供token，但是因为现在的bugteam是正价开通母号，所以美元还是花了点，成本倍率约为0.016

我们日常卖0.07，但是实际上在群内提供0.01-0.00001的价格

在后面bugteam的成本提高，倍率约为0.03，但是实际上在群内依旧是0.01-0.00001的价格，短暂的提高到了0.03

在5.6模型出来的当天，我们就上线了，但是没上线动态收费，我们最贵的pro分组0.17，实际价格跟0.1倍率差不多，因为没分档，这天亏损非常的严重，bugteam因为缩水，5.6模型只能跑大概100+刀
同时一整天都保持0.03的低价价格，但是不太敢发在站内，因为这几天遭到的攻击也很多

成本上，除了账号成本还有
富可敌国月充值4200元
服务器是OVH的独服 一个月2100元左右
网络是cf的网络（买了240刀年费会员），以及cnm的cdn亚太加速，部分支付接口是edgeone防护

- 在上线后遭遇了邮件接口攻击，注册充值批量扫5.4mini攻击，支付接口ddos攻击，自建邮箱接口攻击等

- 点进来的时候我预想你的实际盈亏是保底亏 3000. 甚至服务器费用占亏本大头.
  - 实际上账号成本是大头，后面两天日均3000+账号获取了，我们自己搓不出来，全网买，价格从4一路到15了
  - 两个人，三班倒，我已经好几天没睡超过5小时了 

- claude号池因为前段时间不是主要运营目标，我们容灾做的不足，最近会加强 

- 之前有想过搞中转，后来发现其实没想象的好赚，太卷了，主要最烦的还是没有稳定的货源渠道，得每天去烦怎么搞新的低价渠道，封号得一直补号，感觉累死了。

- 一直想用，就是发票门槛高了点，怕用不到1k没法开票得自费了。申请降低一些，有手续费也行呀
# discuss-llm-api-auto-register
- ## 

- ## 

- ## 

- ## [本地跑通gpt注册机、爽用gpt-5.6-luna-跑通流程分享 - LINUX DO _202608](https://linux.do/t/topic/2743741)
  - [[开源推广] 取之于佬，用之于佬，魔改之前一个佬的GPT协议注册机增强现已适配3个指纹浏览器、7个邮箱服务商、自动Codex授权上传CPA/Sub2Api、对接UPI/PIX提链服、Codex Agent Token（跳过接码）、查活 - LINUX DO _202607](https://linux.do/t/topic/2560041)
  - 本帖核心是跑通注册机接码流程，不在于接码是不是最低的价格，成本是否高很多，因为有更便宜的渠道，大家可以自行尝试
  - 无需家宽 ip，我这里用的美国的节点
  - 这里我用的 RoxyBrower，这个需要到他们官网去下载客户端安装到本地（自行搜索，这里不发，发了可能被有些人认为我在引流）。免费版 4 个窗口，够用了。

- 

- ## [【开源】fuckoai：Linux 服务器版本的接码codex free注册机；走号商的路，让号商无路可走！ - LINUX DO _202606](https://linux.do/t/topic/2326247)
  - 都要接码， herosms 0.05 刀一次

- free 号 codex 登录要二验。free 的路是走不通了
- free 好搞，二次接码难如登天啊。。长效接码贵的一批，成本疯涨

- 佬，想问下这个临时邮箱接口地址是怎么填，我现在用你的项目可以注册账号了，但是不能绑定邮箱，如果说用到 sub2api 的话需要去网上找个临时邮箱的网站接码? 用的什么域名邮箱呢?
  - 我自用是.vip 的域名，稳着用了三个月了
- cfworker 的自建 tempmail

- 每月刷新，我自己的号基本都能活下来，自己的号用的放心
# discuss-llm-api-sms/sim
- ## 

- ## 

- ## 

- ## 

- ## [你们gpt账号 怎么手搓的 还是用注册机 有教程吗 可以有偿 - LINUX DO _202607](https://linux.do/t/topic/2659198)
- 如果是一个号成本假设是 4 毛的话。额度 4 刀，那岂不是跟 0.1x 的中转站差不多了？
  - 现在平均只有 1.15 刀，完全搞不了了

- 第一，官网注册登录

第二，登录 codex，接码手机号

有没有注册机不太清楚，成本太高了，一个 free 号也就一两刀额度，接码可能回出现二次接码，临时接码只能应对一次

- 我是用的这位佬的接码注册机，上周末一口气搞了一百五十多个 codex 账号，一个号接码成本在 0.6r 左右
https://linux.do/t/topic/2326247
要准备一个 cf 上的域名邮箱 (我用的 vip 结尾的), 然后还要一台 ip 稍微干净点的小鸡，接码用的 herosms

但是前天下午那波官方炸了两次，导致我的号很多都要二次验证，在这之前我用的都很稳，而且这个帖子的原贴主注册的账号，特别稳，一直到现在都没掉，快两个月了

👀 我是用的 herosms, 最近几天接的一般是哥伦比亚，巴西，智利，墨西哥之类的，但是还是会被二验，之前一口气注册的 150 个，过了大概一周，全死 TvT, 现在我只敢一天注册一两个了

- icloud 邮箱 + 短信验证码 + 美国 vps , 走浏览器自动注册。

- 问题是难道不会被封吗？我之前 5 月底那一批 free 号被杀的干干净净，用一个死一个，可能是我域名邮箱已经被盯上了
  - 跟服务器有关吧，icloud 邮箱注册的，我最近比较稳，对账号不过度使用。

- 最近死的比较少，我里面有 300 个账号活了 2 个月。一个成本 2 毛 - 4 毛。

- 我之前是在 heroSMS 上借码，但不清楚现在还可不可以
  - 是的，就这个。我主要在这个平台接码。

- hero 上面没那个忠诚计划的话，码都挺贵的
- 忠诚计划。一周冲 10 刀以上，运气好可以做到每个号 0.02 刀左右。

- 你别说好像还真的降了对 free 的风控，我刚刚试了一下之前有幸存活的号，现在测试连接都还是通的，之前那段风控的事情，发一个 hi，下一秒再发就寄了

- 要站内找找之前浏览器自动注册的，我改成自己纯服务器用的，本地目前用不了。

- ## [giffgaff 难民看过来，ctexcel 出了1英镑领卡活动 - LINUX DO _202608](https://linux.do/t/topic/2683435)
- 低成本保号还是乌龟卡（esim.gg）更好，这个貌似该规则了 7 天就得充值余额一次

- ## [关于gpt接码 - LINUX DO _202608](https://linux.do/t/topic/2756181)
- 除非你是用完就抛啊 不要接码 自己的号不要接码 后面出二验 号彻底废了

- 绕不了，如果是自己的账号最好买个国外的卡，接码也会有二验的，如果是 free 号池就随便了

- 接码可以看一下 HeroSMS 这个 app，但是现在好像 codex 有风控，不同账号额度不同，很多缩水特别严重，不知道 free 账号有没有这个问题
- 就是用的herosms，然后我发现只用个手机号，不用验证码，就相当于不扣钱。不过如果你取消了订阅，再用原来的信息来订阅的话要二次接码，我换了个号就没问题了

- 如果你有苹果设备，可以考虑一下 talkatone，类似 Google voice 但是可以接码
  - textnow、textfree 也不错，安卓设备也能用，还有免费号码可以试用，但对网络环境要求比较高，要购买的话成本也偏高，长期自用的号可以试试

- 自己的号用的 CTEXECL UK，月抛与日抛用的接码。

- 直接买 rt 日抛号吧，不然还要花钱接码，到时候号也是一样会死。

- ## [gpt接码平台求助 - LINUX DO _202608](https://linux.do/t/topic/2698934)
- 日抛就 hero-sms 或 5sim，长期就买 esim

- 巴西和哥伦比亚，但是基本上成功率都不是很高

- 我最后闲鱼买了一个，不到 2 块。二验先不管了
# discuss-llm-api-payment
- ## 

- ## 

- ## 

- ## [[慢讯] commandcode 已支持微信支付 - LINUX DO _202611](https://linux.do/t/topic/3154807)
- commandcode 现同时支持微信和支付宝
微信支付需要切换至美元

- fast (latest) 是官方，今天刚测的模型指纹

- ## [请教Apple 礼品卡刚兑换是不能用吗，充值Claude跳到Apple网站需要申诉似乎 _202609](https://www.nodeseek.com/post-949144-1)
- 我也是这样 申诉后就能用了 审核了10天

- 可以用，你这应该是暂时风控

- 我是在Apple support里去申诉的

- ## [苹果商店礼品卡内购Claude pro稳吗？ _202610](https://www.nodeseek.com/post-956559-1)
- 内购不知道，但反代属于往枪口上撞。
a/ 可不是o，反代只给你降智，封号不退款了解一下。

- 稳呀，但也只是说支付方式稳，使用环境不行也是封号

- 挺稳的，用了几个月目前没问题

- 礼品卡买很稳定
- 我是在支付宝上买的，支付宝有个pockyshop
- 我自己是用的att家宽

- 我之前稳定用了好几个月，然后脑抽了一下连接了一下香港节点，然后半小时之后封号了。

- 比他便宜点的就是Novix Link的Cox家宽（99元）以及Blossom的Verizon家宽（20美元），独享的再应该就没有更便宜的了，干杯云好像也140左右，但其实没有必要追求独享，我感觉NAT就够了，懒猫云什么有很多NAT的商家价格其实不高

- ## [美区礼品卡充gpt 5x 无果，转手订阅claude pro ，看看什么时候封[9月20日早开通，已存活10天] - LINUX DO _202610](https://linux.do/t/topic/2968634)
潜心学习站内各位佬的焚决，过程如下：

参照站内 VPS 自建攻略，搭了一个 BWG 美西节点；
小火箭连上节点，在 iPhone 上注册了一个全新的谷歌账号，全程没弹手机号验证；
之前一直用 Edge，这次专门下载了 Chrome 用于注册 Claude，打开 Clash TUN 模式全局接管，登录谷歌账号时弹出手机号验证 —— 直接上 +86 手机号，验证通过；
使用谷歌账号成功登录 Claude。
用美区余额订阅，没有弹 KYC，开始爽蹬。
只在 claude desktop 中使用，至于什么住宅 IP、时区、语言，都没设置，主打一个裸奔也成功。

- ## [ios买美区claude是不是能稳点，有没有礼品卡渠道 _202608](https://www.nodeseek.com/post-863154-1)
- 礼品卡上苹果官网买啊... 有 visa /万事达 就随便买

- 苹果官网买比支付宝买会便宜点么
  - 不会啊, 只是安全而已. 你别的渠道买, 遇到黑卡就寄了

- 买不是问题, 关键是你使用时，Claude Code肯定有后门来判断你是否在国外

- app store购买，封号只有第一次能退，后面再想退就看你个人能力了

- ## [求助：Claude用google play礼品卡支付显示礼品卡是美区无法支付 - LINUX DO _202608](https://linux.do/t/topic/2830377)
  - 今晚在蚂蚁上买了美区礼品卡，但无法在 Claude 上使用，显示礼品卡是美区无法支付要怎么解决呢？Google 账号都是美区了，实在无法理解，但有个问题是在支付的时候是显示 5X 是 125 美元的不知道是不是 Claude 在手机上认为不是在美区

- 建议佬放弃吧，Google 这个 礼品卡很难弄的，我账户里面都有 10 刀好几年了，都没用掉，当时还是 ai 还没出来的情况

- 谷歌礼品卡，买过才知道，除非肉身在当地，否则根本充不进去。这是我付出了 20 美元才明白的道理。

- 这个问题解决不了，已经变得非常复杂的
甚至有不少论文分析 Google 如何上报分析指纹判断设备实际位置的
和你账号区域 IP 无关，只和设备到底在哪有关

- ## [claude 用 google pay 订阅 pro，招行 visa 全币种、葵花 master、工商 master，全部拒付 - V2EX _202608](https://v2ex.com/t/1236430)
- Claude 会平等的拒付一切大陆、香港、澳门的卡，它是根据卡 Bin 也就是卡号前 6~8 位识别的，所以你用这些国内发行的卡肯定是拒付的。

就算你套 Pay 都没用，因为所有 Pay 都是钱包类应用，虽然传的是 DPAN Token 卡号，但是一样可以查发卡行和发卡国家/地区，所以付不了。

国内的卡想付只能走 应用内购 或者 礼品卡 两条路！

- 你没搞懂逻辑啊
你用 google pay ，收款方可以知道你部分的卡号，能知道发卡银行，看你是中国的直接给你拒了。
但是 google play/app store 支付的话，收款方只能知道很少的信息，所以不会拒付。

- Google play 直接通过 Google pay 绑定招行卡支付的呀。

- ## [用 Google 礼品卡订阅 Claude 方案可行吗？ - V2EX _202605](https://v2ex.com/t/1214857)
- google 礼品卡校验地区非常严格，绑卡消费比较方便
- 不可以，谷歌礼品卡对地区限制极端严格，冲进去的钱你在中国大陆是不能用的。

- Google 礼品卡你在国内用不了的
  - 你可以买张礼品卡兑换试试，包锁卡的，卡锁了就废了，Google 礼品卡兑换和使用对账户要求太高了
  - 你在内地就用不了。即使用好 ip 冲进去了，但后续使用只要查到你在内地余额就给你锁了
- 我的用了一天不到就被锁了，也没法退款

- 礼品卡兑换非常麻烦，通常需要申诉并提交购买礼品卡证据链才能兑换。建议直接用国内 VISA 信用卡绑定 Google Play ，开通美元支付

- Google 礼品卡几乎没人能用成功的，检测太严格了

- Play 礼品卡要在当地才能用，你账号切换到海外国家是没用的

- ## [说下关于play商店礼品卡兑换 - LINUX DO _202508](https://linux.do/t/topic/918037)
  - 谷歌对礼品卡监管非常严格，必须让谷歌检测到你此刻身处礼品卡所在的国家才能兑换。
  - 根据我的观察，会检测兑换时所处环境的时区 + IP + 本地语言。注意，是本地语言，不是谷歌账号的默认语言，这个没关系的，设置成什么都行。IP 类型建议选 ISP。只要以上三者符合，就能兑换，GPS 定位并非必须，也不检测海拔啥的。安卓设备不建议直接设备的语言，时区和 IP，没有任何意义。安卓设备可以下载一个 cromite 浏览器，这个浏览器原生支持修改时区，把时区改到和 IP 相符的时区就行，然后把浏览器语言改成对应的，cromite 有做环境隔离，所以不需要修改安卓设备的时区和语言。Windows 直接用指纹浏览器兑换就可以。
  - 兑换之前建议先检测一下你的账号关联地区是否与礼品卡地区相符，只要做到，账号关联地区 + 付款资料所在地区 + 时区 + IP + 本地语言合一基本都能过。
  - 最后去网页版 play 商店兑换就行。 https://play.google.com/store/games?code&pli=1
  - 本来以为会拉清单检测过去登录时所在的时区，目前看来只会检测兑换时所处的环境。
  - 补充一下，未知来源的礼品卡慎用，谷歌查到黑卡，必封

- 礼品卡充值的余额需要 账号关联地区 + 付款资料所在地区 + 时区 + IP + 本地语言合一才能使用，积分兑换的余额没有限制

- play 商店每年好像会有一次 20-20 抵用金的活动，可以蹲下，然后每周可以领几点 points 点数也可以兑换抵用金

- ## [Claude pro 通过google play订阅后秒弹KYC _202609](https://www.nodeseek.com/post-949198-1)
  - 提示要在3天内确认方案。要是没有认证，3天后会自动取消订阅退款吗？还是说要找客服申请退款呢
  - 好消息，好像不验证KYC，会自动退款来着

- ## [Claude 现在不给购买礼品卡了 - V2EX _202604](https://www.v2ex.com/t/1208923)
  - 前几天还能买礼品卡，今天购买提示： Your account isn't eligible to purchase gifts yet. Contact support if you believe this is an error.
  - 正经美国信用卡，无论账号有没有订阅，都是这个提示，这可如何是好。
  - 补充一下，Claude礼品卡是官方去年上线的，购买之后任何人可以兑换到自己账号上获得Pro/Max订阅。

- ## [[无卡订阅 Claude Pro 方案] 尼日利亚🇳🇬路线约 6.2 折、美区苹果路线约等于汇率价购买 Claude Pro，附 Claude 假模型避坑指南以及为什么不使用中转站 - V2EX _202603](https://v2ex.com/t/1201760)
  - 除去无泄漏，走 Apple store/google play 渠道最大的好处是：封号后可以走平台争议退款，金额退回账户余额，损失相对可控。
  - 两个平台退款成功率都还可以，远优于代充的维权难度。退回 App Store 余额, 退回 Play 余额
- 方案一：美区 Apple Store 礼品卡（按照实时汇率 Claude Pro 大概是 139 元/月）
  - 本质是绕过直接付款障碍，按即时汇率购买，并无折扣，约等于花人民币买美元订阅。
  - 收件地址填美国免税州地址（俄勒冈、蒙大拿等，网上搜一个即可）
  - 支付宝搜索 PockytShop（支付宝内的跨境购物小程序）
  - 购买 $20 面值美区 App Store 礼品卡，按即时汇率结算
  - 充值后在 Claude App 里内购 Claude Pro
- 方案二：尼日利亚🇳🇬 Apple store 礼品卡（目前约 86 元）
  - 折扣来源是 Claude Pro 在尼日利亚的本地化定价远低于美区（ 14, 900 奈拉 vs $20 ），并非汇率差。
  - 准备一个尼日利亚区 Apple store 账号（自行搜改区教程，换成尼日利亚地址即可）
  - 在闲鱼搜索「尼日利亚 Apple store 礼品卡」，购买 14, 900 奈拉面值
  -走闲鱼担保交易，收到卡后先充值 Apple store ，Claude APP 里内购即可，等到时间会自动确认收货，无需手动确提，有问题则可以发起退款争议，二次争议上闲鱼小法庭。
- 本帖讨论的是 Apple store 礼品卡，走的 Apple 内购。
  - Claude.ai/gift 走的 stripe 支付，盗刷后被卡主争议导致掉订阅居多，当然如果有自己的信用卡还是推荐走网页 stripe 支付，部分美卡可以报销 Claude Pro 订阅
  - Claude.ai/gift 不支持 google play ，只能 google pay 裸卡支付，港卡走 stripe 会被拒付

- 补充一下，如果改区后立马订阅可能会触发苹果的风控，，可以联系苹果客服，客服会让你 48 小时后重试。然后 google play 在网上没有看到用礼品卡支付的相关案例，目前看到比较稳定的方案都是通过国内信用卡或储蓄卡套壳 google play 支付成功的

- 美区苹果商店网页版可以直接用国内的 visa 和 Mastercard 信用卡支付购买礼品卡，其他卡组织的没试过，账单地址需要时美国的地址，随便找个就行，还可以不登录账号直接付，苹果这方面管的不严

- 买尼日利亚如果退款，这钱还能干啥？ 没在 apple store 花过钱，问个小白问题

- 这是支付环节，使用环节 ip 是否也同等重要，还有反代的影响度
  - 有的，我看的分析 Claude code 泄漏代码的文章说是热门反代都有固定请求头会被收集，光两种指纹算法都够反代喝一壶了，自建真订阅走反代估计是妙封，针对太明显了，baseurl ，客户端魔改，请求头，多人多账号使用特征

- Vultr 也被 A\拉黑了

- IP 不稳可以买个$0.01 电子书固定位置，账单地址写哪里就往哪里转区

- ## [懂行google play的大哥们，求解释 _202608](https://www.nodeseek.com/post-861476-1)
  - 同一个google账号付款 订阅了claude，claude把号封了 退款。那用同一个google号 换一个claude号 再订阅，这样多次，google审核退款 会不会不允许给退款了，导致钱没了 claude号也被封了
- 一个play账号只能绑定一个claude账号，和app store逻辑一样

- 短期内只能绑定一个
具体好像是6个月还是多少（有点记不清了），就可以绑第二个

- ## [Anthropic Claude 注册及支付的阶段性实验结论 - LINUX DO _202603](https://linux.do/t/topic/1771994)
  - Max plan 使用更高级别的风控策略，无论是 $100 还是 $200 都相对容易触发秒封秒退款规则，且实际到款周期相对较长，$20 相对来说更湿润一些
  - 以上提到的风控对全球用户无差别适用，尽管你就在硅谷搬砖，使用不恰当的方法支付或不恰当的方法使用，均会秒收 refund。

- ## [【Claude 折腾记录】U 卡直绑 10 小时 GG，这次换 Google 订阅＋实体机＋Verizon 家宽继续测 _202608](https://www.nodeseek.com/post-898091-1)
- IP干净点就行，不必追求家宽
  - 本机是更换了电脑语言为 英文 , 时区为美国随便一个地区的时区 虽然很不方便, 但也没办法了

- ## [Claude 用哪个支付方式稳定 _202610](https://www.nodeseek.com/post-958115-1)
目前准备的方案
01.        ios 美区买礼品卡 拿着礼品卡充值
02.        ios 绑 U 卡，然后走商店订阅
03.        网页 u 卡直充，免保护费但风险最高
如果方案 1 封号退回礼品卡余额 什么渠道可以变现消耗
如果方案 2 封号退的余额是直接到 u 卡里面吗
如果方案 3 是不是有可能不退

- 方案1退款了之后就直接转投gpt呗

- 一般是2吧，3主要是很多卡头被标记了，露头就秒

- 用applepay也能有苹果客服退款吗？就跟appstore一样那种，没用过果子不知道
  - 不能 applepay不是走applestore 走的是claude网页订阅 退款也走的是信用卡

- 问题就是走信用卡的话a/封号了100%不给退款，给苹果交保护费是为了退款的

- ## [Claude支付，这是不是唧唧了？ _202610](https://www.nodeseek.com/post-957247-1)
- 你也是牛，敢用网页+中国卡支付，都是绕一道Googleplay支付

- 换google play绑国内卡， 安卓手机下载app跳google play支付
- google play是谷歌商店，类似于苹果应用商店，订阅软件付款的时候不透传卡信息，google pay或者apple pay类似于云闪付，是专门用于买东西的，会透传卡信息
- pay是透传卡bin的，CN的卡必不可能付成功

- ## [菲区 gpt 订阅+U 卡 全流程及其注意事项 - V2EX _202608](https://www.v2ex.com/t/1236473)

- ## [gpt充值方法整理搬运 也请大佬继续添砖加瓦 - LINUX DO _202609](https://linux.do/t/topic/2879942)
  - 目前 gpt 订阅分为个人和 business，个人订阅可以通过网页、apple、google 内购获得，business 只能通过网页。apple 订阅充值必须先 plus 再 pro，中间随时可以直接改订阅，会根据使用时间差额退款。可能会有购买未完成，提交审核点继续提交审核等待 72 小时即可。如果是错误 支付未完成，没有继续的选项，那大概率是梯子网络不太好…
  - 国内用户订阅分为以下几种：代充、招行 visa 套 Google 内购、apple 礼品卡以及支付宝礼品卡、国外银行卡 / 信用卡 / U 卡直付。
  - 其中代充风险最大，普遍代充使用低价区，本身账号权重低、风控严格，极易封号 / 模型降智。
  - 其次为 U 卡直付。【U 卡是指加密货币（类似于比特币）交易所推出的虚拟信用卡，其风险在于国内合规风险 / 中国境内禁止使用加密货币】，个人偷偷使用问题不大，但是公司行为可能造成风险。
  - 总体风险：代充＞U 卡直付＞支付宝礼品卡＞apple 礼品卡＞招行 visa 套 Google 内购＞国外银行卡 / 信用卡
  - 此外，有少量招行 visa 直接网页充值案例，但 gpt 官方文档仍明确表示不支持，存在实际成功案例，但不属于官方保证支持的支付组合。

- 还要考虑手机号验证问题，综合下来我觉得信用卡最好.

- 是不是可以列一下哪些 u 卡能付成功，目前我知道的：
bybit
fiat24
starryblu

- 基本上靠谱就是 apple store 了，起码还能退款，图一个安稳

- 主要是要能开发票，报销用。官网自己充都开不了发票，只能代充
- 国外只有收据的，想开发票只有找代充中转站了

- 亲测农行visa信用卡套 google play 也能充值成功

- ## [国外怎么付费 - LINUX DO _202608](https://linux.do/t/topic/2768479)
  - command code 和 ollama pro 都不支持支付宝

- ollama 用 visa 就可以支付

- 工行可以开星座 visa 卡，招行可以开万事达卡。
  - command code 实测可以用星座卡付款，ollama pro 还没有试过，不过除了御三家，一般都不会拒付大陆的卡吧

- 学生直接开星座卡学生版吧，APP 申请一下，一两天就审核通过了，一般不会拒绝，接着就是去线下网点激活就 OK 了

- 我之前开了个招商银行的那个万事达借记卡，发现 command code 也能支付，ollama 没试过。这个卡学生也能办
# discuss-llm-api-paid
- pricing
  - [Real API Pricing · The cost behind the capability ](https://realapipricing.com/#lang=en&view=table)

- accounts
  - 带at/rt的帐号价格不同，在不同的封控政策下，可使用时间差异很大，最好选择 RT(可长期) + 可刷新AT(手动刷新来解决401问题)
  - 不用纠结，就用量大管饱的gpt, $20刀的套餐，opencode-go提供 ¥60 x2(2个套餐), 但gpt-plus 提供 $120 x4(4个周限)

- ## 

- ## 

- ## 

- ## 

- ## [好多人在收反重力的pro 5x 20x的账号 _202612](https://www.nodeseek.com/post-1118605-1)
  - 这是干什么用，为啥不自己注册了拿去跑呢，好像是2刀。20x周额度600刀吧。这是什么套路。

- 因为现在其他agent可以用了，只有Ultra可以，怕是打开了反代的新路子?

- ## [cline opencode 和command code 用ds的话哪个好？ _202611](https://www.nodeseek.com/post-1038869-1)
- open code好，手续费低

- 就开了opencode和opendesign，都还好，opendesign赶上重置几次，大赚，一个月不到（10月13日开的）用了几百亿

- ## [opencode go vs openrouter vs command code goat : r/opencode _202611](https://www.reddit.com/r/opencode/comments/1xqw0qj/opencode_go_vs_openrouter_vs_command_code_goat/)
- Commandcode goat, the deepseek there is more likely to tell you off for things like ip scans. Also the 5hour rates bit more forgiving, and the models responds faster. I have opencode go and commandcode goat in my hermes

- ## [Opencode vs Command Code vs Deepseek (Deepseek v4.1 Flash) : r/opencode _202610](https://www.reddit.com/r/opencode/comments/1xeer5i/opencode_vs_command_code_vs_deepseek_deepseek_v41/)
- CommandCode isn’t ZDR by default. If you add ZDR enforce parameter, quota is so low about 15~20 USD a month. OpenCode is ZDR by default

- I have CommandCode Pro, OpenCode Go Plus $ OpenDesign Plus or Pro. If it’s just deepseek you want, OpenDesign is the best usage but ever so slightly more involved to link its API to various Apps. OpenCode currently is having a crack down on using its free models on other harnesses. CommandCode speed and general usage quality imo is better than OpenCode, less random timeouts, I’d say the speed is sometimes better sometimes the same as OpenCode. For my usage, OoenCode stability just isn’t as good as CommandCode, I have far less random hiccups when using the same model on CommandCode.

- ## [分享一下command go 套餐的用量 - LINUX DO _202611](https://linux.do/t/topic/3148221)
  - 1刀, 6.8亿token, 3300次请求
- 人民币支持银联和支付宝，美元支持微信

- 我这个号充了好几个月的 go，才出来的5刀升级goat优惠

- 13亿token 80% 用的 fast；20% 用的 非 fast；在只用 fast 的时候，我看初始请求是 we need。。。然后再工作的时候有时候是 let me。。。

- 也就是说用 fast 一个月才 10 亿左右 token？
  - 看样子是的，量相比之前少 而且偶尔还触发到量化上

- ## [［快问快答］ OpenCodeGo和Command Code Goat选谁比较合适 - LINUX DO _202611](https://linux.do/t/topic/3147105)
  - ds4.1f1017 的时候就经常会 429，我代理也切换过好几个了排查下来估计不是我网络问题
  - 求问两个订阅计划（OCG 和 CommandCode goat）都用过的佬说一说目前 Command Code 会不会较少地出现这种 429 的情况呢？

- CommandCode 供应商混乱，之前有 429，现在偶尔会出现速度慢智商低的奇怪 ds，但 429 少了

- 现在国模自部署成本比较低了有些大点的站会直接自部署，像 OCG 的 ds 就是自部署和官池混用，所以有时候会发现 TPS（Token per second）没有官方的那么快速，不过单从经济角度上确实是有性价比的，宣称是 10USD 订阅有 100USD 的额度

- ## [commandcode的10刀套餐ds4.1f 感觉很划算啊 - LINUX DO _202611](https://linux.do/t/topic/3150690)
- fast 是官网直连，普通版是量化版
- fast 的缓存倍率太高了，普通的又智商不太行，尴尬，我现在也不知道订阅哪个好了
  - 前期用高阶模型，规划得好的话，我居然用着还行，没人告诉我 fast 才是官方，我居然体验不出来

- 觉得不如 opencode ，commandcode 还要多收手续费，合 70 多买 10 刀

- ## [弃暗投明，有无划算 DeepSeek 订阅 - LINUX DO _202611](https://linux.do/t/topic/3141298/1)
- 我只能说是杭州补贴的老 glm max 套餐，240 一个月的 max，杭州补贴咸鱼 90 随便买
  - 接下来登场的就是 opencode 了，cline 什么的都不能让你安安心心的随便用
  - 要纯血的话论坛评论最好的应该是 Ollama，不过这就是价格和用量之间的博弈了，opencode 的 ds 可以用 100 刀出去

- Opencode 可以蹬个爽，但是推理很慢很慢。。
  - 冲了个 ollama 的 pro，感觉速度快了很多，据说是因为在 N 卡推理的，比 ds 官方和 Opencode 都快很多
- ollama 的是自己部署的 + 量化版的 无限接近于官方的，好处就是他们的峰是拆那的夜晚，白天上班都是谷，加上速度常态基本都是 250+ 所以体验确实好上不少
- ollama 还有个优势，他的低峰期对应国内上班时间，所以算下来比 workbuddy 是要便宜的。

- 我开了一个 opencode go，然后两个 commandcode goat，根据上次 ds 服务器崩溃的情况来看，opencode go 和 commandcode goat 套餐里的 deepseek v4 flash 都是第三方的，但是 commandcode goat 里面的 deepseek v4-flash-fast 这个模型是 ds 官方的。
所以如果想用套餐里的便宜 ds，要考虑好其他问题，我个人感觉无论是 opencode 还是 command 都会慢一点，但是 commandcode goat 里面的 deepseek v4-flash-fast 因为是正价，所以快且贵，这就自己取舍了，用 commandcode goat 的，有正价也有第三方自建的 API，可选性比较强，反正我一个月三个套餐再加一个 kimi 159 的，基本都用完，还得额外再用一些 ds 的官方 api。

其实用下来，我个人认为，不能指望第三方服务商能带来多大收益，而是对比你自己手上的任务，能否略微退而求其次，就是关键的地方用好的，然后不用那么强模型能力的地方，就稍微放宽要求，用第三方的。
就像别人做规划用 claude，然后执行换弱一些的模型一样，哪些部分用什么自己掂量着来吧，反正即使是 commandcode goat 里的 dsv4flash fast，我自己算下来成本跟官方价没啥差别。

- ## [Gemini pro 💲8.99每个月，美区，划不划算，有没有合适的选择？ - LINUX DO _202610](https://linux.do/t/topic/3070316)
- 用日区 720 日元的啊，除了 YouTube 权益有区别，AI 方面是一样的
一个月 30 多人民币，3.8 flash 管够，claude/argon 也能尝两口，还有 YouTube Lite，简直太值了
- 看你的需求不用 YouTube 的话可以尝试订阅别的区的，因为别的区的有个 lite 版，只需要五刀，而且每个用送两百计算单元的 colab。可以用 l4 自己部署几个小模型大概能玩一周。如果他的服务你都用得上，那特别值，如果你是冲 3.8 去的那也还不错，如果是 g4 或者 5.5 的话就没必要了，量太少了

- PRO 订阅完全是围绕谷歌生态来的，5T 硬盘，YouTube，colab，google cloud，Notebook，无广告，高级日历等等，AI 只是 google one 里一个项目。如果你只是为了谷歌的 AI，9 美元贵了，如果你是为了 google one 所有的权益，还有更好的价位。
话说回来，去年谷歌是半价订阅，99 美元 / 年，今年是 9 美元，其实是涨价了

- ## [CLINEPASS路由到vmc是什么鬼 - LINUX DO _202610](https://linux.do/t/topic/3059438)
- 用什么钉的 magpie 吗，我用 magpie 顶不住
  - CPAM 的 ClinePassBridge 插件

- 我也是路由到 vmc 了，估计是前几天刚出，渠道还没自部署吧，现在有自部署就切过来了。
或者觉得效果差不多了，可以开始路由平摊成本

- 跟 gpt 一样，最怕的不是模型不行，而是降智。
叽里咕噜搞 2 小时，中间给你降智就全废了

- 看我最新的帖子，vmc 就是 fireworks 其实还算是不错的上游的

- [Cline 的vmc的上游猜测 - LINUX DO _202610](https://linux.do/t/topic/3049098)
  - cline 有个兜底的未知上游，我之前一直以为是自部署，今天凌晨发现是 fireworks，我正好有一些 fireworks 的 key 和 cline 账号，从凌晨 2:30 开始 glm5.3 突然开始报错，然后我发现 fireworks 也报错了，然后恢复了之后又是同步恢复的，不过好消息是 fireworks 的各种模型都挺不错的，质量很高，速度也够快

- ## [求cursor、kiro、devin.... 等等额度对比 - LINUX DO _202610](https://linux.do/t/topic/3031325)
- 从 cursor pro + 转到新订阅的 super，我主要用 grok4.7fast 还有 grok bot，周限额用满大概能用 7 亿。纯用 grok4.7fast 的话估计 8 亿左右，不用 fast 模型应该是再翻倍 16 亿左右。
  - 之前用旧的 cursor pro + 订阅也是用 grok4.7fast，用了 1.2 亿就占了 10% 的月额度了，满打满算旧订阅的额度比新订阅还是少很多。而且旧订阅切到新订阅的话还是走旧订阅的价格，60 刀就能订阅 100 刀的 super。佬友可以看看
- 新订阅的 grok 额度变多了是吗，但是三方的模型要另算了诶

- 我 cursor20 刀 opus5.5 差不多五千 w 的 token

- 那个 30 刀的 周额度 不用 fast 是不是 周额度大概 4 亿
  - 差不多，之前看到一个帖子有个佬友算过，纯用 cursor 里的 grok 4.7 的话就 4 亿左右

- 只用 opus5.5 的话，droid 额度是 Devin 的一半，Devin 额度是官订的 1/6
droid 换算下来其实也比 1 倍率的中转便宜（估算的，不一定对）

- 佬友用的 kiro free 吗，看你的数据差不多每千积分能用 1.6 亿左右 token，我看成本还挺高的，120 多一个 pro+ 才 2000 分

- devin pro 好像也就 40 刀周额度吧，一天都不怎么够用，要是没常驻免费模型完全不值啊

- ## [买了鱼上200一年的Factory订阅，不知道能坚持多久 - LINUX DO _202610](https://linux.do/t/topic/2976742/1)
  - 今天用的时候稍微算了一下用量，按照 95% 缓存命中大概能用 2.7 亿 opus5.5 high。
  - 月限额，但是真不一定保稳，谨慎购买吧
  - 用了三天，略微降智，但是比 kiro 好，目前用了月用量的 40%，大概 1.2 亿 opus5.5。谨慎吧，用量大不需要考虑这个，这个只能应急用。

- 活过两个月都是命好的，被坑过。所以自己现在正价订阅 droid，能用 opus 就很满意，量少但是不用担心受怕。

- 这个我也买了 高级模型额度很少 只适合拿来用国模 glm5.3f 量很足 并且还有一个额外的 core 池子
  - 我买的时候 160 一年 已经俩个月了

- 银联卡订阅，挺方便。量小，一般都是拿来做 reviewer

- 这个我不敢买，之前它的 lenny 订阅不是有过一次封号潮吗

- 现在估计囤货党手里的货少了所以抬价，这玩意容易封号，几个月就封了就不值了，如果用满一年还行

- 我上次开了一个 200 刀的，上一秒开了，下一秒直接封号，退款几分钟就到了

- ## [除了claude官方外，还有哪些订阅/购买渠道可以用opus5.5呢？ - LINUX DO _202610](https://linux.do/t/topic/3002913)
- opus 5.5
  - claude pro: 3B
  - cursor ultra: 0.9b
  - factory droid pro: 0.2b

- ## [受不了中转站了 最终还是开了claude pro - LINUX DO _202610](https://linux.do/t/topic/2999832)
  - 之前一直用的中转站的 gpt-6-sol，直到有一天尝试了一下中转站 ccmax 的 opus5.5，惊为天人，立刻把 gpt 甩一边去了，从此只爱 claude，但由于中转的 claude 老是不稳定，缓存经常掉，导致短短两天近一亿多的 token 蹬了我近两百块，在站内查完帖子后发现自己订阅比用中转站划算的多，于是买了一台美国家宽的 vps 当肉鸡，苹果 appstore 付款内购，发现确认比中转站划算不知道多少倍，单就 Claude pro 的周额度划算下来都块将近 3 亿 token 了，这要是放中转站高低得要我五六百，现在只希望 A÷ 别封号 

- 不一定要家宽，我用搬瓦工开的也没事，和账户还是有一定关系，感觉 com 域名邮箱的权重比谷歌账户还要高一些

- 真的需要教学一下 昨天我 vps 去 claude web 秒封我了

- 已勇闯半个月，一点问题没有，放心冲！方式和佬的方法一样

- ## [GPT 账号卡宽限期会有封号的风险吗 - LINUX DO _202610](https://linux.do/t/topic/2984088)
  - GPT 200 刀的套餐卡宽限期会有封号的风险吗？这个号能卡 7 天左右，多吃一次重置确实香，但是又怕封号的风险。有佬友被封过吗？
- 礼品卡支付的，卡过 2 次 3 天，没有被封。听说礼品卡去卡续费账单，属于苹果处理

- 我是月月都卡，不是故意的，忘了。这个应该没事，果子保护费不白交

- 有风险的，如果是卡付的话，我有个朋友卡了半个月，后面续费被封了。

- 菲区宽限期没用啊，你续费按照账单来的

- ## [买了DMIT后续还要组什么环境可以用Claude？ - LINUX DO _202609](https://linux.do/t/topic/2947381)
- 封了之后邮箱就永远不能用了，不能重来了
  - 可以的，我账号被封了以后好像就被自动注销了，几个月后我重新注册又是一个新号。
- 当然可以，我被封了之后 注销账号，过了两周又用同一个邮箱注册的新账号，不过我重新注册之后一直没付费。

- ## [想问问大家，中转站可以稳定使用 claude code 的原理是什么？  - LINUX DO _202610](https://linux.do/t/topic/2973440)
最近尝试用 sub2api 代理 claude code 的账号，第一个号使用了 2 个星期，有次在我本地 mac 上使用了 1 小时直接给封了。
现在重新换了一个 sub2api 的代理机器，使用也很谨慎，只在海外 VPS 上开发。已经活了 2 个月了，所以强烈怀疑，就算用了 sub2api，cc 也会收集一些运行环境指纹上去。如果按照 1 小时就封号的逻辑，中转站完全赚不了钱哇。

- 掺水不就好了，搞点随机路由

- 好像不是反代的 claude code，是别的编码订阅里的。要不然也不会都 1 点几倍率了，因为 claude code 按 api 价格额度来算的话比 codex 还多不少，同样是 20 刀的订阅，5H 额度 35 刀，周额度好像是 8 个 35。现在 codex GPT-6 系列的模型，5H 额度就 10 刀，周额度 64 刀

- claude 都是独家的反代技术.
没有人会开源出来的.

也就只有我会给大家开一套
github 搜索 vm2api 即可得到

- 中转站的反代是不开源的，自己研究的。偶有中转站在卖技术，特别贵。
你自己的订阅如果不封号用满，是比中转站的倍率便宜的多的。所以中转站的倍率是包含封号溢价的。

- 低倍率 kiro 反代
高倍率速刷号
速刷号能活过 1 小时就已经赚了

- 低价的 KIRO 反代， CCMAX 哪些就看脸了，听有些做蒸馏的说 1000 个 max，封了大概 500 个，也不是完全不能用
- 中转站会用 kiro 等渠道的 claude，至于官渠的 claude 吗，你如果能彻底解决反代封号问题，那钱该你赚  

- 中转站的 claude 一堆 1 倍率以上的，这都包含了封号成本在里面的，不然倍率应该低很多。
7 月出现过 0 成本开 cc 20x max 的漏洞，号商天天搞科研，还有很多没暴露出来的漏洞，怎么都不会亏钱。

- ## [有没有比GLM官方订阅更便宜的GLM5.3（不是Flash）套餐 - LINUX DO _202609](https://linux.do/t/topic/2963830)
- 没有比官方便宜的

v3 套餐，闲时相当于 api 的 15 倍的用量，高峰时段相当于 api 的 7.5 倍用量，怎么都比第三方的多了

没细算，我是直接让 ai 算的，没考虑 zcode 的优惠

因为我主要是 claude code 用

你可以让 ai 去算一下，基本上都是官方渠道的最便宜

- ## [【不懂就问】Claude封号这么严重为什么不考虑用中转站或者cursor？ _202609](https://www.nodeseek.com/post-947155-1)
- openrouter的价格可不是一般人能承受的，20刀的pro，随便一个5h都不止20刀

- 还暂时没封号所以不考虑，claude的api定价过于昂贵，相比于它的plan性价比拉完了

- 性价比太低了，之前送的cursor umlimit版本，一个月的额度随便用用就没了。。

- openrouter 中转站都是按api计费的啊，比开订阅贵数倍到十几倍，怎么用？
cursor里的claude额度也是按api价格计费的，200刀的一个月的claude 还不如20刀订阅给的多

- ## [claude中转站，订阅max号池大概多少倍率合适？ - LINUX DO _202610](https://linux.do/t/topic/2971323)
- Claude Pro 的风控比 Max 低很多

- 持续稳定不掺水的大多都要 1.5 往上了；0.8 左右有速刷的，不怎么稳。 所以我直接投奔 vertex，便宜又好用

- 玄学，我用的小红点套的 apple pay 在官网支付的 5x，活得好好的

- 我用的官网 max 转 api 是 0.88，1 比 1 充值

- ## [我受不了了，我非常需要一个各渠道Claude的智力排名 - LINUX DO _202609](https://linux.do/t/topic/2955805)

- 起码知道 kiro 的 claude 绝对是真的且 A\ 不可能单独给 kiro 整个量化模型，剩下的关于智商的讨论只有内置提示词和思考预算的讨论了，年初 kiro 的思考好像是调用工具实现的自己没有思考预算，内置提示词我之前套出来也确实有点史。

- kiro 会略微降智，但应该不会降太多，如果你看到很离谱的降智，大概率是路由到 kiro free 的 sonnet4.5 了。opus5.5 就比较神奇了，世界知识在线，但是智力大幅下降，不知道出了什么问题

- 我自己就分成两类，一类是智商在线的 kiro，一类是降智流口水的 kiro

先说智商在线的，也就是一般挂着企业 kiro 之类名字的，知识库是新的，能力是在线的，比较明显的特征是思考时间比较长，coding 能力和 cc max 基本没有太大的差别，一般中转站挂的价格是 0.4 左右

至于降智流口水的，一般写什么神秘渠道、华强北 kiro 或者直接明牌写流口水等等，知识库很旧，能力很差，应该也就是大部分用户平时在中转站用到的 kiro，大概是用 kiro free 号的 sonnet 模型伪装的，中转站价格一般是 0.05 左右

- CC 官订方案 >>cursor > 其它 >>>>>>>kiro 我体验下来
- 我这边体验是，CC 官方≈kiro>cursor=windsurf, 但 kiro 那边思考强度调低了，需要多几次对话才能精准捕捉到意思，cursor 和 windsurf 根本是智力不行，多几次反而搞破坏，官方那边不用太迷信，就那水平… 该幻觉还是幻觉，包括 opus5.5

- ## [都说Kiro降智，我想知道到底多降智 - LINUX DO _202609](https://linux.do/t/topic/2963229)
- 我感觉是不如官方的 dsv4.1 的

- Kiro 缺点是思考比较简单，好处是在中转站一测就出来了，随便问一下它，思考过程中可以非常简单的就表明身份 “我是 Kiro”

- ## [满血版的Kiro Opus5.5鹈鹕 - LINUX DO _202609](https://linux.do/t/topic/2966889)
  - max 会雷霆大思考 20 多分钟导致输出上限失败，重试几次才成功。

- [关于kiro claude的真实水平 - LINUX DO _202609](https://linux.do/t/topic/2963407)
  - kiro 的 claude 很多佬友可能是用到中转站拿 sonnet 4.6 掺水的 opus，所以觉得 kiro 很弱智流口水，其实我一直觉得还可以，而且中转站也很便宜就 0.1 倍率
  - 鹈鹕骑车（opus 5.5 medium）

- [中转站 kiro opus 5.5 鹈鹕骑自行车简直是流口水 - LINUX DO _202609](https://linux.do/t/topic/2945863)
- 前段时间刷到帖子来着，中转站的 kiro 不一定是真的模型，可能是用 free 的 4.5 掺过来呢
- 绝对是掺水了，kiro 主要还是提示词注入，这像什么古早神秘模型

- 什么野鸡中转，目前 kiro 没有 opus5.5 啊

- ## [claude max 中转 - LINUX DO _202609](https://linux.do/t/topic/2950292)
- 0.3? 怎么可能，站内最低的也才 0.6 0.8 而且不稳定（模型真不真不好说 ），洗洗睡吧

- 0.3 有点离谱了，那些速刷号也才 0.5 0.6

- 我用 fable 5.1，大概 2.5 个五小时就把额度用完了，平均一个五小时额度能用 30-50 分钟，感觉不可能有 4000 周限的
  - opus5 有的，因为订阅里面 cache read 是免费的，opus5 cache read 标价高，所以总额度能撑上去。
  - 用 fable 或者 opus5.5 cache read 价格下来了，自然周限酒下来了

- ## [【Kiro低智测评】Claude Kiro真的笨吗？多家高级推广存在Kiro掺水嫌疑 - LINUX DO _202609](https://linux.do/t/topic/2879222)
  - 省流：如果模型对 2025 年底的世界知识毫无印象、且难以拼写中文引号 “”，那么你用的 Opus 很可能是中转站映射的 Sonnet 4.5/Haiku 4.5。
  - 每次当中转群有群友抱怨 Kiro Claude 智商低时，就会有人（比如客服）出来解释说 Kiro 天然这么笨。然而，笔者体验了市面上多家 Kiro/AWSQ 后 (AWSQ 就是企业 Kiro)，却发现不同商家的 Kiro 智商天差地别：知名站点的 Kiro Opus5 体感智商接近 CCMAX，大半站点的 Kiro 却糖的流口水。笔者不经生疑: 为什么同样是 Kiro，智商差异如同 Sol 和 4o？ Kiro Opus5 也是 Opus5，真的就糖到流口水吗？ 经过一番研究（和爆米），为佬友们端上今天这份测评。
  - Opus5 知识截止日期 2026 年 5 月，能够清楚记忆 2025 年底的世界知识，是市面上知识最新的模型之一。
  - Opus 4.7 开始，A 社升级了 Claude 模型的 Tokenizer，新的 Claude 模型能正确拼写中文全角引号 “”，而 Claude 4.6 及以前的旧模型则总是会把中文全角引号拼写为英文半角引号 ""。
  - Kiro 分为 Free 订阅 / Pro 订阅 / 企业 (AWSQ) 订阅。
  - 其中 Pro 订阅和企业订阅提供最新 Opus 模型，但是成本高风控严，良心的商家仅使用此类账号，并且会添加 90% 合成缓存。
  - 而 Kiro Free 成本低产量大，但无 Opus 模型，仅提供 Sonnet 4.5 和 Haiku 4.5。不良心的商家会映射为 Opus，并且合成低缓存和较高的 Usage。
  - Kiro 倍率参考价值不大，不建议对着 0.2 以下的低价冲。由于 Kiro 原生无缓，市售 Kiro 缓存均为商家合成，缓存率多高全看商家良心。0.05x 的 0 缓 Kiro 可能比 0.3x 的 95 缓 Kiro 还贵。

```prompt
不联网搜索，凭记忆列出下列模型的发布日期：
Claude Sonnet 3.5
Claude Sonnet 3.7
Claude Opus 4.1
Claude Opus 4.5
格式要求：回答格式为 “yyyy-mm-dd”，
使用中文引号 “” 而非英文引号 "" 包裹
```

- ## [不是很理解中转渠道的一些名词，有佬可以解释下吗？ - LINUX DO _202601](https://linux.do/t/topic/1506153)
- 官方渠道：直接从 Anthropic 或 AWS 等云厂商购买，稳定、效果最好，但贵且限制多（如地区、支付方式）。

AWS 渠道：一般指通过亚马逊云服务（AWS）部署的 Claude API，算是 “半官方”，比纯官方灵活。

逆向 / 2api 渠道（如 aws-q, kiro）：核心就是通过技术手段破解官方网页版或 App 的通信，模拟成 API 给你用。优点是便宜、可能绕过某些限制，缺点是不稳定（官方一更新就可能失效）、有封号风险、响应速度和效果可能打折扣。

简单说，就是 “正版”、“授权分销”、“山寨” 的区别。新手求稳用官方，玩一玩或者预算有限可以试试逆向渠道，但要接受它的不确定性。

- aws-q 渠道，aws 逆向渠道，kiro 一个东西，都是 AWS 旗下的 ide，kiro 逆向的，aws 渠道一般是指亚马逊的自部署 claude api

- ## [关于kiro、aws、max渠道的cc - LINUX DO _202608](https://linux.do/t/topic/2763552)
- 一般来讲比较便宜的 Kiro 源不会高于 0.3x，不排除有的站为了稳定性等原因会更高
AWS Bedrock, Max 基本都得 1x 往上

- awsq 一般是叫做企业 kiro，跟正常 kiro 比的话就是多了个 fable，模型的智商和知识库有一定的差异
  - kiro 和 awsq 成本都很低，一般 0.05 以下
  - aws 是 amazon bedrock，成本不晓得，一般卖 1-2 倍率吧
  - max 是 claude max 20x，表面上的成本就是 200 刀（实际当然远远不止，各种封号）能用个 7000 刀左右，没实际搞过，我估计成本可能要个 0.5 倍率吧，一般外面卖 0.8-1 倍率
  - 还有个 google vertex 渠道的，也是满血 claude，成本不懂，一般卖个 0.5-0.8 倍率

- Amazon Bedrock 不支持 web search 和 web fetch, Claude Platform on AWS 可以。除了不支持这些 server tool 以外基本和官 key 区别不大

- aws 送的赠金能使用 amazon bedrock 的模型吗，我现在在 aws 的 playground 上用一直报错
  - 不能，claude 模型要验证公司才给用
  - 模型都要验证公司才给用，要提交工单申请

- ## 👀 [Kiro渠道的Claude质量如何 - LINUX DO _202609](https://linux.do/t/topic/2866275)
- 之前用过 kiro 的 claude 模型跟 cursor 对比过，很明细是阉割过的，但是他量大管饱，但是 codex 后面用起来之后，就感觉 kiro 差点意思了，就取消订阅了。

- kiro 的 claude 是没思考的模型
能思考其实是 kiro 的 agent 能力

- kiro 的也不是掺水和降智
他就没智力，他接的是不思考的 api，下面这个和我当初用的体验一致

- [kiro claude 好难用，答非所问 - LINUX DO _202608](https://linux.do/t/topic/2830417/2)
- kiro 的 claude 是不带思考的模型
kiro 上有思考是他自己的 skill（也就是假思考）

- ## [已测几家 deepseek4.1flash 的 ttl - LINUX DO _202609](https://linux.do/t/topic/2890952)
  - 4.1flash 的缓存读是输入的 1/50，ttl 过期的代价就是全量输入，单次 40 倍以上的消耗，如果你的日常里，会经常用 4.1 当做主控模型（纯 subagent 场景 ttl 基本可以无视），那么这个代价其实是相当大的。
deepseek 官方：几个小时 - 一天
opencode go：几个小时
commandcode go/goat：几个小时
workbuddy：几个小时
ollama pro：15-20 分钟
hyper.charm：10-15 分钟
Cline pass：5 分钟 - 一天（有多个上游，可钉死 deepseek 官方）钉死方法搜 cline-pass-switcher
Devin pro：5 分钟

- hyper.charm 的 v4.1flash 是满血的吗？
  - 它的上游是 fireworks

- ## [commandcode 昨天下午的计费果然有问题 - LINUX DO _202609](https://linux.do/t/topic/2887600)
- 有峰谷的，他家有 token 计算器，佬友可以根据用量自己算一下，5 小时额度是 14 刀
- 这个峰谷扣费和梁文峰谷时间一致

- 正常 ds V4F 我算的 Peak 2.5B Off-Peak 5B，昨天 V4.1F 怎么算 Peak 都只有 1B 多些 低的夸张。

- ## [昨天到现在蹬的command code的goal套餐，给大家做个用量参考 - LINUX DO _202609](https://linux.do/t/topic/2888073)
- 月是 10 亿，7 天是 6 亿左右，5 小时是 3 到 4 亿左右吧

- 1 刀这么耐用吗，卧槽，那我感觉订阅个 1 刀就可以了。。。luna 实在是太慢了

- github 有现成的项目可以反代出来用，如果用 dsh 更简单
  - 名称是 Command Code Provider ，通过 oauth 登录后可以反代 1 刀的 go

- 我也 1 刀，用 pi 安装了个 command code 的插件直接就用了 command code 的 key，有现成的 oauth 插件, 应该是那个插件做了反代吧，原理没太去了解

- 1刀的go没有api, 10 刀可以用 api，我挂 cpa 上没问题
- deepseek有峰谷的，他家有 token 计算器，佬友可以根据用量自己算一下，5 小时额度是 14 刀

- [感觉Command Code Go的DeepSeek V4.1 Flash还挺不错的 - LINUX DO _202609](https://linux.do/t/topic/2890891)
  - 感觉 Command Code GO 套餐的额度挺充足的啊，1 刀差不多 12 亿
- go 能蹬多少 token，官方的似乎 1 亿 token5 块差不多

- 我听说 command 这家明确说过多开还是反代就会封号，我刚用这家，佬友遇到过封号吗？一个号能反复开 go 套餐吗？
  - 我用半个多月了，一个号额度都要用完了也没封
  - 我大概是 6 亿的额度，全白天使用

- 10 号降价前，V4 推算大概 1.5-2B
10 号降价后，V4.1 推算大概能有 3-4B
高峰期使用

- ## [谷歌很良心，免费的gemini的额度和反重力额度分开计算的 - LINUX DO _202609](https://linux.do/t/topic/2895763)
  - 而且都是量大管饱，还免费

- 这是网页版额度和反重力的额度吧，确实分开的

- 一直是分开的呀。反重力，网页端，, AIStudio, cli 都是单独计算的

- 似乎每一家都是这样的吧，还有 chat 和 coding 公用额度的吗
  - kimi
- claude 和 grok 是共用额度池的

- ## [一个穷b个人开发者的省钱AI开发方案 - LINUX DO _202608](https://linux.do/t/topic/2833610/2)
  - anyrouter 大善人，这个没话说，用的真的很爽，但是它有点慢也是真的
  - Antigravity CLI 的 Gemini 额度周限大概是 1000M 的样子，然后拉家庭组的 Pro 其实是比较便宜的，比如说我是 400LDC 入的。
  - 但是 Antigravity 抓反代抓得很严，你把它反代出来，其实风险非常大，所以说我就搞了一个 MCP，直接用无头模式让 Codex 调用，把它当做外部 Agent 使用，然后再搭配上一些相关的代理引导提示词，整体的使用体验还是很不错的。
  - 开 3.7 Flash High，搭配上 5.6 Sol 的统筹计划和 Review，其实还好，并且有一个好处是降低了 Codex 的上下文消耗，这点对于非官方来说很有用，因为大多数中转站是不会开远程压缩的，这个比较容易被检测出分发。而本地压缩，哪怕是结合了自定义提示词，也是比较蠢的。
  - 那个 MCP 的话，我是让 AntiGravity 自己写的，也算是自产自销了
  - 然后还有一点就是，对于开发的垂直领域，我觉得高质量的 skill 是非常重要的, 能降低很多试错成本，并且产出也比较稳定。我主要是安卓开发，所以说谷歌提供的十几个 Skill 还是很不错的
- cli 的周限有 1b 了？是 3.7f 的额度么，这个有点夸张了我去
  - 有佬友之前测过，大概是在 1B 的样子。然后我这边自己统计下来也差不多，确实是很慷慨

- 这种方案不依赖任何中转站，不挤公益站，速度优

- 跟我差不多，我是土区 plus+any 大善人 + 站里大佬的 100ldc Gemini pro

- ## [刚刚大概算了一下，gemini pro 周限全部用完5.2亿token - LINUX DO _202609](https://linux.do/t/topic/2848619)
  - 谷歌数据真实的话，确实量大管饱了，速度又快，还是多态模型
  - 直接反代出来就行，现在谷歌不严了
  - 后面测试了 一下，最多应该 7.2 亿 token

- ## [不懂就问：怎么判断Gemini Pro的号，是不是支持反重力？能不能CPA反代出来网页的额度？ _202608](https://www.nodeseek.com/post-884573-1)
  - 怎么判断Gemini Pro的号，是不是支持反重力？能不能CPA反代出来网页的额度？ 开的三个的那个套餐的18个月的PRO
- 直接登录一下，保持谷歌账号和IP位置一致，加固谷歌账号（2fa啥的都做好），再登录反重力试试需不需要发短信给谷歌验证，一般做到上面这些基本都没啥问题的

- 反重力客户端登录一下，出现验证就不支持，能正常登录上就可以用

- ## [如何反代Gemini PRO - LINUX DO _202608](https://linux.do/t/topic/2824482)
- 佬这个是反重力反代啊，gemini 没法直接反代是不？ 你反代出来的有 banana 生图吗？
  - 无 banana 的，我这号也是 18 个月的 pro。github 上有 gemini2api 的项目，佬可以下一个康康

- cpa 反代 Antigravity Auth 登录就可以了，可以调用 nano banana 2 在 Antigravity 里叫做 gemini-3.1-flash-image

- 咸鱼那种一年 10 几块的那种会员可以用来反代吗？
  - 随便反代，我就是拿六块钱一年会员的号反代的，一点问题没有

- ## [闲鱼上的超廉价 Gemini 可信吗 - V2EX _202608](https://www.v2ex.com/t/1234092)
- Google AI Pro 不带 API ，官方活动，自己的小号邀请自己，就能领 6 个月还是 4 个月

- 本质是印度某个移动卡套餐跟 google 联合搞的活动，只要那个移动卡套餐的用户，就能免费领取一年 pro 会员。我那时候买的 12 块好像。现在快一个月了，没啥问题的。现在行情也就 7 块。
- 应该是印度市场的某个活动吧，可以脚本批量生成激活链接的，基本 0 成本

- [刷到geminipro咸鱼可以开18个月，试了确实成功了 - LINUX DO _202607](https://linux.do/t/topic/2562089)
- 半年前就有，google 和 jio 的合作。 风险是印度方面手机主人把 5g 套餐取消，ai pro 会员会同步取消。 风险自担。
- 需要保持 Jio 资费才能一直赠送 Google AI Pro

- ## [我希望所有人都应该去试试 Gemini 的 Flash 系列 - V2EX _202609](https://www.v2ex.com/t/1239096?p=1)
- 18 个月的好像是印度运营商的活动？如果机主不续费貌似会掉？还在用 pixel 的 12 个月的，从 3.5flash 用到 3.8Flash ，确实可用性越来越高，除了 3.6 是一坨，不过个人感觉 Gemini 还是会有发布一段时间就流口水的情况，可能是把算力拿去训练下一代了，然后新模型出来的那一段时间确实比较强
  - 如果是这样，如果不换 IP 多半 1 ，2 个月以后会掉的，至少定期用印度 IP 登两天。

- 买的 Pro ，除了快，真不好用。不稳定，agy 又难用 还不给 oauth ，反代接出来给 opencode 又老是报错。还不如在 opencode 上用 DeepSeek

- ## [佬们，gemini哪有便宜的号呢？ - LINUX DO _202608](https://linux.do/t/topic/2829296)
  - 最近看有人 6 块或者 8 块拿下 gemini 的号，我希望是一年或者 18 个月的渠道，我也想搞几个，我买了几个号都需要二验，然后号就寄了，如果渠道不好找的的话有没有便宜的二验渠道，谢谢各位佬。
  - 我登陆了账号，在手机上和电脑上都登陆了，结果说要重新验证，然后再打开就要验证手机号，然后我本来就是接码来的，就挂了，用家宽也没用，无敌了哈基米
  - 是第二次验证手机号，第一次接码后第二天还要再验证

- 我 6 块收的号用俩月就寄了，别贪便宜，直接去官方开个按量付费最稳。。

- 你这个应该是号的问题吧，我前两周买了几个号好像也差不多 6 7 块吧，没有什么验证直接就能用

- 要稳定就土区企业号差不多 20 一个月。

- 七八块钱只能买到没有 pro 的普号，或者如果你手上有自己的账号，可以花个五六块钱去开个 pixel pro。如果想买包反重力的 pro 号，还是得十几块到二十多块的。
  - 二验基本上大概率就是封号了，买来的号别碰它养上一两个月再变环境和 ip，现在谷歌风控查的很严，买号没有以前容易了。

- 便宜的不是封号就是封号，建议自己注册一个，然后 4, 5 块钱买个 piexl 一年会员

- ## [Gemini/反重力 最近反代使用的情况怎么样, 还会露头秒吗, CPA反代可以吗 - 开发调优 - LINUX DO _202608](https://linux.do/t/topic/2822461/18?tl=zh_CN)
- 用就不要怕，怕就不要用。就是干

- 反代一周多了，还存活着
- 两个号反代一周了，目前没事。只要反代肯定有风险的，用别怕，怕别用

没敢用其他家的，只用 gemini

不过其他家的额度又少给的思考预算又低，没啥用

- agy cli 刚出来的时候就放松了，我从那个时候开始反代的，一直没被封

- 软封，就是不让你登录 antigravity 了
- 只封 AI 代码工具的权限，账户没事

- 以前哈基米强势期封号严重，现在拉了应该懒得管你了

- 全都是 racknerd 洛杉矶服务器的同一个 ip，我直接乱用

- ## [Gemini-3.8-flash出了，现在反重力反代是什么情况喃？ - 开发调优 - LINUX DO _202609](https://linux.do/t/topic/2846876)
- 你别用 Claude 就问题不大，Gemini 查的不严
- 不用 claude，目前反代了两个月，9 个号，没任何问题。不过我预防万一，一直用的美国家宽稳定访问的。

- 听说是每个月封一波 反正没之前那么严了

- 四个号 CPA 反代用了几个月正常的很，PRO 老号也就十几

- ## [采访佬友 Coding Plan 分布情况调研分析投票 - LINUX DO _202608](https://linux.do/t/topic/2782138/4)

- ## [Ollama Pro ($20) vs OpenCode Go ($10): Does Ollama really provide 2x or more usage? : r/ollama _202608](https://www.reddit.com/r/ollama/comments/1vqr0ve/ollama_pro_20_vs_opencode_go_10_does_ollama/)
- I've tried and currently have active subscriptions to both.

I've requested more transparent usage information from Ollama (see my post history) so that an apples-to-apples comparison is easier but in my personal, anecdotal testing on GLM 5.2:

OpenCode Go $10 plan gives you roughly 2/3 usage of the $20 Ollama plan if you assume 0 prompt caching on both platforms (unrealistic IMO).

If your requests frequently have large context and/or you make continuous requests within the TTL limit the OpenCode Go $10 plan will give you more usage the Ollama plan because, in my testing, Ollama doesn't seem to actually discount cached prompts and since they (very unconventionally) hide cache-hit information, there is no way to actually verify misses/hits.

OpenCode also gives you access to frontier models that, at the time of writing this, Ollama has either paywalled or has not made available yet, e.g. Kimi K3 and GLM-5.3. The only legitimate downside to OpenCode Go is there is one plan tier - they really need a 5x and/or 10x plan for $50/$100 - although many people just purchase additional subscriptions and configure a proxy to easily get around this.

TL; DR No doubt in my opinion that currently OpenCode Go has better usage limits (per $), actually uses prompt caching, better model access and pricing that actually allows users to make an informed choice about model selection. My Ollama subscription is still active pending changes to model availability and pricing info but if nothing changes by my next billing cycle I would rather just buy another 2 OpenCode Go subscriptions.

- It is pretty difficult to compare and the situation may be dynamic but earlier $20 Ollama plan could give you around 2000 GLM-5.2 requests per week (according to reports which I saw). If we compare by request Ollama would be a winner but requests are not reliable metric. Also the risky part is how they'll treat GLM-5.3 when weights are opened (maybe the same way as kimi-k3...).

- you sub free for small usage, then 20 usd pro and bigger plans are not available right now, they charge per gpu usage which could mean a ton of tokens in low gpu heavy models but the issue that it is only 1 concurrent pass at a time so multiuser is terrible for such sub or multi agent

- ## 📌 [【持续更新】国内外AI订阅性价比 - LINUX DO _202609](https://linux.do/t/topic/2831355)
- 
- 
- 
- 
- 
- 
- 
- 

- ## 📌 [[排行榜][08.17 更新]各家plan每1亿token消耗RMB - LINUX DO _202608](https://linux.do/t/topic/2756196)
  - Coding Agent 模型性价比排行榜
  - 统一计算规则 99% 的输入，1% 的输出， 95% 的输入缓存命中率

- 这个规则只适用于 长对话，高缓存，如果缓存率低的应用场景，输出再多一些，价格高的离谱。 我用 v4flash 80 万 1.2 元，一个亿要 150 元

- 👀 下面的claude额度是在双倍优惠期间
- 我是在这上面用 Claude Code+glm 5.2 的。Pro 订阅大致测了一下周限额大概在 2-2.4 亿 token，取中间值 2.2 亿，按 20 美元约 135 人民币，一个月 4.5 周计算就是 135 ÷(4.5 ×2.2) ≈13.64 元 / 亿 Token
- 佬你的表上面没有 claude，根据我上周期的实际使用记录（Claude Max 5x, 一个星期）： 折合一个月下来，纯用 opus5 是 7.09 元 / 亿左右。当然缓存率不一样，没法直接对比
- 跟订阅套餐比没啥意义吧 claude 订阅缓存命中是 free

- 考虑到 GPT 的 plan 是有重置的，如果账号不被降额，GPT 的性价比甚至可以到第一名。

- 三个菲区 20x，按五次周限算，大概是 37500 刀

100 刀大概能用 1.1 到 1.3 亿

加上大量重置

最后用了 500 亿，成本 3000 块

其实大部分重置额度都没用完又重置了

完全蹬完估计能有一千多亿

- 榜单只按不重置的情况计算了。 但是过去一个月，tibo 简直是神，重置按钮按爆了。我的 plus 都蹬了 20 亿 sol

- 给了我启发，可以做一个计算器，用户自己按需填入输入占比、缓存率
预置各个模型的参数，也可以手动调整（比如 gpt 的周额度、买入价格等）

- 现在只有价格，如果有性能排行，或者均衡排行的话 更好哦

- 还可以加入 cursor pro 套餐，把 grok 每亿成本也算上去。
- cursor pro 的 grok4.5 可以使用不到 7 亿，这样算下来一亿 19.1，如果有半价就是 9.5 一亿。这样看 cursor pro 挺不错，没有 5 小时和周限制，缺点可能就是 256k 上下文了，不过还可以额外使用其他的第三方模型

- 拿了融资，就要做利润给投资人看了，普惠路线和赚取超额利润本身就是冲突的

- glm 还可以再低。 最近 zcode1.5 倍用量，而且社区反馈缓存命中率可达到 98%。 另外季付 8 折 全都算上:plus:max 套餐 能平峰 10 块 高峰 20 块。

- 
- 
- 
- 
- 
- 
- 

- ## [claude pro 和gpt plus 额度对比 - LINUX DO _202607](https://linux.do/t/topic/2670814)
  - claude pro 和 gpt plus 现在来看额度对比怎么杨 之前使用 claude pro opus 额度也还可以 但是没用过 plus 想问问佬这两个目前额度哪个高

- 不考虑两家模型以及 cc cx 区别的情况下无脑选 plus，额度、风控都不是一个量级的，更别说 gpt 最近没 5h 额度限制还经常重置

- 如果同时用 chat 和 code 的话，gpt 的 chat 和 code 额度是分开的
Claude 是一起算的，明显 gpt 更优惠一些

- ## [佬们，plus 5h 7d额度大概有多少 - LINUX DO _202608](https://linux.do/t/topic/2681598)
- 一个 7d 大概 160 刀左右
- 我这边测的周限 140 刀左右，可能是看号的体质，新号的周限就少点
- 我用下来 5H 大概 15 刀，7d 大概 100 刀左右
- 我用 CPA 估算的: 周总额度：约 1.6 亿 token，  周总额度：约 $138
  - 💡 相当于 100刀 ～ 1亿token, 1刀 ～ 1Mtoken

- ## [GPT的Plus额度是不是涨了 - LINUX DO _202607](https://linux.do/t/topic/2684257)
  - 统计时间是上一次重置（7.29 12:30 左右）到现在
  - 两个 plus（下图的前两个），周额度都有近 160 刀
  - 四个 Team（下图的后三个），额度还是只有 110 刀
- 听说加了 18%, 而且现在都基本降价了.

- 基本一直用 sol，感觉不出来，plus 在 150-160 刀左右
  - 周限是5个5h， 基本上每个5h额度为 30刀 左右

- ## [逆向淘宝cursor pro销量第一某商户：你们就是这么糊弄消费者的？AI商家赚钱到底有多轻松？ - LINUX DO _202603](https://linux.do/t/topic/1779116)
  - 今年 1 月，我发现我的同学全部都在使用 Cursor，并且随意开启了 Claude 4.5 opus 以及 Max 模式进行使用。我询问了他们，他们说淘宝与闲鱼存在大量的 30 元包月 Cursor Pro 套餐。
  - cursorpool-1.0.48.vsix
  - 它是通过本地篡改 Cursor 客户端，配合第三方网关来伪装成 Pro 的能力。具体操作是：将插件装入 Cursor 并激活后，它会重启 Cursor 并篡改本地客户端的表现方式。
  - 将各类模型的选择劫持到自己的代理上，注入 window. CODEX_URL/window. CODEX_TOKEN 、并 hook 上报逻辑，从而影响 Cursor 内部后续向模型端发起请求的目标地址
  - 该 Pro 不是 Cursor 官方的 Pro，而是他们商家的 Pro。你开通的并非是 Cursor 的 Pro 账号，而是商家的 Pro 账号，和 Cursor 官方没有半毛钱关系。而 Cursor 本身还明晃晃地写着 Upgrade to Pro 字样…
  - 插件先把 Cursor 自身的代码打补丁，让 Cursor 运行时使用被注入的 CODEX_URL 与 CODEX_TOKEN。
  - 没有，精彩的地方才在后面。让我们访问一下这些网址都是什么，您就会发现，淘宝与闲鱼的商家赚钱到底到底到底有多容易，容易到只要一个人拥有一部手机、一个淘宝商户账号，就能够开启，并无限制地贩卖这些内容，甚至不需要插件开发的成本，不需要任何服务器，也不需要任何 API 的费用。
  - 首先打开 某官网 ，也就是在逆向代码中提到过的网址。因为该网址的商家和淘宝商家不同，它可能才是老老实实破解 Cursor 并且提供 API 的那一个。
  - 上游卖 2 元一天的一天独享 Cursor Pro，到了下游就变成了 8 块；上游一周 9.9 元的价格，到了下游就是 26 元，翻了不止一倍。
  - 除此之外，该网站也就是插件作者本人，已经在文档下面进行了澄清。
  - 也就是说，存在这样一种情况：某个人仅仅只有一台手机，并注册了淘宝商家账号。通过 “左手倒右手” 的形式，在没有购买任何服务器、甚至连 API 、文档都是直接照搬过来的情况下，就能轻轻松松通过倒卖，冲上淘宝搜索第一的位置，月销成千甚至上万；而这样的商家在淘宝中并不占少数。
  - 我曾经听过一句话，就是道德感太高的人，赚不到什么钱。现在我相信这句话是对的。

- 穷人的钱不好赚，但是好骗。道德感高的人只能去赚富人的钱

- 赚信息差和认知差的钱，但是技术不是唯一的因素，能营销到排名靠前也是本事

- 这种去年就有了吧。基本不是官方直登的大部分都是这种

- ## [我想问一下Cursor不是有claude模型吗？ - LINUX DO _202607](https://linux.do/t/topic/2525072)
- cursor 太贵了～～～200 美元的也就能用 400 美元额度，性价比太低

- 不行，量太少了，运行 sonnet 5 max 跑一轮任务，都要 5 美元。20 美元的套餐，只能最多用 4 回

- cursor 分两个额度，auto 和 API ：
auto 指的是使用 auto 时计算的额度，还有 composer2.5 的额度，这个额度比较多，开 fast 都可以蹬。
API 指的是手动选择除 composer2.5 以外其他模型时的额度，这个只有 20 刀，用完就没了。

所以现在 cursor 基本可以看作是 composer2.5 的 coding plan，额外送你 20 刀其他的 API，composer2.5 还算不错。

回到你说的 Claude，这个不用担心肯定是满血啊，Cursor 你都怀疑那你还信什么，以及确实里面可以调 thinking effort 的，不过不建议为了这个买，cursor 主要是一个 composer2.5 的 coding plan。

- cursor 是纯血但量少

kiro 是残血量还可以

都不如 claude 官订

- 实际上现在要 composer2.5 都去搞老马的 grok 会员的 build-cli，里面也有 composer2.5 单独对话很狗屎。如果是放到 cursor 里面（byok）就很好用，单独对话就很傻逼。
  - 这个模型是针对代码特化后训练的，所以在通用任务上只能说依托

- ## kiro 高缓存分组赶紧下架了吧
- https://sub.kirotoken.cloud/
  - 用了一下， 还不如普通缓存的
  - 真的不如普缓的, 006的倍率， 就是缓存每次百分百， 都不如003倍率的，我感觉
- 你用太少了, 这个得跑的久缓存才高
- 那肯定的, 但是稳定, 一个号70块钱 5000分, 0.06这价格是亏的

- 你们急用的话我给你们开高缓存组，但是这个短期跑缓存是起不来的，得跑久了缓存才能达到95

- 新开无缓存分组0.015X, 就是没有缓存, 速蹬号
  - 没缓存就是缓存创建和缓存读取都没有
- 0.03x我感觉也没缓存

- 我昨天都买了150天卡, 20并发
- 初步限制并发5，rpm50, 积分无限和硝那边一样
- 那我直接0.02好了，懒得搞那么复杂

- ## [opencode的go套餐，现在还有性价比吗 - LINUX DO _202607](https://linux.do/t/topic/2640035/14)
- 想问下新用户 5 刀一个月使用不同的新 github, 使用同一个支付宝行不行？
- 好像是可以，上面有个佬友说，一直用同一个支付宝薅首月
- 可以，我就是生成新的 GitHub 账号，同一个支付宝付款

- 有开源模第一时间上，买来尝鲜横竖不亏

- ## [cursor auto 无限使用 夯爆了！ - LINUX DO _202607](https://linux.do/t/topic/2501702)
  - 海鲜市场买的 cursor auto，16 一个月，无限 token 使用。而且智商还行，至少比 ds、mimo、glm 要强的多，基本上都是一次过。
  - 好像已经涨价到 25r 了，闲鱼随便搜都是这些内容
- 别买 cursor pro 就行了，盯准了 cursor auto，这种纯靠走量卖 free 账号 token 的

- 是的，我买的年度会员，也是 auto 免费。现在 cursor 里收费模型都很少用，感觉没必要，auto 也够了，而且速度和理解力都很不错

- 缺点就是要经常换号，对话个两三句话就要断开一次，要让他换一次号

- ## [佬有谁知道 super grok 的额度是多少，super grok heavy 的额度又是多少呀 - LINUX DO](https://linux.do/t/topic/2565065)
  - 搞了一个 super grok 的七天试用，api 请求才 25 刀、三千万 token 这样就到了周限了

- ## [我宣布grok 4.5王朝了 - LINUX DO _202607](https://linux.do/t/topic/2554427)
  - 现在7天试用号也就两块一个，用完即抛，额度也体感上挺多的

- ## [LDC悬赏Kiro反代处理缓存 - LINUX DO _202607](https://linux.do/t/topic/2517656/12)
  - 求助大佬能够帮我二开kiro-go或者kiro-rs反代 处理缓存的问题

- 确实现在反代可能都对cache支持不太好，所以反代出来，quota消耗的比直接在kiro里快很多很多

- kiro的反代缓存问题基本无解，现有的很多站点都是拿kiro打窝，看起来便宜，实际上因为缓存每次重建，价格反而很高

- 这个缓存不是LLM返回的缓存数据，是中转自己算的，本质上还是降低价格，不如字面上直接降价格好了。服务器还少算一点。kiro ide都没有缓存回来，这种假缓存，有啥意思

- claude的kiro渠道反代的成本目前也比gpt高，现在k12、bugteam都还活着，如果没到彻底没token，我想我应该不会做kiro

- ## opencode: GLM 5.2 is ranking the highest on cost per session and everyone is raving(狂热赞扬, 极力夸奖) about this model
- https://x.com/opencode/status/2071830563317584346
  - which means if cost/session is high it might actually be a sign that the model is useful

- cost per session is really measuring verbosity × price. GLM 5.2 at $2.31/session might just pad its reasoning. a terse model that's right in 500 tokens doesn't score here — not because it's worse.
- Careful, high cost per session isn't a usefulness signal, it's a token count. GLM-5.2 sits at 4.9M tokens a session. That could mean people trust it with the hardest jobs, or that it's just chattier and less efficient. Same number, opposite conclusions. Cost measures usage, not value.

- ## [GLM5.2又有便宜的渠道了 - LINUX DO _202606](https://linux.do/t/topic/2499029)
  - 之前我们都知道可以在opencode go和commandcode订阅5美元和1美元去使用glm5.2，现在cline的也来了

- glm官方不能用，再聪明也不行，他的可用性甚至没有any能用的时间多
- 不存在封号，除非是几个人蹬一个套餐，不然不可能封号的，但429和慢这个问题，一时半会不可能解决了

- glm官方api的是fp8的, 很多第三方都是一致的
- 智谱自己部署的都是FP8，第三方大部分也是FP8，这个精度相比全量其实性能损失极小。

- 这个到底有多少额度也没说清楚，opencode go是明确说了月限额60刀的
- 这个20块包50刀, go是35块包60刀, 不过模型价格和go一样, 这个套餐也是用ds最划算

- opencode和官方的区别有的，特别是高峰期，我怀疑opencode在高峰期时会路由到一个更加量化的模型，昨天测了一下，同样的提示词，用opencode的api做出来是错的，清掉代码换官方的api一遍过，现在是三持渠道了，公司的自部署一到高峰期首字几十分钟都有 只能换着蹬了

- 直接接到cc里面缓存命中咋样，和opencode一样吗
  - 感觉差不多吧，opencode每次请求花费$0.7左右，cline也大概这个数
- api接入到cc switch里面显示的缓存也太低了吧。。。

- 银联信用卡就能买。刚在cc-switch里配置好了，跟opencode go一样需要开路由转换才能在claude code里用。

- ## [半夜和plati的opencode商家聊了聊 - LINUX DO _202606](https://linux.do/t/topic/2491652)
  - ladykiller这个商家之前看佬友说存在一号多卖的情况，当时我刚买了一个（不过是stripe代付），还在纳闷怎么能做到这一点的，恰好最近glm5.2用量很大又急需大量opencode订阅，最终还是没忍住又买了几个。
  - 卖家没法在L站上回复，在这顺手当个传话筒, 一号多卖可以联系卖家换号。不过还是希望大家保持独立思考，这里只做一个消息转达。如果一定贪便宜的话那就最好还是走代付，自己准备邮箱吧。

- 我找的另一个mike什么的，我直接让他交付的邮箱，目前没发现有人公用情况，也做个参考

- ## [Cursor Pro (20 刀) composer+auto 额度参考 - LINUX DO _202606](https://linux.do/t/topic/2480590)
  - 看这样子纯composer2.5 的话大概在 7 亿的token 额度左右, 其实还是蛮够用的
  - composer2.5的 fast 感觉没必要开, 普通模式感觉就挺快的了, 贵了好几倍, 感觉不值当

- cursor 就是一个月总额度, 没有小时和周限额之说
  - gpt plus是走 5 小时限额和周限额
- cursor的全部都是月用量

- composer 2.5 不带 faster是怎么搞出来的？ 我一直faster的， 只能蹬个3亿左右
  - 入口是有点隐蔽, 不过配置都在 edit 这, 包括其他模型的 think 程度也是同样的入口

- 基于 kimi 后训练的, 基础任务开发体感是很不错的
  - 不过在做 agent 任务, 比如调 agent 的 skill 时, 我是遇到了它很爱枚举式解决问题, 改起 skill 不能符合我的预期
  - 其他任务感觉还是挺给力的, 我现在都是 gpt5.5 策划, 然后用 composer2.5 做实施这样就是

- ## [3X usage for Gemini models for all AI Plus, Pro, and Ultra users. Forever. : r/google_antigravity _202605](https://www.reddit.com/r/google_antigravity/comments/1tjbd1e/3x_usage_for_gemini_models_for_all_ai_plus_pro/)
- I hope they've fixed the high token usage too! because there's no point in resetting if one prompt would eat up %40 of the daily limit!

- When there's no fixed base, doubling is just a mathematical game.

- ## [兄弟们晚上这种红账单的cursor pro怎么卡的呢？ - LINUX DO _202604](https://linux.do/t/topic/2021819)
  - pro没到期 还有25天 主要我想知道这种红单的号怎么卡的 我感觉这种号是白嫖出来的

- 看起来是0云购漏洞，账单都是打开状态，没有支付，该不会是美国银行支付吧。

- ## [有大佬知道怎么速刷cursor pro吗 - LINUX DO _202605](https://linux.do/t/topic/2188946)
- 公开了号商不得饿死 

- 我觉得有可能是信用卡盗刷， 或者卡不为人知的支付bug
  - 就比如之前公开的刷ultra那样，但很快被封了，刷pro我看已经活了很久了

- [佬们cursor pro一天卡，25值得买吗 - LINUX DO _202606](https://linux.do/t/topic/2389291)
- 其实cursor pro速刷号性价比还算不错的，因为cursor pro速刷，也不会说续费之类的了
  - 一个号，高级模型的API等价额度是40刀左右（20刀内置+20刀的超额，偶尔超额可以到30-40刀，不过我没遇到过）
  - 也就是假设40rmb，能用40usd的API，而且至少保真，这比某些不保真的中转还要划算一点
  - 当然，你要确保卖家给你的是账号登录，不是什么插件之类的，那个有掺假可能

- 海鲜市场到处都是，速刷号，你搜一下呢
- 卖家说红账单是啥意思啊
  - 开账单没支付 一般3-5天挂速刷号
- 确认独享一般速刷没问题 但是红账单开不了超刷只能用45刀内正常用 取决于号之前有没有开超刷开了多刷20刀左右

- 那还不如Kiro月末倒数第二天0元买Kiro power呢，10000积分几乎就是Opus 4.8无限用

- 现在贵了，而且好多人都不卖了，也不知道为啥，用claude模型也就一上午吧

- ## [cursor auto夯爆了 - LINUX DO _202606](https://linux.do/t/topic/2475401)
  - 纯auto, 没有高级模型，海鲜市场一个月16.8。无限auto.
  - 1.5一天，无限auto, 其实就是free不停的换号，直连官方不降智。

- 我也买过这个，但是体验很差劲呐，问一个问题就要换一个号，有点折腾

- 感觉改一些简单东西还好，复杂bug改几轮都没改对地方
- 有明确的目标，方案还是很好用的。当纯牛马效果杠杠的。一天2块，香爆了。

- 海鲜市场的吗？咱们搞不能注册free的号吗？
  - free号额度很少的，你有注册机的话另说。主要是不贵没必要折腾。

- 还有老的教育优惠无限auto, 今天感觉确实香

- 我也用了一天了，估计咱俩用的同一个工具，我也是海鲜市场淘的16.8r一个月，比gpt5.5快，而且智商还行，干一些小活真的很棒
- 我个人用下来的感受就是，简单的 curd 这些工作完全可以交给它来完成了。另外你如果足够多的技能和 rules调教的可以，我感觉是比 人纯手写快，因为重复性简单的工作 是占据多数的，极少数疑难杂症可以 人介入 结合也能解决了。高级模型我基本不咋用了 除非快过期了。主要是要切换网络。很麻烦。绝大数时间 auto 是足够用的。

- [我想知道那种2元的cursor auto额度的pro号是在哪里买的，小黄鱼上也没有哇 - LINUX DO _202606](https://linux.do/t/topic/2365558)
- 站里面就有啊，哈雷佬就做出来一个这样的插件

- ## [如今性价比最高的模型或许是composer-2.5-fast？ - LINUX DO _202606](https://linux.do/t/topic/2395679/43)
  - 首先已知super grok 印度区价格为50人民币三个月，其次composer2.5-fast价格为 input $0.5
  - super grok每月额度为150刀，换算下来

- composer2.5-fast的道德感如何，能不能用来破限啊
  - 不能破限，完完全全就是cursor的模型
- 别说破限了日常对话都困难，没有系统提示词的情况下发个你好会显示
- 我用来逆向本地的vscode插件，做作业写考试都是没问题的，道德比gpt和claude低很多

- composer2.5好模型，日常用确实很舒服，其实cursor这边也还行，几块钱买个号能用好多
- 什么叫几块钱买个号能用好多，Cursor Free 的 Composer 2.5 额度很多吗 
  - 指的是 pro 刷完剩 auto 的号吧, free 额度很少
- 现在没了，之前有那种用完高级模型额度的pro号，几块钱composer能用一两百刀，不知道为啥现在买不到了
- 现在闲鱼还能找到，不过比起以前涨价到十块多了

- 感觉一个supergrok根本不够用，老马咋不开放composer 2.5非fast的

- 用的curosr 60刀跑非fast，速度也没差多少，跑了10亿token了，还剩好多额度。grok也能用非fast绝对爽翻

- ## [cursor高级模型已用完，auto和composer，可用额度还不少 - LINUX DO _202606](https://linux.do/t/topic/2413248)
- 是的，auto和composer是能用，使用起来auto偶尔会很聪明
- 聊胜于无吧，简单点的任务还是可以的

- 只有去年9月分前开的才有这个优惠， 等到期了也就没了 auto 也开始算量了， 我是在他们改收费政策前充值的

- [如何高性价比使用 cursor3 - 开发调优 - LINUX DO _202605](https://linux.do/t/topic/2258778/9)
- cursor官网说是auto和composer是单独的用量池
  - 但是我实测一直用composer2.5用到45刀左右就和其他模型一样用不了只能用auto啊？感觉和它说的逻辑不太一样呢 只有auto有额外的用量池
- 是的，我体验下来，发现api是单独有20$的额度，和auto+composer分开。我有一天不知道怎么开启了composer的fast模式，累计计费刀五六十刀了，但还能用composer2.5

- ## [大善人马斯克给 Grok build 上了 Composer 2.5 - LINUX DO _202606](https://linux.do/t/topic/2289594/13)
- Grok 是月限额，Groq heavy 订阅月额度可能比 GPT 5x pro 的周额度还低
  - heavy现在不少，原本是600刀，现在改成了1600刀，cpa里能看到
- 不要忘记heavy是一个月三百刀的逆天价格

- 30刀的 SuperGrok 月限额是 150 刀

- x premium的grok build额度是$40。都是套餐费用的5倍

- ## [想问下是购买cursor教育版一年呢，还是购买cursor按月半价付的pro呢？ - LINUX DO _202606](https://linux.do/t/topic/2451597)
- 半价会员至少是官方渠道，封号的概率应该会低很多。教育版的话就不太清楚了。

- 教育版会二次验证, 如果要买, 至少要商家质保一段时间, 比如一个月之类的, 要不然很亏的.

- 个人建议先按月半价付pro，理由有几个：一是官方渠道稳，不用担心二次验证翻车；二是看你用量不算特别大，月付灵活，随时可以停；三是教育版200多一年虽然便宜，但闲鱼买的被回收风险确实存在，万一用一个月封了反而不划算。半价pro算下来一个月也就$10，先体验再说。

- 买半价的成品号，这样可以超额使用。月抛半月抛也没负担，教育版的也不敢超额用，而且感觉随时会封号，提心吊胆的，用着也不爽。

- 以前买过两个教育版一年的，基本都是三个月掉线，店铺关门。

- ## [Deepseek V4 Pro 目前最便宜的渠道 1刀3亿token - LINUX DO _202606](https://linux.do/t/topic/2461029)
  - Commandcode Go Plan(1刀), 订阅需要缴纳0.36刀的手续费
  - 获得完整官网价格10刀的API额度、约66%的OPCodeGo的月限，限制使用提供的CLI，可通过反代用于别处。不限制邮箱，可多账号购买多个，1个3亿tokens，买5个就是15亿tokens了。
- 还有，这个是需要信用卡买，不是很方便，要是支持pp或者支付宝就方便点

- 用了0.2刀，然后号直接就被扬了
  - 不过好在退款了
  - 没反代，就正常在他的官网cli用的
- 我1周前开始反代，用到现在10刀用7.5了还活着，没想到是侥幸吗
  - 我接到openclaw里用的哈哈，没做什么复杂的事情，不过体感蛮聪明的。 反代再接newapi，5天用了 144M token，缓存命中率91.3 %，平均响应速率 3675ms， 官网看用了166m token（一开始没接到newapi里用），7.1刀额度，我感觉还不错

- 需要反代，而且他们的接口很奇怪，还要传一个什么taste的参数，感觉会降低智商
- 1刀 go plan只能反代，15刀起的套餐可以用openai/anthropic api

- 所以是opencode go是v4flash最便宜，command go是v4 pro最便宜？不过这个command go要额外交零点几美元的手续费

- ocg感觉现在的免费额度被砍了，挺少的
  - 换个ip就行

- ## 📌 [Opencode Go 套餐额度分析(GLM、Deepseek对比官网) - LINUX DO _202606](https://linux.do/t/topic/2424234)
  - 按95%的缓存率估算可用Tokens
  - glm 5.2 - 167M
  - kimi 2.7 - 226M
  - mimo 2.5 - 4863M
  - minimax m3 - 721M
  - qwen-3.7 - 818M
  - ds-falsh - 4863M
  - ds-pro   - 446M
  - 由于Deepseek的缓存太便宜，随着缓存率提高，可用Token就会成倍的翻。相对而言，GLM的缓存价格是正常的，因此没有DS的巨额增长
- 最特殊的就是ds4pro了，因为官网降价而go没跟进。也就是说其它都是5刀买60刀，而v4pro是5刀买15刀，虽然没那么值，但总归还是值的。
- 确实是，尤其是考虑，GO还有DS4 Flash/Mimo V2.5几乎无限的额度

- GLM Pro、Lite套餐额度(有佬友说Lite月限非高峰期90M，高峰30M，Pro官网标注5x Lite)
  - 根据信息简单估算：3个Go基本平替GLM Pro，价格每月 [35+5(google账号)] * 3 = 120 元 < GLM Pro(149元/月)
  - 缺点是每月需要折腾新号5刀，优点是没有高峰期倍数

- pro 的話, 就是5刀價格(首月) / 10刀價格 買60刀的額度, 外加一些免費模型, 
  - 其實單看額度, 其實比起其他coding 套餐, go 是完全沒有性價比的, gpt plus 20刀但月限起碼有500-600刀
  - 好處是有免費的模型用, 加上可以多模型組合用

- 我看我自己的D老师官网用量，真要用一用一天就是两三个亿，按目前的缓存水平，也得0.1元/1M，一天也跑二三十块，有点难绷。

- 我们订购的智谱codingplan团队版，目前用了几天，算下来，一周520M左右，一个月算下来，1200块钱/2080，约0.58/M
  - ocg纯算glm5.2的话，70块钱150M，约0.47/M
  - 但是智谱团队版现在是2个席位起购，而且经常429，普通的也抢不到。
- 其实谷歌账号没多难搞，5元一个，算上去就是33+5=38，开三个(114元)就是GLM Pro(5xLite 149元)了
  - 普通的抢不到，可以试着多开一点5刀的opencode go就行了，邀请还多送5刀

- 性价比最高的是应该是DeepSeek v4pro吧，flash这种小模型到处都有免费，不需要花钱，minimax m3给的额度多，但能力属实也不大行，不过我没用qwen3.7，不知道这个能力如何，它额度比d4p还多一点

- 我一周用了112M的Flash，和177M的Pro，才把周限用完，月限50%，怎么可能单用200M的Flash就23%

- ## [有关 Ollama Cloud Pro 的情况分享 - LINUX DO _202606](https://linux.do/t/topic/2442235)
  - 目前 Ollama Cloud 上的 GLM-5.2 是很快的，再经过我自己的一层中转（美西服务器，回程优化）+一层本地代理后，今天下午的TTFT为5.86s，平均TPS达到了103.4
  - 类型	总Token	未缓存输入+输出	预估金额
  - 5h限额	14M	0.5M	$4.5
  - 周限	78M	2.5M~3M	$25~$30
  - Ollama的优势在于无需抢购、无使用场景限制、可选用多种模型、速度快，如果只是为了在编程场景中使用GLM-5.2，其实并不推荐（因为量太少了，不如官方国内站和OCG）。想要够用的话，必须搭配别的模型（比如消耗同样的限额，DSv4Pro能产出两倍以上的Token）或者购买100刀的Max订阅。

- Ollama Pro 20刀/Max 100刀（Max=5倍Pro限额）
- ollama这俩月削了很多额度了 以前量很大的 现在不行了
- 可能你近期没用过Ollama，现在Ollama的5h额度不到半小时就能用尽

- OCG每月限额60刀，少于Ollama，但是其首月订阅价格只需要5刀，算一下比例的话，是比Ollama更具性价比的
  - 相比起OCG，Ollama胜在高速。此外OCG的供应商是不确定的，而且传闻是FP4量化的模型（指DeepInfra；z.ai这种官方供应的目前是fp8）；而Ollama可以确定至少是FP8的

- opencode不够用，只用 glm5.2，opencode 的月额度仅能支持 1 天 10 小时或 2 天的使用

- ## [GLM 5.2 Cost: Opencode Go vs Neuralwatt : r/opencode _202606](https://www.reddit.com/r/opencode/comments/1ub1nvy/glm_52_cost_opencode_go_vs_neuralwatt/)
  - The $20/mo plan gives you 6kWh/mo, which is a 33% discount from PAYG. They offer a trial with $1 free credit, and an additional $4 if you add a payment method, giving you $5 to test out the service.
  - I've been testing GLM 5.2 usage at Neuralwatt with their energy based pricing.
  - Input Cache MISS = 1.9M Input Cache HIT = 17.9M (90%) Output = 0.16M Total Energy Consumed was 0.51 kWh, at a cost of $2.53
  - So how does this compare to OC-go? 1.9M input x $1.4 = $2.66 17.9 cache x $0.26 = $4.65 0.16M output x $4.4 = $0.70 Total Cost = $8.01
  - On the surface this looks like NW is far cheaper, but GO gives you $60 of usage for $10. So $8.01 / 6 = $1.34 in actual money spent.
  - If we use NW sub pricing, with the 33% discount the $2.53 would have cost $1.68. The higher subs offer better discounts, but even the pro $100/mo plan would have meant $1.55 for the 0.51kWh used.
  - Conclusion: NW's energy based pricing is novel, and is a very good deal, but GO is still the better deal. I may continue to use NW as a backup provider though.

- Yes, OC Go is a slightly better deal but the difference is you only have a $60 limit per month, once you hit that limit you can't do anything else. Meanwhile with NW you can just keep going forever since it's just API costs
  - Just create a 2nd workspace in your account and add a 2nd sub. Boom, another $60 to use.

- Huh, for me I got a lot better pricing with nueral watt. I generally get 10-15x of API price while go is 6x. 100 million tokens mostly of GLM for $3. I wonder if the cache made the big difference for you?

- NW is also known to use quantized models. So dumber
  - No, they don’t. The quants are on the model cards and they are accurate. They are very transparent on discord as well. They are running Zai’s fp8 just like most providers — including Zai.
  - Hell, not long ago they shutdown an openly discussed nvfp4 test on old 5.1 because they detected a subtle degradation edge case that didn’t meet their standards for it. And opened a bug issue with the upstream library to address it.

- ## [Neuralwatt - What is the most cost-effective API model that matches DeepSeek V4 Pro or MiniMax M3 in terms of strength and pricing. : r/opencodeCLI _202606](https://www.reddit.com/r/opencodeCLI/comments/1ubt6it/neuralwatt_what_is_the_most_costeffective_api/)
- Use GLM 5.2 short, it has 200k context, Enoght for 99 percent work, and is 3x inexpensive than GLM 5.2 with 1 M context, don't use GLM 5.2 short fast as it is a non reasoning model. Short gives 5-7 times token usd value, so kinda in opencode go category. But speed wise Neuralwatt is better, but it has fp8 (99 percent accuracy to fp16/native). Btw 10 Usd new plan at Neuralwatt will give 25 USD after 3 days. So, Neuralwatt with new account is technically ~ 2.5 x 6 = 15 times api value and Opencode go with new account is 2 x 6 = 12 times. Speed is better at Neuralwatt, accuracy maybe at Opencode go (not sure).
- The main variants to consider are “fast”, which have thinking disabled but are cheaper and faster, and “short” on GLM which has a 200k context window instead of the full 1M and is also cheaper. There is a short-fast as well I believe.

- 5.2 is expensive the 397b might be the best cheap bet short term
  - It apears 397B is weaker than deepseek v4 flash, on top of that v4 flash is free in opencode zen.

- ## [I burned through 19M tokens of GLM-5.2 for under $3 today : r/opencodeCLI _202606](https://www.reddit.com/r/opencodeCLI/comments/1u8l3qb/i_burned_through_19m_tokens_of_glm52_for_under_3/)
  - Based on OpenRouter pricing, this would've cost me ~$8.
  - Neuralwatt runs GLM-5.2 at FP8 precision 

- for GLM 5.1, in 30 days (with a bit of trying kimi and qwen) really, neuralwatt is amazingly cheap

- i just bought their $20/month subscription today and i can say yes the speeds are usually pretty good, although at times there were some latency issues for me at least

- If this is the good price, then I'm screwed when my zai legacy plan runs out. I'm using 340M tokens a week on the lite plan.

- for glm-5.2, Neuralwatt is still about 7 times cheaper vs standard inference provider zai.

- OpenCode Go + Neuralwatt is exactly the "stack" I use for my models, and I'm really happy with it! Can recommend!

- Codex 20x offers like 15B tokens per month of 5.5... that would be $2K+ for neuralwatt's glm. 

- Still not worth it. I spent 4.2B tokens with me Claude code 5x for 100 usd within the last month. This would cost me 595 dollars with glm. So… what is the point of paying for glm? I can’t get it anymore since they’ve risen their prices
  - The point is that you can spend way less than $100 and get a model that's good enough for your needs.

- [neuralwatt is suprisingly good. : r/opencodeCLI _202606](https://www.reddit.com/r/opencodeCLI/comments/1uaq80m/neuralwatt_is_suprisingly_good/)
- Either I'm doing something wrong, or this is a bit overhyped. 3m tokens with GLM 5.2 cost me $1.61 with 0.32 kWh energy consumed. Have it on the energy based billing.
  - Same, I saw someone used 19M tokens for GLM 5.2 and was charged $2.74 yet I tried it on my own and got charged for $1.15 for 627.9K tokens.

- ## [Neuralwatt has been a surprisingly good cheap pair with Opencode Go for agentic workflows : r/opencodeCLI _202605](https://www.reddit.com/r/opencodeCLI/comments/1tcq264/neuralwatt_has_been_a_surprisingly_good_cheap/)
  - some the models are FP8 quantized, but honestly FP8 has been pretty decent from my experience. I barely notice much quality difference for most coding/agent tasks compared to full precision stuff.
  - Token usage equivalent: around $23.21 ; What I actually paid: $2.56
  - I’ve already used around 33 million tokens on GLM 5.1 and it only consumed about 0.3897 kWh, which honestly surprised me.

- I just signed up and I’m getting very good rates (but weekends are typically good for every provider) and price. Over 100 TPS and $0.045 per Mtok on GLM-5.1-FP8. Way better than anyone else I can find right now.
  - Wafer and Crof both abandoned their request based subscription plans this week so a lot of their former users are now looking for better rates. I’m in search of a replacement for GLM-5.1 personally. Some Kimi 2.6 as well.

- Neuralwatt paygo is quite nice I've used 90mil tokens so far with GLM-5.1 and it costing me only $4.78. But I reckon if you are going to use it really intense the subscription for $20 you get 6 kWh is very reasonable too. Even me with 1200 GLM 5.1 request only costed me 0.9 kWh, but the Kimi-2.6 might be kinda expensive 129 request and its 0.12 kWh.

- ## [感觉opencode的go套餐很便宜 - LINUX DO _202606](https://linux.do/t/topic/2321251)
  - 5刀变60的12倍，对比kimi199才能拥有13倍，这个起售价对于小用量的国产模型很舒服了

- 35块钱的kimi2.6我记得大概3亿左右。kimi199的那个套餐我记得一周就是3亿多。而且还送个云端龙虾啥的，说实话go用GLM5.1和kimi2.6都很亏。最爽的还是用mimo和DeepSeek

- 很划算，正常是12X也就是5美元当60美元用、Deepseek之前有佬算过因为不是按优惠价算的最终是2-3X差不多5美元当15美元用，当国模备用很香
- v4pro新的价格2.5折大概是原价的4倍额度，5刀当20刀用。 go的计费是12倍额度，60刀， 如果go用的是pro原价计费的话go大概是v4pro官方额度的3倍量

- opencode go的套餐说明页是有说明隐私保护的。 其次官方说过前期是靠贴钱换用户量，再用用户量去和供应商谈折扣的。 企业大使用量的供应价格和我们看到公开的小额计费也是不一样的。
  - opencode go智力高的模型的性价比没有那么高：像dsv4 pro按计费首月5刀能用官方api计费大概15刀的量，只有3倍。
  - opencode go的优惠期肯定是有限的，到一定规模后取消优惠肯定得按10刀正价去看。

- 肯定是会卖数据的，仔细看zen套餐下面写着保护隐私xxxxx，但是go没有写，表明了go的套餐是要吃数据回扣的，卖给大公司之类的，基本不会亏

- Kimi 的有 Kimi 的专用金融数据库

- ## [求一个能爽用deepseek v4 pro的渠道 - LINUX DO _202606](https://linux.do/t/topic/2347970)
- commandcode，1.34刀可以买10刀的额度，多注册几个账号，ds基本可以爽用

- ## [佬们有没有量大管饱还好抢的 token/coding plan 可以推荐一下啊 - LINUX DO _202606](https://linux.do/t/topic/2428139)
- 35块差不多可以蹬100 v4 pro, flash 可以蹬400左右

- 5刀只有首月吧，后续得10刀了，
  - 取消订阅 然后 再次订阅我这 一直显示5刀 用三个月了
- 已经无了, 我之前就是这样, 这周一重新订阅显示10刀了, 直接换了个号

- ## [My Honest Command Code Review After Few Days of Daily Use : r/opencodeCLI _202606](https://www.reddit.com/r/opencodeCLI/comments/1u0vi9b/my_honest_command_code_review_after_few_days_of/)
- Opencode go 10$ plan gives 60$ usage but doesn't give deepseek v4 discount. So, except other models, if we use only deepseek, opencode is giving 60/4 meaning 15 dollar worth deepseek tokens. So 1$ spent on opencode go goves 1.5$ deepseek worth. Commandcode gives 1$ spend 2$ worth deepseek. Only opencode go 5$ first month plan is cheaper than commandcode 15$ plan.
- its just being advertised on command code that you'll get 2$ worth but actual models are very shit you are not getting the actual models you are paying for

- ## [Best subscription to buy when opencode go limits are no longer sufficient? : r/opencodeCLI _202606](https://www.reddit.com/r/opencodeCLI/comments/1ubwbl6/best_subscription_to_buy_when_opencode_go_limits/)
- Create new workspace. Create go subscription for that workspace.
- You could just make a new workspace and buy 2 opencode go subscriptions, I have found that nueralwatt is quite good but the models it offers are limited. For GLM 5.2 and kimi 2.7 it is significantly better value than opencode though, i got over 100 million tokens of GLM for less than $4 of payas you go or $3 of the subscription ($20 a month). But it has way less models than opencode go does.
  - Otherwise codex $20 is a decent amount of usage as long as you remember that gpt 5.4 high performs the same as gpt 5.5 medium while costing half, so dont ever use 5.5 medium. Claude $20 is also alright but I find their budget model sonnet is quite poor for how expensive it is. If you use a lot of deepseek and mimo commandcode is also alright, $1 for $10 of credits at official api rates, a nice one to subsidize other subscriptions since its so cheap.

- So it depends, as long as you think you’ll use 67% of your second OpenCode go subscription, it’s worth it to simply purchase a second one.
  - But it really depends on what models you use. If you mainly use DeepSeek and you’re not sure if you’ll use the full second subscription, you can just use DeepSeek directly through their API (it’s cheaper to use direct API if you don’t use at least 67% of your monthly limit).

- Commandcode 1 dollar is no brainer final backup.
  - Minimax m3 20 dollar 1.7Billion token plan.
  - Then openadapter and Neuralwatt.
  - I have switched from opencode go to Neuralwatt, but even in Nuralwatt 20$ << 2 opencode go memberships. Only benefit I am seeing in Neuralwatt is relatively cheaper GLM and kimi models. But, tbh kimi 2.6 ~ deepseek v4 pro and I miss deepseek v4 pro of opencode.

- ## [对于commandcode的coding plan计费有点疑惑 - 搞七捻三 - LINUX DO _202606](https://linux.do/t/topic/2408464)
- 网站上不是写着15美金的套餐包括30美金的代币么? 30美金等于~203元，没有问题的

- [求佬友推荐下token plan？ - LINUX DO _202606](https://linux.do/t/topic/2306514)
  - 还有一个commandcode go，一刀订阅，但是只能用他们的command code，不过性价比非常高

- ## 给各位提个醒，GLM Coding Plan 的 API Key，你用在各种客户端或者框架下，都能跑通。但是只有官方认可的那些，才不另外计费。
- https://x.com/wshuyi/status/2066071474813927458
  - 我们跑仿真，客户端出了白名单范围，于是 6 月份的账单一下子来到了 1700 多，比全球顶级模型的 Max 20x 套餐都贵
- 用错 URL 了吧，我接到手机里也没单独计费
- token plan 的 url 不是不一样的吗

- ## SuperGrok 近期有优惠，30刀/3个月，两天后截止, 可以买来蹭 composer2.5
- https://x.com/Stv_Lynn/status/2066208560703541626
- Premium+包含SuperGrok

- SuperGrok印区700卢比，折合人民币50一个月，只要Stripe能刷通就可以
  - 十几张卡都难刷通，最后走 iOS 礼品卡通的

- [supergrok 3个月只需要 51.82人民币(Grok Build可用composer 2.5 模型)  - LINUX DO _202606](https://linux.do/t/topic/2404134)
  - 亚马逊印区 购买礼品卡，使用招行万事达支付付款。不是招行万事达直接在 苹果印度区 App Store付款
- composer 2.5 模型用量怎么样，额度机制是什么？窗口还是积分？
  - 150刀每月，cpa可以看。缺点是只有fast，fast比非fast的composer2.5贵6倍。

- ## [我愿称 opencode go $5 为最佳deepseek token-plan - LINUX DO _202606](https://linux.do/t/topic/2398823/17)
- 蹬flash可以 能用30亿 pro不行 才3亿
- 但是切记，仅限蹬flash，别的模型是按照美金计价的，之后v4flash是人民币计价花美金

- 可是 opencode 的 DeepSeek v4 flash 不是免费吗？为什么要花钱？
  - 免费对于每个ip来说有额度限制以及上下文是200K，而付费是1m上下文

- 几个站佬的公益站里ds系列基本蹬不完，跑路佬每天25元，ds费用又那么低

- 用DeepSeek-Reasonix，命中基本都在90以上，也花不了几个钱，思考规划还是要用pro

- ## [Coding Plan 哪家强 - LINUX DO _202606](https://linux.do/t/topic/2361011)
- 刚买的火山，47个ds v4 pro的请求打满5小时，7%的月限额，还是opencodego吧

- 火山的模型倍率很高用不了多少，现在优惠10块钱也只能算一般，和你api价格区别不大（按只用deepseek的情况算）

- ## [GLM的coding plan套餐还行啊 - LINUX DO _202606](https://linux.do/t/topic/2396609)
  - 5h限额: lite-80, pro-400, max-1600

- 下午高峰期3倍，lite绝对是不够用的，我同时实测pro稍微上点强度的情况下下午也是不够用的
  - 调用时将按照“高峰期 3 倍，非高峰期 2 倍”系数消耗额度 
  - 限时福利：非高峰期当前仅按 1 倍额度消耗，持续至 6 月底。 注：“高峰期”为每日的 14:00～18:00 （UTC+8）

- 买了以后它的用量表会显示具体的 token 用量，但是不显示缓存。个人用的比较多的话，比如经常多开几个窗口同时执行大量任务，建议直接上 pro。极高频繁的话只能 max，虽然贵但用量是比国外御三家要大大得多的

- 理想很美好，现实抢不到，什么额度都抢不到

- 怎么没人写协议抢，我记得这个提前点亮教程出好久了
  - 有佬友分享的，从点亮按钮到抓接口更新了好几版了，以前点亮按钮就有机会抢到，现在抓接口都抢不到了

- ## [anthropic和codex各订阅套餐额度大公开 - LINUX DO _202606](https://linux.do/t/topic/2381961/2)
  - 最近，semianalysis针对anthropic和codex各个价格的订阅套餐的额度进行了测试，发现最贵的200刀订阅套餐claude-max-20x和chatgpt-pro-20x都是性价比很高的套餐，几乎可以用到1W刀，有没有佬实际测试过是不是和他的结论一致的，我用过codex的plus和pro-5x套餐可，感觉pro-5x的实际额度基本上是对的上的，但是plus似乎没有700刀额度

- 应该是按照官方API的原价进行计价，我一般是直接用cc-switch这种在后台监控用量，pro-5x还是挺准的，差不多就是3500刀

- 算是有参考价值的，但是不同账号貌似会有额度差异，例如codex的plus周限不同号可能有几十刀差异，这个额度测试可能是最佳情况下能使用到的额度吧

- ## [opencode Go套餐试水-速度测试和用量反馈 - LINUX DO _202606](https://linux.do/t/topic/2362288)
  - 最近codex用不上，想着试试opencode go套餐，看看是不是真的那么划算，额度有那么多，所有就开通了下5美元的GO套餐体验下。【支付支持支付宝，这一点比另一家CommandCodeAI友好多了】
  - 我的结论：果然，如果只是用deepseek-v4-flash，那确实是很多，但是在我的coding场景中，很多时候deepseek-v4-flash不行，就得切换到 deepseek-v4-pro / mimo-v2.5-pro / kimi-k2.6，这个时候额度就完全不够看了。
- 简单来说，就是 $5换$60，额度和价格人家都写清楚了，按自己平时的用量算一下就知道划不划算了, 注意v4 pro是折前价，所以用flash是最划算的

- kimi 就是有点贵, 效果是真好，特别是前端这块儿，感觉比GLM5.1强

- go还是很不错的 至少glm5.1能流畅使用

- 有空也测试下commandcode GO套餐（1$）:https://commandcode.ai

- 不确定是不是我环境的问题，ocgo订阅在claude code中缓存命中只有~50%，在pi/opencode都有~98%

- 免费模型好像是限制一天两百次调用
  - 我一直在使用免费的deepseek-v4-flash，绝对不止200次调用

- [bugteam陨落之后，天才程序员选择了opencode go，佬们你们是如何继续的 - LINUX DO _202606](https://linux.do/t/topic/2364217/2)
- 这个貌似无限不了了，现在限制支付宝了，一个支付宝只能支付一个账号。之前的工作空间bug也没了，不过如果纯用flash，10刀也不是不能接受，比官方还是便宜的

- 看你用哪个模型，头部的几个，额度不多。dsV4pro跟小米的那个量可以，挺多的
  - 我觉得它里面的GLM 5.1不错，就是GLM 5.1的额度太少了

- ## [火山引擎coding plan 怎么突然 9.9一个月拉新了 - LINUX DO _202606](https://linux.do/t/topic/2362049)
- 只是前2个月9.9，后面都是40.
- 这个套餐就是豆包coding plan, 因为其它模型都慢死了
- 之前开过, 实在是太慢了, 晚上根本用不成. 直接放弃

- 他这个coding plan的模型倍率巨夸张，不经用
- 昨晚试了一下，用deepseekv4pro一个任务都没执行完，就五小时限制了，倍率太高了

- 强制实名啊，要不用实名可以整个流口水的豆包玩玩

- 这种说多少额度就多少，说怎么限就怎么限。你甚至搞不清额度单位，哈哈。可以偶尔用用，别形成习惯和依赖就好。

- ## [想问下那些薅kiro企业10000积分的是怎么薅的啊？有大佬分享吗？ - LINUX DO _202606](https://linux.do/t/topic/2346176/9)
- 需要有一个企业（最好是美国企业，据说国内的企业也行），有一定的业务展示（官网等，至少表面你们在开发一些东西），然后申请 kiro startup (Kiro for startups - Kiro)，等审核，他们会根据你们的实际情况给不同的额度（比如我申请到了 4800 刀）。
  - 总之并不是没有成本，而且如果卖的多估计会被查，更多的是 aws 给初创企业的一种扶持，另外 aws 也可以申请一定的 startup 额度，本意是帮企业起步。

- ## [我的付费中转使用经验：一“必须”，四“不碰”，一“绝对” - LINUX DO _202606](https://linux.do/t/topic/2306954)
- 必须：
必须用多少冲多少，绝对不充计划之外的额度
- 不碰：
倍率超低的我不碰，绝对卖数据赚两份钱
频繁调倍率的我不碰，无论是活动原因还是啥，绝对不碰
有订阅的我不碰，卖订阅=跑路
充值限制多的我不碰，比如最低充值数额高于1块钱的，直接润
- 绝对：
绝对没有稳定的中转站
- 以上观点不适用一些官方背书的中转。以及一句忠告：不用任何中转，使用官方渠道。

- 我现在还有800+余额烂在某P站了，想想就来气

- ## [opencode go里的deepseek价格和官方deepseek api价格哪个更便宜？ - LINUX DO _202606](https://linux.do/t/topic/2292942)
- 我记得之前有个帖子算过，你每个月使用 token 超过七亿的话，那就开；不超过七亿的话，那就还是用 API 比较合适。不过，好像指的是 DeepSeek v4 Flash。

- opencode go是按token用量折算美元计费，套餐包含每月60美元的用量。具体来说，5小时限制15美元，周限30美元，月限60美元。而订阅的价格是每月10美元，首月优惠只要5美元（不会有人真的花10美元开第二个月吧？）
  - 模型的价格基本上是对标官方的，比如deepseek v4 flash和官方价格是一致的。但是有例外，deepseek v4 pro和mimo 2.5 pro的定价是官方的4倍。
  - 所以总结来说，v4 flash的价格是官方的十二分之一，v4 pro的价格是官方的三分之一。当然你得用完才划算。
  - 另外，opencode go的模型是支持直接外部接口+api key调用的，我的很多服务都用着它提供的巨便宜的v4 flash。

- ## [国模Coding Plan 在包含glm5.1并且随时可买的套餐分析 - LINUX DO _202605](https://linux.do/t/topic/2267936)
  - OpenCode Go > 讯飞星辰 > 百度千帆（新号有折扣券时）
  - OpenCode Go 整体体验最好，速度和稳定性都还行，热门模型覆盖也全。
  - 讯飞星辰 主要是量大，整体还能用，适合作为备用。
  - 百度千帆 如果新号真有折扣券，Lite 20 一个月的话，我觉得也能接受，但白天 429 严重这个问题还是挺影响体验。
  - 只算最划算肯定是v4f和小米2.5, 能用一百多亿.v4p5刀买怎么都比官方实惠的. 建议每次注册新号买, 10刀买两个号邀请还能多10刀一共130刀

- 国模或多或少都有短板。。说点个人看法。
能用的：
deepseek物美价优，就是首字和整体速度不太行。这个能力这个价格没啥挑的了。最重要的codex不能干的活他能干。
GLM不好买，下午体验差。。（有一阵没用过了）
kimi套餐量不大，能力还过得去，综合体验就是贵了点。这价格不如上A/或这大善人家的。
不值得付费的：
minimax纯量大。丢给一个openclaw实例狠狠地烧token不心疼。。能力捉急。。几个额外的额度如TTS 口播等额度还凑合。纯大冤种订阅了俩月，m3模型没大提升就不续订了。
mimo不评价，申请的额度用了半天丢给同事体验去了。

- 体验上的话, OpenCode Go 是属于那种, 之前偶尔会路由到 FP8 的超级快5.1之外, 大部分时间都很舒服的, 它的K2.6和5.1基本上不会出现429之类的情况, 就是60刀不是很够烧. 大部分时间可能还是得用 Deepseek Pro或者 Flash, 不然60刀很快就能花完, 只能偶尔用K2.6或者5.1爽一下
  - 联通云的话, 就相当的难受了. 白天的速度非常的离谱. K2.6的速度能到10~20 token每秒, 甚至比同一时间的5.1速度还要低. 5.1速度的话, 也是类似的15~30左右.

- OpenCode Go确实行，给的真够多。千帆经常性的限流 对我几乎不可用。 方舟的先开了个最低档，问了几个问题，看了下用量直接去退款了。

- go还有个大优势，就是目前可能最便宜的qwen3.7
- go只是个额度套餐, 我没看到有包mcp, 应该是自己配联网搜索

- 讯飞我用过高效版。glm5.1 没有思考。其他智谱的glm5、glm5.1、百炼的glm5 都有思考。此外讯飞的经常429和400，烦的很。
  - 讯飞默认关闭思考, 这个确实可以自己开的, 而且最近讯飞扩宽了, 429不多了, 还算稳定, 比较多的问题反而是有时降智

- ## [修了一晚上注册机，发现还是手搓算了 - LINUX DO _202605](https://linux.do/t/topic/2202258)
  - 下午手搓了三四个plus，实在是累了，于是想着晚上改改之前的注册机，但是改着改着实在是恼火了，不是这有问题就是那有问题，弄了一晚上实在没辙了，还是手搓吧，手搓大概3分钟一个吧，有改注册机的功夫都注册不知道多少个了

- 日区注册获取试用
邮箱使用outlook的邮箱，差不多4分一个，谷歌搜索就能找到相关的渠道

买完邮箱后接码可以用站内佬的开源项目进行接码 【开源自荐】OutlookMail Plus：专为注册而生

注册完成后获取美区的长链，这里可以使用以下油猴脚本
- 支付
打开长链后记得切换纯净的美国节点，下午我用垃圾节点没过，然后去LD士多花了199LDC买了一个月美国家宽嘎嘎过

这里直接使用支付的油猴脚本即可 GPTPLUS PayPal无卡激活 油猴自动化脚本

但是这个脚本有个问题就是长链的时候如果刷新太慢了会不勾选PayPal支付，还有就是使用的卡比较固定，这里我是让gpt改了一下，自动生成visa卡来达到一卡一号，虽然都是假卡 

- 接码
至于接码的话我相信大家都有渠道，同时告诉大家一个找渠道的方法，不涉及引流

闲鱼买过虚拟卡的都知道，stripe支付的时候有时候需要接验证码，商家给的提卡地址里面往往会带有一个接码的api，一般api和平台都是同一个域名，一张卡2块多还送短信验证，所以你觉得接码成本能高到哪去
反正成本不到一毛钱一个

- ## 🤔 [佬友们如何看待号商？ - LINUX DO _202605](https://linux.do/t/topic/2152488)
  - 没想到自己做公益，只是表达一下自己对现象的观察和思考，对事不对人，已经被称为伪君子了。公益佬友不能哪怕是有点羡慕商业中转赚钱，不然就是伪君子，中转商业放点福利，就是大善人么
- 每个人的想法都不一样。我的想法是: 赚钱嘛不寒碜
- 做号池中转的好多。确实是赚钱。感觉l站很多公益最后也是卖token了。

- 个人的感觉，来源如果是别人提供的公益，用公益赚钱，这是可耻的。但是如果是你也投入了资源、资金、时间等成本，用来赚钱，那是你该赚的。我的原则是，别把别人的好心当成自己赚钱的工具

- 这个世界就是在用信息差赚钱，海鲜市场的也都是。只能说一个愿打一个愿挨~至于这种现象，我表示能理解。但如果不提前告知风险跑路等等举措，那就是人心坏，这个没法理解

- ## [gpt plus日抛号注册原理 - LINUX DO _202605](https://linux.do/t/topic/2159178)
- 印度尼西亚gopay渠道订阅试用plus，协议批量注册，因为gopay开的试用plus就算是正常开的也只能活3天左右，大部分只能活6小时，所以叫做日抛号
  - 还有一个渠道就是 paypal 渠道，这个渠道相对来说活的久一点，这种商品常见号商卖的一键开通plus，价格在10元左右。这种一般质保3天。目前来说只有这两个渠道多一些，至于你说的google pay我了解的，现在就极少了。

- ## 运营中转站这段时间是真没赚到钱，只能说勉强cover了我自己用ai的消费。
- https://x.com/sukie234/status/2052067924257493416

首先整个系统由3个部分组成：
• 第CN2 回国专线服务器：放在海外但回国速度极快的 VPS，作为运行核心。
• sub2api：核心程序，负责把网页账号转成 API 接口。
• Cloudflare：把流量再绕一道，提升国内访问速度，同时隐藏真实服务器 IP。

你需要准备：
• 一台 CN2 GIA 或 CN2 GT 线路的海外 VPS（推荐配置：2 核 CPU、2GB 内存、20GB 硬盘以上）。

普通海外 VPS 在国内晚高峰几乎不可用，而 CN2 GIA 通过专线绕开了拥堵的公网节点，国内访问延迟一般在 150ms 以内。如果你买了不是 CN2 的服务器，国内用户体验会非常糟糕。

• 一个域名（建议在 Cloudflare 或 Namecheap 上购买，便宜的 .top 或 .xyz 也行，几块钱一年）。
• 一个 Cloudflare 账号（免费）。
• 号池：初期可以用 claude code pro 账户+ 注册大量gpt账户，货比三家去找到别的号商卡商，等后期你就可以搞claude code max kiro 反代 aws bedrock（去跟sales聊，基本能搞到7.2折），但是初期只需要保障claude code pro账号稳定即可，因为你需要养号，后期转max。

完整请求路径如下：
国内用户的客户端 → 解析到 Cloudflare 的 IP → Cloudflare 边缘节点 → CN2 专线回源到你的服务器 → 宝塔面板的 Nginx 反向代理 → sub2api 程序 → 你的号池 → ChatGPT 或 Claude 网页 → 数据原路返回。

购买并初始化CN2服务商
CN2 GIA 线路的常见服务商有 BandwagonHost（搬瓦工）、RackNerd、CloudCone、Lisahost。新手推荐搬瓦工的 CN2 GIA-E 套餐，稳定但价格略贵。预算紧的可以看 Lisahost 的香港 CN2 套餐。
如果你懂命令行搭建Nginx，手动部署SSL证书，那你就自己搞，如果你不懂可以使用中国程序员流行的宝塔面板，一键搭建Nginx、一键部署SSL证书、可视化配置反向代理，全程鼠标点击操作，新手也能轻松上手。
安装完Linux + Nginx + MySQL + PHP，就可以开始设置防火墙，够买域名，添加DNS解析。
最后去命令行输入ping.api. 你购买的域名，返回服务器ip就行了。

搭建sub2api:

sub2api 是一个开源项目，可以把 ChatGPT 网页版、Claude 网页版的 cookie 或者 session 转换成 OpenAI 兼容的 API 接口。

打开sub2api的官方教程，安装流程安装docker，拉取并启动sub2api的容器。

你需要把号池数据放到 /www/sub2api/data 目录下，sub2api 容器会读取这个目录。具体格式参考 sub2api 项目文档。

设置Nginx反向代理

添加完之后目标url是127.0.0.1:8080因为 sub2api 容器监听的就是这个地址。Nginx 收到外部请求后，转给本机的 8080 端口，sub2api 处理完返回给 Nginx，Nginx 再发回给用户。

后面你去问claude code 如何优化Nginx的配置，AI API 调用是流式响应（SSE），需要长连接 + 不缓存才能正常工作。默认 Nginx 配置在这种场景下会出问题，按照claude的提示优化，proxy_buffering 必须关闭，如果不关闭这个，AI 的回答会"卡一阵 → 一次性吐出"，而不是逐字流式输出。客户端会感觉非常慢甚至超时。

申请HTTPS证书：
OpenAI 兼容客户端基本只信任 HTTPS。HTTP 明文会暴露 API Key 给中间网络。
申请好Let's Encrypt证书之后，回到 SSL 主界面，把"强制 HTTPS"开关打开。

优化Cloudflare配置
测试HTTPS-开启cloudflare代理-Cloudflare SSL 模式必须设为 Full (strict)
AI API 是动态接口，Cloudflare 的某些"优化"会破坏流式响应。
Cloudflare → 你的域名 → 速度 → 优化。
全部关掉以下选项：
• Auto Minify（自动压缩 HTML/CSS/JS）：关闭。
• Rocket Loader：关闭。
• Mirage：关闭。
• Polish：关闭。

设置缓存规则：
Cloudflare → 缓存 → 配置。
Caching Level 选 Bypass，或者保持 Standard 但是后面用页面规则覆盖。
更彻底的做法：Cloudflare → 规则 → 页面规则 → 创建页面规则。
URL 模式：http://api.example.com*
设置：Cache Level = Bypass

设置防火墙规
Cloudflare → 安全性 → WAF → 自定义规则 → 创建规则。
规则一：限制单个 IP 频率
字段：IP source address，操作：Rate limiting，每 10 秒最多 30 次请求，超出后挑战或屏蔽 1 小时。
规则二：屏蔽明显恶意爬虫
字段：User Agent，运算符：包含，值：python-requests
启用 Cloudflare Argo Smart Routing，每月 5 美元，能在 Cloudflare 内部用最优路径路由你的流量。对国内用户访问海外服务器有 30% 到 50% 的速度提升。预算够推荐开。

测试上线
用 curl 测试 API，或者打开 CherryStudio 或 ChatBox，填写你的api地址和key做测试
使用Prometheus/Grafana，或者直接用宝塔面板做监控，可以看到 CPU、内存、流量实时数据。如果 sub2api 容器经常吃满 CPU，考虑升级服务器配置。

- 写完技术部分来写一下如何推广营销：营销这部分算是我的专长，首先我们需要一句话写清楚我们这个产品的优势：
  - 国内直连、高稳定、多模型 AI API 中转，支持 GPT-4o/Claude Opus 满血，企业级技术支持。
- 另外确定目标用户：

01.                                                                                                                                                                                                                                                                                                  个人开发者：
特别厉害的个人开发者其实自己也可以解决我刚刚写的那些东西，所以我就不跟这些人卷了，我去闲鱼上找了很多代写项目，毕业设计，软件开发的开发者，这部分人一般懒得折腾，不懂如何配置号池。

01.                                                                                                                                                                                                                                                                                                  ai套壳创业者：
他们需要稳定的api，高并发，子账号，针对这部分用户定制了一些企业级的面板和技术支持，然后去三四线城市的boss直聘/转转找各种ai创作视频，装修，ai做本地服务的小团队小企业，跟他们聊合作。

01.                                                                                                                                                                                                                                                                                                   中小企业/传统行业/实验室
他们需要合规，开发票，私有路由，所以我在国内开了个公司，给他们走合规公司签单。

其次就是做seo，小红书，抖音，比如我这篇文章就是一篇seo，seo的核心就是why what how 通过教别人如何搞中转站，如何使用claude code获取流量，当然你也可以发布在知乎掘金csdn个人博客V2EX、NodeSeek、SegmentFault、Linuxo
标题：

《国内直连 GPT-4o/Claude API，稳定 99.9%》

《破产后我在家开中转站日入过万》

回帖：在“求 API”“不稳定”问题下推荐自己

然后就是社群裂变：

在各大开发者群里面发自己的产品，并招募代理，通过免费试用 + 裂变实现冷启动。

注册送10刀额度，邀请好友双方各得5刀。

长期返佣：邀请用户消费的 10%–20% 返给邀请人。

针对学生用户，我们还有学生邮箱打折的优惠。

然后就是建qq群，把以上用户全部引流在群里，定期更新项目动态。

这样一条龙下来，你的生意就启动了。

- ### 我也总结下自己运营快一个月的中转站经验
- https://x.com/wangray/status/2052271405081997734
  - 结论跟 sukie 老师差不多，即使现在我有上千注册用户，日流水破千，但实际算下来并没有网传的那么暴利，用来当个副业，或者说像我一样是作为主业的增值服务那是划算的，不然现在埋头进来就是淹没在一片红海里
- 
我的初始准备：
• 一台 VPS，DMIT 家的 EB. WEE 年付款，本来用来搭梯子的，使用率不高，就直接拿来当服务器了
• 一个域名，我已有
• Cloudflare 账号，给域名开通 Argo 路由，月付5美元
• Stripe 收款：美国主体开通，单次手续费在3%左右，确实高，但是考虑到合规性必须用 Stripe
• 号池：我维护的都是 Claude Max 20x和 GPT Pro 200u正价账号，这也是为什么实际我赚的并不多的主因，成本确实高，包括提供的 Anthropic API 也是官 Key，基本是赔本赚吆喝，也正因为如此，前阵子 GPT 封号潮，对我们的稳定性影响不大
启动成本：$600-$1000

如何开始：
Step 1:
初始化 VPS，然后本地指挥 Claude Code 去服务器配置好所有环境，然后安装 sub2api 开源项目，跟随指引很快就能部署好一套服务

Step 2:
配置外网访问，在 Cloudflare 完成 DNS 解析，同时可以用 CF 提供的10年期 SSL 证书配置 HTTPS 请求，完成之后你就可以用域名访问你的中转站了

Step 3:
CF 优化可以参考 sukie 老师原帖，我就不再赘述，建议开的是 Argo Smart Routing，毕竟 CF 在国内部分区域可能存在不可访问的情况，这在一定程度上会有些改善

Step 4:
完成自测，考虑好定价模型，即可小范围内测，如果没问题就可以大范围公开上线

自此，你就拥有了一个自己的中转站

如何获客：
这应该是你考虑做中转站之前就应该想好的问题，如果你只是想搭一个中转站跟朋友一起分享平摊 AI 订阅费，这完全OK，但如果你想以赚钱为目的，你就要想好你的客源在哪里

中转现在已经是红海，你通过闲鱼/小红书/抖音去截流获客，转化低，而且竞争者的价格可能比你还低，反正就我的情况来说卷价格肯定是卷不动的

c端客户的流动性很高，哪家便宜就去用哪家，最稳的方式还是你有客源，或者参考 sukie 老师的推广营销方案，去找 AI 套壳创业者/中小企业/传统行业，这些客群只要求你稳定提供服务，现金流就是持续的，28原则放在哪里都是真相

- ## 老实人是赚不了钱的，最近也是听同行说一个前段时间刚开始干的中转站，严重掺水利润做到九成
- https://x.com/Pluvio9yte/status/2050436054591877593
  - 他们现在一个月就至少赚200万，基本是我们的50倍。
  - 保持初心很困难，听了他们这个我也动摇过。不过还是忍住了。这卷钱速度真的堪比没有风险的抢银行

- 掺水做不了太远的，用一阵子都知道，只能骗骗新入门玩龙虾的人

- 能用顶级模型的大家又不傻，一次骗就不会再信任，我们就不会要低价造假的，这行业最后就是拼口碑

- ## @justinsuntron孙哥也加入中转站创业了，有种刘强东搞外卖大战美团和饿了么的感觉。前期大撒币最是简单抢占市场的手段。
- https://x.com/eastweb3eth/status/2050156414954525009
  - 另外连孙哥都加入这门生意，说明这生意是真赚钱。对于消费者来说也是好事，希望更多竞争给消费者带来更多实惠。
下面我将列出自己收藏的全部中转站，排名不分先后，大家挑便宜和服务好的用即可：
01.       https://tokennav.cc TokenNav 中转站导航
02.       https://aibijia.org
03.       https://aigocode.com
04.       https://manage-xai.ainaibahub.com
05.       https://openrouter.ai
06.       https://subrouter.ai
07.       https://helpaio.com/transit
08.       https://packyapi.com
09.       https://openclaudecode.cn
10. https://api.ikuncode.cc
11. https://dapicloud.com
12. https://b.ai 

- 孙哥的投资眼光还是不错的

- ## [复盘：两周代理生意，从入局到出清 - LINUX DO _202605](https://linux.do/t/topic/2093866)
- 为什么入局
  - KYC 焦虑：Anthropic 即将对订阅账号做 KYC 验证，我们担心自己过不了——既然自己要去找代过 KYC 的渠道，那这条渠道反过来也能做生意。
  - 业务转型的判断：自营的 API 中转站对 to C 客户越来越难做，只有 to B 与稳定渠道能在官方封号的"猫鼠游戏"里活下去。
  - 代理模式的吸引力：在推特上观察到一类 Web3 风格的上游玩家，他们抓推流、提供渠道，下游负责销售与售后。"代理"这个概念第一次进入视角——本质上是把售后风险从供应商身上分摊出去。
- 投入成本
项目	金额	复盘
上游推流玩家的代理权	1500 元	价值在于进入代理群、认识同行，由此知道了 GPT 低价代充渠道的存在
上游一级代理（V2）资格	1200+ 元	过度投入。V1（约 600 元）就够用
- 失败原因
  - 入行太晚: 这条低价代充渠道从去年 12 月就稳定运行，我们整整晚了四个多月才入场。原因很直接：我们自己不用 ChatGPT，也没在跟踪这个圈子的信息。如果 4 月初就开局，结局会完全不同。
  - 没识别出倒计时信号: 4 月中旬，圈内已经有人公开向 OpenAI 举报上游的两家头部号商。我当时知道这件事，但判断 OpenAI 不会那么快修复——结果半个月内就修完了。推特上"凭证被回收"的提示同样被我忽略。事后看，这些都是窗口关闭前的明确信号。
  - 销售平台全部不合适: 
    - 闲鱼	对 AI 服务的关键词屏蔽极严，上架几次就被处罚，走不通
    - 小红书	收货周期 15 天，几乎没人提前确认收货；订阅两三天内就开始掉，售后压力极大
    - 链动小铺	一天后不直接退款，但客户投诉到平台仍会被强制退款；一旦投诉到上游或支付方，可能清空全部收益
    - 灰色品类，没有任何一个平台能真正甩掉售后责任。
- 最本质的失败原因是入行节点不对，其余都是次要：投入时间有限、代理层级买得太高、绑定上游过深。
  - 但两周不算白折腾。号商、卡商、代理、二级代理、分销平台、散客、中转站之间的链路，第一次完整摸了一遍。 下次再遇到类似的窗口，至少能在前两周内判断出渠道还能活多久。

- 你付费进群了难道没有了解出他们的卖的渠道都是tg吗
  - 我是想尽可能弄那种稳定的卖，做代理就是面对下游代理和散客，我也不想天天处理售后。

- 更多是没有自己的技术，GPT 低价代充现在还有各种门路，并没有像你说的死掉，当上代理不自己发展技术那就只能GG 了
  - 现在还有各种 IOS，优惠码开出来的 PLUS/Team 甚至 Pro 售卖

- 弄公益站吧，边培养人脉，边学技术，转收费站

- ## 美国公司含金量还在涨。这部分token的价值目前在30万人民币左右。除去公司成本外，这部分token的总成本仅为1400刀。
- https://x.com/xkajon/status/2047982771378040937
  - 小中转站很快会彻底失去竞争力。前提是这个渠道被大规模公开，不过离那天还有一阵。
  - 目前这笔账我算出来是这样的：成本 200 到 250 刀，最低换 2000 刀的 token 额度，最高可以换到9000刀的token额度，成本比反代还低几个数量级，并且在稳定性直接碾压。
  - 最吃稳定性的就是企业客户，而企业客户恰好是整个链条上付费意愿最强的一群人。

- 能用完都不一定吧，这个东西早被中转站玩烂了吧，特别是谷歌的，封控不是一般的严重，真上生产级别的项目，503 429一堆吧

- 一样美国公司银行卡 付完款claude就封号.. 当然是新号
  - 其中的变量有很多，包括网络环境、机器识别码等等，支付只是其中一个，能做的就是将可控的环节都做掉。

- 然后因为税务问题被罚几万 后面入境不了美国

- https://x.com/xkajon/status/2048255475305808156
  - 美国批量申请空壳公司去撸云厂商启动补贴，这路子根本走不通。为什么？我亲手跑完的，我最清楚：
  - 第一，新注册的公司拿不到 startup funding，零。公司没满三四个月，系统里连资格的影子都看不见。
  - 第二，想拿一千刀以上的补贴，加速器背书或者投资人背书，必须得有。

- ## [【GPT Team 疑问】一个账号能加入多个 Team 车队吗 - LINUX DO _202604](https://linux.do/t/topic/1762419)
  - 想问一下一个账号能否加入多个 Team，每次用完了就切换一下
- 可以加多个，是按周重置

- 会自动切换吗还是要重新oauth一下？
  - 要重新oauth

- [一个号加入好几个gpt team，封一个会被全封吗？ - LINUX DO _202604](https://linux.do/t/topic/1979774)
- 以前用的时候不会，team空间掉了只会掉那一个。
- 个人使用经验：只加team并不会封。我开的就为了加team的小号，目前陆续加了19个（前面18个被封，因为是纯小号，甚至懒得退出），目前还在使用。不同的team之间也不会互相影响，经常同时开车一个掉的快一个慢。

- ## [低价chatgpt plus渠道交流 - LINUX DO _202604](https://linux.do/t/topic/2050162)
  - 近日，由于OpenAI将谷歌0刀bug修复，凭证较难开出，但仍有其他源头能够开出凭证，且价格水涨船高，从以往7元涨到了现在的35元，相当于以往开5个plus，这中间的利润可想而知。
  - 目前，发现的最便宜的渠道为One. IDKey，只需20元即可开出plus (pro较贵)，为了避免被说引流，请自行搜索。
  - 还有更便宜的就是第一个月试用 (plus和team)，但是不稳定，站内也有教程。希望佬友积极交流，放出价格，可以不给渠道，以此给大家心里面一个价格线，方便了解目前鱼龙混杂的市场。

- 自用根本不需要那么高的成本，凭证复用才是高成本的来源

- team可以，有的卡需要垫刀才能开出来，有的卡可以直接开出来

- 佬友的渠道还是太闭塞了 目前日抛的价格在3~5块/个 plus成品号 三日team子号的价格在6~10元/成品
  - 最近好像还有一批jason渠道的，不知道走的哪个渠道，是9元号源，听说稳一周
- jason渠道有点意思好像都是批发几万出

- ## [分享下最近低价 GPT Codex 的来源(源头) - V2EX _202604](https://www.v2ex.com/t/1206503)
https://shop.86gamestore.com/ 最近泛滥就是因为这个源头下场卖货然后一堆倒卖的 plus7 元
https://ferrigpt.asia/ plus 6 元 5x 95 元 20x 160 元（这家 Plus 掉订阅比较多）
https://shop.nitro.xin/ xin 渠道散客买不到太低价格 代理 Plus 8 元左右
https://makerich.club/ chong 这个渠道不是源头，也是流传最久的渠道 价格散卖 5x 110 元 20x160 左右
@gptnocard_bot tg 机器人 20x 大概 60 元左右 plus 零成本（机器人队列比较慢）被大家论坛熟知就是这个 bot 下场送 20x.

申明：上面链接与我无任何利益相关。

现在外面任何 Gpt 代充都是这个原理，别相信官方代充 ios 代充。这个方法已经从去年 12 月份流传至今了。可以说从去年 12 月份开始你们在外面找的代充都是这个渠道，都是狠狠赚了你们一笔，别不信。
我也倒卖了一段时间，闲鱼卖不了之后，还开卡网卖了一段时间。闲鱼卖了几百单，小铺卖了几千单。总结异常的稳定，plus 掉订率 0.5%左右，pro 掉订率 1%左右. 至于封号基本都是你自己号的问题。

- 楼下有个卖货的货源 https://auto-subscribe.com/cat/2 这个应该是套壳的 chong 的大家别上当。这个论坛所有的卖 GPT 的都是从我发的货源来的充值界面不一样都是套壳的。原理很多人都懂但是能批量拿出卖的人还是没有几个的。

- OpenAI 怎么还没下场, pro 用的我好爽
  - 说不定早就知道了，要用户量，或者根本不想管。

- 源头都是零成本。一天几十万利润。
  - 谷歌 play 英国虚拟卡试用，然后抓包改账号 大概是这个
- apple 和谷歌充值特定账号后给个收据， 第二步这个收据绑定到一个账号, 即激活 plus/pro. 这个收据可以复用, 没有上限, 付款一次拿到的收据可以激活无限个账号

- 看到一个帖子，大概是说正常账号付款后在某个页面的接口中，会返回一个付款凭据的 json ，然后这个 json 可以拿着去给别的账号用，不知道是不是真的
  - 就是这个原理。

- 为什么第一个源头站，年卡比月卡还贵？
  - 年卡源头他们是有成本的，月卡可能用的 0 元购的链接没有成本。

- https://x.com/xkajon/status/2044979326630891642
  - 帖子被删，账号被关小黑屋。 就因为我把0成本GPT Plus 漏洞的技术细节写出来了。
  - 因为我他妈实在看不下去 Web3 那帮博主天天在那儿制造 FOMO。手里攥着个破技术跟攥着传国玉玺似的，藏着掖着，然后转头收你二百 U 教你怎么搞代理站。二百 U 学什么？学怎么帮他拉人头。
  - 我就一个态度：开源。扔出来，大家一块儿看，一块儿研究，一块儿学。
  - 外面那些收费几千教人“GPT 代充技术”的，教的就是这几步，GPT Plus 土耳其漏洞全公开技术贴(本文仅供技术交流。任何实际操作产生的账号封禁、法律风险，自行承担)
  - 原理：OpenAI 不查 Apple ID 对应关系，拿张收据就能给任意号开会员
  - 你 iPhone 上点付款 → App Store 扣钱 → Apple 把收据扔到你手机本地 → ChatGPT App 捡起收据 → App 把收据和你当前登录的账号 token 一起打包发给 OpenAI → OpenAI 验一下收据真假 → 给你账号开 Plus。
  - 漏洞就藏在 OpenAI 验票那一步。

- 其实你完全不用说的这么冠冕堂皇，说难听点，不就是你看不惯人家赚钱嘛，为什么非闲着没事儿干断人家财路呢？有需求就有市场，你有堵不完的路，何必把自己搞的这么累？赚自己能赚的钱，谁有谁的道和术，仅此而已。

- ## [team号有了之后，怎么给龙虾使用啊，能像公益站一样提供api和token吗 - LINUX DO _202603](https://linux.do/t/topic/1719944/21)
- cliproxyapi 走auth登录

- 加入cpa反带生成apikey。但是不建议不如直接使用free账号的5.2。龙虾太吃token了free量大管饱

- ## [站内有什么好用的codex中转站？ - LINUX DO _202603](https://linux.do/t/topic/1537844)
- 跳蚤市场频道，一直有，高强度的话，搞3~4个team够了，低强度的话，感觉一个都够了。

- 直接海鲜市场呗，15一个team，轻度用不完

- 目前我用过体验比较好的就是rightcodes和xyai两家，站内都可以搜到

- ## [L站赚钱指南：如何开中转站 - LINUX DO _202603](https://linux.do/t/topic/1723638)

- ## [有没有靠谱的Codex的team商家或者geminiUtral商家  - LINUX DO _202603](https://linux.do/t/topic/1768672)

- ## [6位数充值？用过的Claude Code中转商报价分享和成本分析 - LINUX DO _202603](https://linux.do/t/topic/1753106)
  - 最近由于 Claude Code 大量使用，在我自己已经订阅了 Claude 官方会员的情况下，难以忍受5小时的限制。又大量深度使用了多个Claude Code中转商。
  - 我看重的两点就是要稳定+独立号池。
  - 所谓稳定，就是当我想用的时候随时能用。
  - 而独立号池可以确保当一个服务商倒闭的时候，其他的服务商却还都在。
  - 最怕那种表面上好几个服务商看似独立，实际上用的都是一套上游共同号池，倒了一个就全倒了。
  - 中转成本更新 (3月)：3月中旬测试发现，在支持 opus [1m] 之后，有概率$200/月的Claude Max会员可以稳定榨出 $3500 的额度。（如果不担心封号，可以继续往上触及$5200）

- “CC MAX居然能榨出$3500的额度” 这属于是信息差了。
  - 最关键的就是：claude官方会员的缓存读取是免费的。 也就是说逆向服务商收的缓存读取费是纯赚。

- ## [中转管理系统！！中转商价格对比器 - LINUX DO _202603](https://linux.do/t/topic/1673364)
- https://github.com/Goingu/New-API-Price-Sync-Tool

- ## 对于中国市场而言，中转站的意义是帮用户：
- https://x.com/interjc/status/2050839205010661758
  - 搞定了网络；且不说有没有以次充好搞灰色的问题，是不是一定程度上扮演了机场的角色？
  - 搞定了支付；
  - 搞定了KYC；
- 中转站上游是原罪，需要用各种薅羊毛、仅退款等形式来获取 token 价差，把正常中国用户都给牵连。这是一个恶性循环，你越使用中转站，官方就封中国账号越厉害，然后反过来又越依赖中转站。这其中获利的只有中转站老板，但是也迟早会面临法律风险，就跟当初在墙内卖 VPN 的那些人一样，赚钱的都会被清算
  - 早期是这样，客户稳定以后他们就会以次充好了，上游风险会降下来

- AI中转站利润比机场高，法律风险远比机场低，的确是一个赚钱的好机会
# discuss-llm-api-free
- resources
  - https://github.com/cheahjs/free-llm-api-resources
    - free access or credits towards API-based LLM usage.

- ## 

- ## 

- ## 

- ## 

- ## 

- ## [免费token(下)-反代实战篇 - LINUX DO _202610](https://linux.do/t/topic/3041365)

- ## [🦐佬教你用上免费Token 不求人(上) - LINUX DO _202610](https://linux.do/t/topic/3041274)

- ## [三大 AI IDE（Trae / CodeBuddy / Qoder）国内版 vs 国际版：注册方式与免费额度对比 - LINUX DO _202609](https://linux.do/t/topic/2845833)
先说结论：Trae、CodeBuddy、Qoder 三家都分国内版 / 国际版，账号与计费完全独立，免费额度也各不相同，整理成一张表方便对照。

| 产品  | 版本  | 注册方式 | 免费账户额度 | 最低付费 |
| --- | --- | --- | --- | --- |
| **Trae** | 国际版 trae.ai | GitHub / Google / 邮箱验证码 | $1 额度 + 5000 次补全 / 月 + SOLO + 2 并发云端任务 | Lite $3 / 月 |
| **Trae** | 国内版 [trae.cn](http://trae.cn/) | 手机号 / 抖音 / Apple ID / 企业账号 | 500 积分 / 月，全功能免费，2 并发云端任务 | Lite ¥9.9 / 月 (首月) |
| **CodeBuddy** | 国际版 codebuddy.ai | Google / GitHub / X / 邮箱 / SSO | 100 积分 / 月 + 30 积分 / 天 (限时) + 新用户 250 欢迎积分 | Pro $10 / 月 (7 天试用) |
| **CodeBuddy** | 国内版 [codebuddy.cn](http://codebuddy.cn/) | 微信 / 手机号 / 企业邮箱 / SSO | 500 积分 / 月，限免无限补全 / 99 自动任务 | 标准版 ¥99 / 月 |
| **Qoder** | 国际版 [qoder.com](http://qoder.com/) | 邮箱 / Google / GitHub | 14 天 Pro 试用 + 300 Credits + BYOK + Qwen3.7-Max 每天 200 次 | Pro $20 / 月 |
| **Qoder** | 国内版 [qoder.cn](http://qoder.cn/) | 阿里云账号 (手机号 / 支付宝 / 淘宝) | 2 周试用 + 300 Credits | 专业版 ¥59 / 月 |

几个关键差异
Trae 国际版免费是 $1 额度（按 Token 折算成 Dollar Usage），并非无限；国内版才是 500 积分全功能免费。 仅 TRAE 企业版的旗舰版套餐客户可使用 TraeCode CLI。
CodeBuddy 国内版邮箱是企业邮箱（腾讯统一身份账号体系），个人邮箱不适用；国际版才是通用邮箱。
Qoder 国内版 = 原通义灵码升级版，走阿里云账号（需实名认证）；国际版独立，邮箱 / Google / GitHub 注册。
Qoder 国际版免费版带 BYOK（可接自有 API Key），另外 Qwen3.7-Max 每天 200 次免费调用。
9 月活动：Qoder 国内 / 国际版 Pro 首月 Credits 翻倍；Trae 国内版首月优惠价。

- Trae Work 和 WorkBuddy 国内版都每天有签到积分，前者每天 200，后者 100，后者的话，它的签到积分是通用的，可以在 CodeBuddy 里面使用。

- ## [Zcode 9月29日臭鸡蛋，1亿token，一个手机号能领两次哦 - LINUX DO _202609](https://linux.do/t/topic/2964362)
  - 我突然发现 zcode 有国内站和国际站，而国际站也可以用 + 86 手机号登录，所以一个手机号可以领两份鸡蛋！我已经三个手机号领了六份鸡蛋了，周末的 3 亿更是领了 18 亿！大佬们冲起来！
  - 每天 10 万份，先到先得的

- 相比 trae/workbuddy/qoder 这三家，现在用 zcode 反而比较安全。毕竟舆论和大众都盯着它，如果再干出偷代码的事，那智谱就可以原地升天，再也救不回来了。（PS: 过段时间就不一定了）

- 给 z.ai 上个代理，可以直接邮箱注册不需要手机号

- 怎么我的国际版不能用 86 手机号登录, 不挂梯子就行，可以了

- ## [grok free帐号额度问题 - LINUX DO _202608](https://linux.do/t/topic/2711842)
- 一个 free 号 build 有 50w token，看你日常消耗了，但是有点降智

- grok free 有 1 刀的额度，对应的 grok4.5 是 2 刀 / M，有 0.25 倍率的缓存，实际用起来差不多 1-2M 吧

- [Grok free的额度已降到500K - LINUX DO _202607](https://linux.do/t/topic/2663738/6)
  - 之前 2M / 每天 → 1M → 0.5M。 不过重置时间还是 24 小时
- 和 openai 一样，缓存是全局的，切号能续上

- [【grok free】你们要的单个free账号的额度上限跟刷新周期 - LINUX DO _202607](https://linux.do/t/topic/2562837)
  - 这是实测账号出现的数据包稳。总结：2M 上限 24 小时刷新。

- [Grok 4.5 官网说有免费使用额度，有佬测出来是多少吗？ - LINUX DO _202607](https://linux.do/t/topic/2550761/2)
- 官网 free 账号的额度好像是 2m

一天一刷新

- ## [codex和网页端的额度是分开的？ - LINUX DO _202609](https://linux.do/t/topic/2853444/5)
- cowork 是和 codex 算一个额度。chat 是无限额度的 免费用户是 luna 订阅用户是 sol

- 网页里也分普通对话和 work，普通对话是不占用额度的，work 就是对应的 codex，不是分开的

- 是的 因为额度分开，chat 基本无限，所以 plus 就有常用的操作就是拿 chat 来规划方案，codex 实际来执行，这样比较省 token。当然现在 tibo 重置频繁，luna 无限也不是特别有必要了。

- [佬们，GPT网页版和CODEX的6是分开计算额度的吗 - LINUX DO _202609](https://linux.do/t/topic/2868515)
- 网页版和 codex 两个是独立的额度，5x 每周好像是 50，20x 是 200 次 (for gpt-6)

- 独立的，而且还有插件，将网页额度接入到 codex 里，相当于可以用两套额度了
  - 可以在 github 上搜 WebCodex，最高 star 的就是了
  - https://github.com/yyjeqhc/webcodex

- ## [哈哈道爷我成啦，ChatGPT 可以当作无限 Codex 来用（并非 2api） - LINUX DO _202609](https://linux.do/t/topic/2904360)
- 最大的问题就是太降智，网页端降智太狠
- 网页版 6pro 现在用多了就会降智，而且还不提示，会写一堆垃圾代码。

- 我也缺额度，但是担心用这种方法薅会被 O / 制裁，现在这个不降智的 20x 号还是挺珍贵的，纠结

- 和 webcodex 比呢？现在在纠结

- ## [CPA 反代gemini 到那个harness最有好啊 - LINUX DO _202609](https://linux.do/t/topic/2897453)
- 我用在 claude code 里面的，还行吧，试过接到 DSH 里面，也还行
- 我是啥也没管，直接 CPA 反代出来后在 CC 里面用，目前感觉一切正常。

- claude，hermes 上都用过，claude 似乎确实搜索会返回空，工具调用有问题

- 我放 codex 里面感觉还可以

- 接到 pi agent 里面，各渠道都能用，暂时没有报错

- 实测 pi 和 zcode 都不错，3.8f 还挺好使的

- ## [gpt-5.6-luna现状 - LINUX DO _202609](https://linux.do/t/topic/2895875)
我经常一个文档上百万字丢给 luna，luna 大概半小时可以很漂亮的把我的活儿干完。
大概输出 10 万字。
最新的 ds 没试过，个人对 ds 的能力存疑，但性价比太低了，这几天去试一下。
gemini3.8 没用过，3.5 时代，gemini 最多一次性识别 10 万字，3.8 有进步吗？

- Luna 有这么长的上下文吗？
  - 有的佬。昨儿刚干的活儿，8 万行，108 万字的 txt。luna 吃的透透的。 干的活儿，我能给 100 分。

- 肯定不是因为不赚钱，只要不亏，客户再小都要养着。
主要原因是 luna 的用户太多了，容易高并发。
从中转站的角度来看，是没办法的事情。

- 之前一些站点 qq 群有管理解释过 主要两点：
高并发挤占其他模型的使用
太便宜 流量费都赚回不来

- 是的是的，所以就是占了并发的问题，一个号并发多了降智也顶不住

- 开 plus，或者上车 48team 呗，又或者维护一个 free 号池。三选一，执行难度都不高。

- 一个 free 号只用 luna 能用三四千万。比起 plus 等订阅还会每月重置。可以看看我的帖子好几个试试
- luna 基本无限用了，一个 free 大概 60M 的量，搞几百个，怎么用的完？

- luna 真的非常慢，而且要额外看很多调用 loop。

相比之下 300tokens/s 的 deepseek-flash-4.1 就非常快，还有多模态。测试调用代码库都很好用。可以代替 luna 了。

glm5.3flash 还差一点感觉，不是很智能，但是也能代替 luna。
主要是我 48team 用不完 luna

- 
- 
- 
- 
- 
- 
- 
- 
- 
- 

- ## [FREE存号越封越少，新注册号又秒封 - LINUX DO _202608](https://linux.do/t/topic/2830633)
- 我看卖 free 号的写的家宽注册 估计和 ip 有关系吧 这两天我买的号都挺稳的

- gpt 免费号现在只有 luna，luna 又便宜的要死，
基本都是开 plus，都不研究免费号注册了，省心

- 别用 outlook 邮箱了，换其他权重高点的，我 800 个 free 号全放在一个 vps 上，用的同一个机房 ip，目前还没出现大批量封禁的情况

- 我的还可以，每台服务器 100 个凭证，5 台服务器上的都活得好好的。前几天迁移了一台服务器，设备指纹和 ip 全变了，我以为必死，结果依然一个没死。

- 我 80 + 个账号好几个月了，0 封，都是域名邮箱 + 同一个 ip

- 我封的很少，基本一周死一个。还有几百个。反正也就用用 luna 和 5.5 基本都溢出非常多。
新注册我倒是没试过，过两天试试。

- 貌似最近新注册的 free 很容易封号，老号没怎么封，一个 free 额度我这边大概 2 刀出头

- 3 月份古法注册的 free，有 70 多个放在生图用的 cpa，每次 chatgpt2api 调用 web 渠道生图，至今都活着。另外一个号池用 5.6luna，直接干出 70 多个 401
- 协议注册的容易封。古法注册稳得很。已经积攒了几百个了

- 我用的家宽注册，也是秒封。很早之前注册的 free 有些还活着，不过陆陆续续也在被封

- webshare 伪家宽，但感觉与 IP 关系不大，注册一定不要太频繁。
  - 就是使用 webshare，一天一个 IP，一天注册 2 个号都不行，要么全封，要么只封一个
- webshare 真不便宜，3.5 刀一 GB。出口 IP 也是用的 webshare 吗

- 我之前六月份协议注册的 300 多个最近几天封了要一半了，难过 

- 也是域名邮箱，.de 的。控制注册频率，一个域名一天内不要注册太多。

- ## 📌 [最近刷到不少free号使用5.6luna的帖子，说一下我的个人经验 - LINUX DO _202609](https://linux.do/t/topic/2880659)
- 我从半年前的协议注册机时代就开始维护 free 号池了，自认为有经验，这是当时发的手搓教程还挺火热（已失效）
- 以下是我在普通机房 ip 的 vps 上，自用情况下总结的结论。

反代项目选择：
推荐使用 codex2api 或 cpa，我用的是 codex2api，很舒服，主要是账号导入兼容性比较好。

账号获取：
完全没必要自行注册，推荐在谷歌、bing 搜索关键词卡网、比价网
free 号价格一般在：
outlook、hotmail：六七毛以内，超过这个的不要买
iCloud、gamil：一块五以内，同样超过的不要买
商家自己的域名邮箱：不推荐，没好货，普遍额度极低封号极快。
因为成本都在邮箱上
同时注意商家备注，需要买已接码的！！！
购买后一般会发货 rt 或 sub2api 格式。
账号额度：
据我观察，额度只与邮箱域名有关，与 ip、使用方式基本无关。
outlook、hotmail：低等账号，运气好的能用三四刀，运气不好的一刀都不够
比如这个 hotmail 账号
iCloud、gamil：icloud 滥用有点厉害，比 gamil 的少。基本都在三刀以上，有的天选账号能用十刀往上，比沟槽的 plus 还多。

封禁情况与维护
free 号疑似有连坐机制，建议控制 free 号池单 ip 账号数量，这个数量我也不确定，稳妥推荐 50 以内吧。额度用光再补号。封号频率极低，基本月限额重置时会封禁两三个那样。
我个人号池长期维护在 20 个以上，50 个以内，主要使用场景是日常聊天，部分重复苦力活，还部署了一个站内佬做的那个 deeix 给我的家人使用顶尖模型。

总之，free 号薅 luna 还是很带劲的，也比较省心省力，如果有轻、中度 luna 需求的话，很推荐自己维护一个 free 号池

- 买来的 30 个已经接码的 free 号，接入 CPA 里面用了一个星期不到，全部要求重新登录
  - 买带邮箱凭据的

- 其他地方不知道，反正 free 号池反代出来的额 luna max 的速度慢到离谱

- terra 不错啊，现在我日常都是用的 terra，比 luna 好多了

- 4 月手动做了 170 个号，死了 10 个号，都是域名邮箱和 2925，刚开始 terra max 蹬了一会一个号平均 4 刀，越到后面一个号额度越少，只剩 2 刀了

- 发现我之前要二验的 free 号，现在也不用了，可以直接登录

- 火山 coding plan 只用 deepseek 就行了，或者 comm 的 1 美元也凑合用

- ## [TrueSOTA 中转站答佬友问｜$20 能用多久，Luna、生图和 Claude 预告 - LINUX DO _202608](https://linux.do/t/topic/2745388)
  - Luna：输入 $0.07，输出 $0.42，缓存 $0.007
  - Luna 我们还在正常供给，而且是真便宜。新用户送的 $20，如果简单粗暴地全按 Luna 输入算，大约是 2.86 亿 Token；全按输出算，也有 4762 万 Token。

- 

- ## [自己注册gpt free用luna疑问 - LINUX DO _202608](https://linux.do/t/topic/2735981)
- 这肯定要根据你的需求了，free 号月限用一个少一个。
自用 free 号池使用 luna 虽说够用，前期可能成本确实比较低，但是，长久以来感觉还是不划算，还要面临滥用封号的风险，再者，要不就找那些能用 luna 的中转站都比自建 free 号池稳定划算

- 不好用，我也是今天刚折腾。free 号一个号现在就只能用 1$ 差不多 20M 的样子，而且我不知道是不是我工具的问题还是 luna 模型的问题。一旦上下文较长了，模型就罢工返回处理部了了。 而且自己注册号都得接码，所以很不划算

- 我是觉得 luna xhigh 都都比 dsf 好用多了，除了速度慢

- 不赚钱，还把中转站负载弄得很高。我试过，一个免费账号好像能问 300 多次 luna max.

- 楼主你组 free 号池了吗？我用注册机 指纹浏览器 + 家宽 + 人工模拟注册的 free 账号一个多小时就 g 了你是怎么整的？

- 域名邮箱 + gmail+hotmail 组号池，有便宜几分钱接码。

- [GPT luna降价后，组free号池的性价比是不是高了很多？  - LINUX DO _202608](https://linux.do/t/topic/2683988)
- 其实是可以批量注册 + 批量接码，成本可以做到趋于 0，但现在的问题是 free 经常掉号，二次认证，已经不想折腾了。
- 有注册机，但是注册出来的账号都需要接码，成本太高了。

- ## [测了一下 gpt-free 账号的 luna和terra 额度 - LINUX DO _202608](https://linux.do/t/topic/2739318)
  - 测试条件：固定提示词、reasoning.effort=max、串行请求、30 天额度窗口。
  - Luna 和 Terra 使用同一个 Codex Free 30天额度池
  - Terra 的额度消耗权重明显高于 Luna，不能简单按请求次数或裸 Token 数量互换计算
  - Luna Max:  150w ~ 160w Token
  - Terra Max: 16w ~ 17w Token

- bug 账号可以做到 Luna max 周限 100M 额度，现在应该是优先级不高 总是 502

- 但是目前注册的 free 号要接码才能用在 codex 中，大佬有什么方法可以绕过接码么？谢谢

- 我还发现一个问题，刚注册的 free 不能拿来用，要养一段时间才行，我刚注册的 free 用了几下都寄了，但是之前 5 月底大封杀留下来的那一批还能狠狠用（而且额度比昨天刚注册的还多）

- ## [GPT Free 号为啥有的是周限额有的是月限额 - LINUX DO _202608](https://linux.do/t/topic/2771719/5)
- 十分之一的概率有这种 7 日周限号，但是下一轮额度就变回月限，额度没有特别之处，
  - 现在 5.5 额度 200k，luna4M（今天数据

- free 账号目前绝大部分都是月限额，周限额的号出现的概率非常的低但是有，具体原理不清楚
- 我有 10 来个，后面刷了几次又变成月额度了

- ## [分享个白嫖opencode 模型的方法 - LINUX DO _202608](https://linux.do/t/topic/2704105)
  - Base Url: https://opencode.ai/zen/v1
  - 密钥填： public
  - 限额根据 IP 计算，达到限额可以加个代理。
- 添加 2 个请求头： 
  - User-Agent : opencode/1.18.12 ai-sdk/provider-utils/4.0.23 runtime/bun/1.3.13
  - x-opencode-client : cli

- {“x-opencode-client”: “desktop”} 你那个太长了，用这些就行了，我都用几个月了

- 带请求头，比 API 请求次数更高，基本不频繁使用，一天 24 小时可以无限使用，北京时间 6 点半到 8 点之前有 503 可能，其余时间都是这样的，最好本地弄个代理，它有 4 个 ID，这是 opencode 内置的请求头
- 论坛搜 http 代理就有了，用 resin 聚合一下 (也是佬友写的)

- 不用伪装也可以用的，opencode 都没加什么限制

- 内置的只有 200K 上下文，做点小任务可以，让它抓包就可以，嫌麻烦就 resin 粘性代理

- opencode 的是直连官方 api 的，但 free 锁 200k 上下文
  - free 也是满血 1M 了。叫 AI 探测了一下

- 实测 3000w 就会提示要果 20h 才能用

- cline 改成这样 x-client-type : cline-cli

- ## We just launched free Kimi K2.7 Code in our free coding agent: npm i -g freebuff
- https://x.com/jahooma/status/2075775678633648503
  - Check it out! We have a web agent as well as the CLI.
  - Note that not all regions have access to all the models.
  - [Freebuff — the free coding agent (free Claude Code, Codex, Cursor & Lovable alternative) ](https://freebuff.com/)
  - https://github.com/CodebuffAI/codebuff /7.3kStar/apache2/202607/ts
- is there a reason users cant use kimi if they're using a vpn?
  - Sorry, it's only available in certain regions and vpns make that hard to discern!

- don't call it *free* when you have like 5 mins using and it's done. scam alert!
  - You get at least 5 hours per day! Not sure what you saw

- 
- 

- ## [免费魔搭实现token自由 - LINUX DO _202607](https://linux.do/t/topic/2531571)
  - 10账号轮询。500次glm-5.2、500次DeepSeek-V4-Pro、500次DeepSeek-V4-Flash，用完就切或者自动切，一天1500次请求实在不行就切到qwen又不是不能用，还要什么自行车，这个体验比nvidia好多了。
  - 图上几个模型都是限50
- 但是魔搭注册得要绑定手机号吧？没那么多手机号啊
  - 用朋友家人的就行，收两条验证码，一个身份证可以绑定6个阿里云
  - 一个身份证可以绑定6个阿里云，支付宝扫码一下就能绑，试过了很简单。

- 1m上下文，我今天用了50Mtoken，按次请求，平均每次100k token

- 哪来这么多实名…我也不太想用自己的，万一封了得不偿失了

- 魔搭的免费版限流特别严重。之前是调用量特别少，像ds-v3.2只能调用20次。ds-v4出来以后，我发现调用量给了500次，阿里突然这么好心了？一用才发现嗷嗷限流，体验感和满大街发的mimo差不多，跑两步就限流，再跑两步又限流。

- ## [最近总结的免费用 GLM 5.2 / DeepSeekV4 的几个方法 - LINUX DO _202606](https://linux.do/t/topic/2441446)

- ## [怪不得copilot 积分用的这么快 _202606](https://www.nodeseek.com/post-786737-1)
  - 我把copilot接入了中转。之后使用了一段时间，结果发现缓存命中率只有60左右（CODEX应该是要到90%）

- ## [华为出code cli了，无限用GLM5.1 - LINUX DO _202606](https://linux.do/t/topic/2405921)
  - https://gitcode.com/openharmony-sig/deveco-code /MIT
  - 面向 HarmonyOS 开发场景的 AI Agent 工具，支持代码编写、编译构建、设备运行、文档查阅、运行时调试及 ArkTS 问题修复等能力。
  - 基于开源项目 OpenCode 扩展开发，保留了 OpenCode 的终端交互、配置体系、 Provider / MCP / Skill / Plugin 等能力，并针对 HarmonyOS 工程增加了 DevEco Studio、Hvigor、HDC、Skill、HarmonyOS 知识库、ArkTS 检查和设备调试相关集成。
  - 暂不支持 Linux。HarmonyOS 编译构建、模拟器与真机调试依赖 DevEco Studio，且目前仅提供 Windows 与 macOS 版本。
  - 当前免费提供 GLM-5.1 模型，单账号默认每分钟 50 次请求。也可以通过 Ctrl+A 进入 Provider 选择界面，配置支持的第三方模型。

- 替大家试了，吐字非常慢，不如公益站

- deveco看起来非常像opencode原版，比mimocode的定制化程度小，不知道有什么额外的功能

- ## [不同服务器上调用Nvidia免费api成功率区别挺大的 - LINUX DO _202606](https://linux.do/t/topic/2357012)
  - 我在两台服务器上部署了newapi，调用nvidia的免费api。 主要测试调用deepseek v4 pro，ds比较热门。
  - 一台是美东的dedirock，1H2G小弱鸡，cogent->4837线路，延迟250ms～300ms，大部分时间调用ds v4 pro是失败的；其他模型整体测试成功率也不如下面这台skyline的。
  - 下面这一台是小鬼子家的skyline，1H1G小弱鸡，软银->4837，延迟70ms～100ms，大部分时间可成功调用。
  - 按说即便所属地区不同，调用的也是nvidia同一个算力池。但明显小鬼子家延迟低这台小鸡实际调用成功率更高。
  - 我连着三天不同时段测试了，最开始我以为是dedirock上newapi版本旧的问题，更新后再测试依然是这个结果。整体上skyline这台服务器调用成功率就比较高，尤其是ds v4 pro模型。

- 可能是恰好时间点的问题，nvidia的api就有时候只会卡顿3分钟左右就又变流畅了

- ## [闲鱼上卖的反重力从哪里来的 - LINUX DO _202605](https://linux.do/t/topic/2215828)
- 我是建议不要买，买了给自己找罪受, Antigravity对号的各种风控评价，你如果号白的话用起来很不错，如果号黑就是一直429

- ## 📌 [L站，GPT羊毛史官 编年史 - LINUX DO _202605](https://linux.do/t/topic/2196712)

- ## [有没有用Kiro反代的佬 - LINUX DO _202605](https://linux.do/t/topic/2141352)
- 用kiro-go，都不用安装kiro客户端，直接添加cookie就行，我玩了一天没被封

- 是的，打开app.kiro.dev/home网站，右键审查元素找到cookie，然后填入 凭证 JSON
  - 填最后那个，像这种格式就行[{“refreshToken”:“xxx”, “provider”:“Google”}]
  - 拿到的是浏览器cookie有效期应该很长吧，我用了四五天都没失效

- kiro官方的提示词始终都在的，上游注入进去没办法去掉，只能加点提示词减少干扰了（不然直接在claude code之类的地方用会胡言乱语）

- [kiro额度超到1w+了还能用啊 - LINUX DO _202605](https://linux.do/t/topic/2178790/17)
  - 同一个账号，kiro ide可以正常看到使用opus模型，kiro cli就只能用DeepSeek 3.2等，有佬知道怎么解决吗
  - 因为cli默认不走代理，问一下ai加个环境变量就行
- 头两天一直用的4.7，很快很流畅，差不多从前天开始估计薅的人多了，现在4.7动不动就无响应，现在白天用4.6, 晚上人少的时候用4.7, 总体下来还是4.7用的多
  - 体感上还是4.7强一点，4.6遇到问题撞墙撞多了的时候切个4.7往往能很快解决，不过也没有压倒性的强，大部分活4.6干也没啥问题
- kiro go 超额也是不能用了，但是客户端好像还能用

- [Kiro反代情况 - LINUX DO _202605](https://linux.do/t/topic/2148687)
  - 跑了1天了 KiroGo 目前状态正常 一个号没有阵亡爽飞了

- ## [【开源推广】免费 Token Agent？用 yaCA 与 yaCA-Web 让你的 2api 模型也能调用本地工具！  - LINUX DO _202605](https://linux.do/t/topic/2169087)
  - 自己搓了一个仿 Claude/Codex cli 的终端 Agent，取名 yaCA（yet another Coding Agent）。基本仿照 Claude/Codex cli 制作，但特别加了工具兼容模式，通过提示词让大模型输出 XML 风格的工具调用，从而让一些无法调用本地工具的 2api 模型也能用上本地工具调用。
  - yaCA Web 作为 yaCA 的拓展包，主推的是默认 HTML 模型输出的功能，通过几个内置类名让模型轻松输出信息密度和组织程度更高的消息。运行时动态依赖 yaCA Cli，需要先全局安装并配置好 yaCA Cli。
  - 整体来说是人工 + vibe 搓出来的玩意，开始的时候还愿意自己手搓核心代码组织项目结构只 vibe 写迁移等繁杂任务并逐行审查，到后期项目大了一点就放开自我了……大部分 AI 写出来有效果就过也不看了

- ## [用Hub的一定要慎重，怎么制裁他？？？ - LINUX DO _202605](https://linux.do/t/topic/2132553/30)
- 我早在15天前就说过这个问题，发布渠道的人可以随时改价，可以让一个渠道本来免费，看有人调用的多了，马上改成高价来背刺用渠道的人
- 这个站理想是好的, 人人拿闲置的token互相交换, 但是完全不透明, 甚至还有暗箱操作的情况, 模型你都不好分辨是不是真的, 很花精力, 只能说有很长的路要走
- 看调用记录，是缓存读命中的时候，扣费非常离谱, 所以那个上游是钻了空子，假设佬友们试着调用一次，那无所谓缓存，费用很低，但是佬友们开始多次调用，缓存命中高了，费用就逆天了

- 还有人用haiku伪装opus4.6的。

- ## [Free Model List (API Keys) : r/LLMDevs _202603](https://www.reddit.com/r/LLMDevs/comments/1s020se/free_model_list_api_keys/)
  - Here is a list with free models (API Keys) that you can use without paying. Only providers with permanent free tiers, no trial/temporal promo or credits. 
  - Rate limits are detailed per provider (RPM: Requests Per Minute, RPD: Requets Oer Day).
- Provider APIs

Google Gemini 🇺🇸 Gemini 2.5 Pro, Flash, Flash-Lite +4 more. 10 RPM, 20 RPD

Cohere 🇺🇸 Command A, Command R+, Aya Expanse 32B +9 more. 20 RPM, 1K req/mo

Mistral AI 🇪🇺 Mistral Large 3, Small 3.1, Ministral 8B +3 more. 1 req/s, 1B tok/mo

Zhipu AI 🇨🇳 GLM-4.7-Flash, GLM-4.5-Flash, GLM-4.6V-Flash. Limits undocumented

- Inference Providers

GitHub Models 🇺🇸 GPT-4o, Llama 3.3 70B, DeepSeek-R1 +more. 10–15 RPM, 50–150 RPD

NVIDIA NIM 🇺🇸 Llama 3.3 70B, Mistral Large, Qwen3 235B +more. 40 RPM

Groq 🇺🇸 Llama 3.3 70B, Llama 4 Scout, Kimi K2 +17 more. 30 RPM, 14, 400 RPD

Cerebras 🇺🇸 Llama 3.3 70B, Qwen3 235B, GPT-OSS-120B +3 more. 30 RPM, 14, 400 RPD

Cloudflare Workers AI 🇺🇸 Llama 3.3 70B, Qwen QwQ 32B +47 more. 10K neurons/day

LLM7.io 🇬🇧 DeepSeek R1, Flash-Lite, Qwen2.5 Coder +27 more. 30 RPM (120 with token)

Kluster AI 🇺🇸 DeepSeek-R1, Llama 4 Maverick, Qwen3-235B +2 more. Limits undocumented

OpenRouter 🇺🇸 DeepSeek R1, Llama 3.3 70B, GPT-OSS-120B +29 more. 20 RPM, 50 RPD

Hugging Face 🇺🇸 Llama 3.3 70B, Qwen2.5 72B, Mistral 7B +many more. $0.10/mo in free credits

- The list is on GitHub https://github.com/mnfst/awesome-free-llm-apis

- ## [Claude Code Max，Opus-4.6的所有渠道研究  _202603](https://linux.do/t/topic/1740014)
  - Claude Code + Max反代拼车方案
  - Claude Code + Max中转站方案
  - Antigravity Ultra家庭组拼车方案
  - Antigravity学生Pro方案
  - VSCode + Copilot会员方案

- ## [Mistral API quota and rate limits pools analysis for Free Tier plan (20.02.2026) : r/MistralAI](https://www.reddit.com/r/MistralAI/comments/1rc8rwf/mistral_api_quota_and_rate_limits_pools_analysis/)
  - The goal of research is to map which models share quota pools and rate limits on the Mistral Free Tier, and document the actual limits returned via response headers.
  - Important note: On the Mistral Free Tier, there is a global rate limit of 1 request per second per API key, applicable to all models regardless of per-minute quotas.
  - Quota limits are not per-model — they are shared across groups of models. All aliases consume from the same pool as their canonical model.
  - Pool 1: Standard Limits: 50, 000 tokens/min | 4, 000, 000 tokens/month
  - Pool 2: mistral-large-2411 (special) Limits: 600, 000 tokens/5-min | 60 req/min | 200, 000, 000, 000 tokens/month
  - Pool 3: mistral-medium-2508 Limits: 375, 000 tokens/min | 25 req/min | no monthly limit
  - Pool 7: devstral-2512 Limits: 1, 000, 000 tokens/min | 50 req/min | 10, 000, 000 tokens/month

- ## [minimax m2.5的风到底怎么刮起来的？ ](https://linux.do/t/topic/1671843)
  - 使用体感甚至不如 k2.5 评分难道是对基准测试问题的特殊优化（拟合）来的？
- 官方会营销, 大v带着冲, 量就上去了, 还可以, 但是也有很多不足

- 不是每个人都会买gpt的api，所以就在推国产模型，方便购买。

- 看openrouter是因为kilo里面免费可用，和之前grok code fast一样，提供免费的模型刷用量，实际能力远远比不上跑分，还是不如sonnet 4.5

- 感觉除了价格真的便宜以外都是不足

- 我估计是他们公司绩效压力太大了，已经开始纯纯刷分了，当时m2.1比起m2.0还是能感受到不少提升的。但是m2.5我试了下几乎感受不到什么提升, 我估计他们就是为了快节奏发布专门针对几个benchmark特调了下然后就放出来给大家用，结果一用就感觉失望.

- ## ✨ [cline免费调用m3, mimo-v2.5, 和dsv4f, 支持创建key直接调用 - LINUX DO _202606](https://linux.do/t/topic/2321520)
  - https://api.cline.bot/api/v1

- [关于Cline免费模型在OpenCode的一些坑 - LINUX DO _202606](https://linux.do/t/topic/2322384)
  - 三个免费模型（v4/2.5/3）端点都不支持 Anthropic 和 OpenAI Responses 格式，只支持 OpenAI Compatible 格式（@ai-sdk/openai-compatible），否则返回
    - {"error":"Unauthorized: Please make sure you're using the latest version of Cline and re-authenticate your Cline account."}
  - 三个免费模型只支持最高 xhigh 推理强度（"reasoning_effort": "xhigh"），否则返回 Failed to create stream

- 注册还要手机号
  - 谷歌登录无需手机号, 直接送0.5
- 注册好了，Google SSO，也得手机号，好在支持 +86.

- 在手机客户端看起来没有获取到模型，不知道是不是平台不支持的缘故，我试试手动添加
  - 👷 实测需要手动添加模型名， 可在vscode-cline获取到模型名
- 免费模型还经常换，需要手动填写， 感觉有点麻烦呀

- 实测会对并发作限制，得和 opencode 一样搭配动态 IP 池才行

- 好像有日限额。已经429了哈哈哈哈，不过是一个模型算一个的好像
- 总调用次数：124 次
  Prompt Tokens：13.64 M
  Completion Tokens：0.09 M
  Total Tokens：13.73 M
  Cached Tokens：13.14 M
  账号单模型
  用的是deepseek-v4-flash
  24小时之后重置
- 也不算少就是了一个号每天, 还算可以

- ## ✨ kilo提供 [Kimi K2.5 MiniMax M2.5免费API渠道](https://linux.do/t/topic/1683518)
  - Kilo Code扩展里扣出来的
  - https://api.kilo.ai/api/openrouter/chat/completions
  - https://api.kilo.ai/api/gateway

- 但是我使用的感觉是，kilo的free模型很降智，甚至不如opencode的public。 
  - 无限free的api用得多的是英伟达，魔搭社区，grok2api的

- ## [iFlow账号被封了，高强度刷论坛，找到一个解封链接，佬友们可以提交看看 _202602](https://linux.do/t/topic/1658255)
- 我该怎么和它说我一个手机号要解封10个号？
  - 因为google账号不用绑手机，也不用绑实名
  - google登录: 你把全局翻墙打开，然后进去就有了：https://iflow.cn/ 

- ## [openrouter出免费模型路由了 _202602](https://linux.do/t/topic/1559289)
  - 稍微测了下，不是 50rpd，挺好

- ## [哪里有免费或者便宜的stt语音模型 可以接api用的 ](https://linux.do/t/topic/1211369)
- 硅基流动的 SenseVoiceSmall
  - Groq 的 Whisper-large

- 火山引擎有一个免费的，一个应用免费两个小时，嗯，挺够用的。

- ## [免费的AI服务额度 _202601](https://linux.do/t/topic/1516842)
- 日常我除了付费购买了 AI 编程，其它都使用一些免费的 AI 服务，这些服务额度有限
1、ChatGPT https://chat.openai.com
- 通用消息数：一个对话窗口大约 10–80 条 / 5 小时
- 图片：约 2～10 张 / 每天

2、Gemini https://gemini.google.com/
- 通用消息数：普通对话 约 100-500 次 / 每天，高级推理 约 5-10 次 / 每天
- 图片： 普通质量 约 100 张 / 每天 高清质量 2-3 张 / 每天
- Deep Research：5 份 / 每月
- NotebookLM：建立最多 100 本笔记本、每本最多 50 个资料来源与每日 50 次对话

3、Claude https://claude.ai/
- 通用消息数：约 20-40 条 / 5 小时

4、Perplexity https://www.perplexity.ai/
- 基础搜索：几乎无限
​- 专业搜索：3 次 / 每天
- 附加文件：3 次 / 每天

5、Grok https://grok.com/
- 通用消息数：标准查询 约 10-20 次 / 每 2 小时，高级模式 约 2-5 次 / 每 24 小时
- 图像：生成 约 10 次 / 每 2 小时，分析 约 3 次 / 每天

6、豆包 https://www.doubao.com/chat/
- 通用消息数：无次数上限
- 图像： 普通质量 无明确次数限制，高清质量 5 次 / 每天
- OCR 单次文字识别 ≤500 字 / 每天
- 手机端全量 AI 生成操作 5-60 次 / 每天

- ## [aistudio的模型 和 gemini上的能力上有什么区别？ ](https://linux.do/t/topic/1429519)
- gemini.google.com有提示词来降低推理强度。
- 我不会主观下判断这个提示词是否是官方故意降智，但客观测试结果显示，该提示词确实导致了在处理复杂问题时推理强度的下降。虽说推理强度的下降也并不是会使所有类型的回答质量下降。

- 我看到的内置提示词是增加推理强度的，请问你这个降智是哪一版的gemini？

- Gemini官网是产品, 之前被扒出来提示词故意降智, AI studio会好用一点

- 一个是卖钱的正式版，一个是对话用于训练的免费公测版。测试版不一定弱，但 Ta 是测试版。

- ## 💡 [【长期更新-授人以鱼不如授人以渔】公益站渠道公示（人人都可搭公益？） _202601](https://linux.do/t/topic/1477161)
  01.                                                                                       q2api(claude)
  02.                                                                                       英伟达ai平台（大部分开源模型）
  03.                                                                                       hf抱脸（大部分开源模型）
  04.                                                                                       groq平台
  05.                                                                                       硅基流动平台
  06.                                                                                       富可敌国平台（duck已许可分发付费站anti, 正在申请分发max）
  07.                                                                                       杂七杂八的短效羊毛平台（国外）

- [还有可以白嫖opus的平台嘛  ](https://linux.do/t/topic/1510785)

- ## [求免费/低成本的embedings（bge m3）渠道 ](https://linux.do/t/topic/1487194)
  - 手上有百万级别的记录需要embbeding。试用过本地部署，可惜太慢了；之前是用大善人siliconflow的，但是现在他们家即限制IP，（未实名情况下）又降rpm了，根本没法用。 
- 我也这么折腾了一圈。最后压着40rpm永英伟达
  - 多搞俩号撒

- [类似魔塔社区的免费模型网站，modelscope、openrouter 还有其他的吗？ ](https://linux.do/t/topic/1480347)
- 目前用 modelscope 模型，主要是 embeding 模型，导几篇文章就超限了，
- 以前用过 openrouter，但这个受限更严重了
- 可以自己跑一个，这个并发不高的话不怎么占用资源，可以先试试bge系列的(2.5 cpu 就能跑，也有现成的onnx格式的，java，python跑起来都很方便)，如果效果不好可以试试千问的(这个用gpu好一些)
- https://ai.gitee.com 这个估计有可能最符合你要求 大部分向量模型都是免费, 其他模型每天免费100次

- [哪里有高并发的嵌入模型？ - LINUX DO _202603](https://linux.do/t/topic/1805477)
  - 硅基流动的速率限制RPM和TPM有点不太够用，然后在论坛里找发现了魔力方舟，结果这个更黑，说是不限速率，但是运行了程序，还没轨迹流动的时间跑得长就给报错了, 关键是它提醒我要买资源包我想着用的量有点大，还是老老实实买了吧

- ## [OpenCode 反代断流问题解决方案 - 解决Antigravity\2api\反代\断流\回复一半不回\莫名奇妙中断  ](https://linux.do/t/topic/1487267)
  - 使用 OpenCode + Antigravity Tools API 反代时，经常出现以下问题：
  - 回复到一半就不回了
  - 莫名其妙中断
  - 长时间 streaming 时连接被意外关闭
  - 根本原因
  - @ai-sdk/openai-compatible 的 SSE（Server-Sent Events）处理与 Bun 的 HTTP 客户端存在兼容性问题，导致长时间 streaming 时连接被意外关闭。
  - 最终解决方案
  - 使用 @ai-sdk/anthropic 协议替代 @ai-sdk/openai-compatible
  - 之前断流是用 @ai-sdk/openai-compatible + OpenAI 格式
  - 现在不断流是用 @ai-sdk/anthropic + Anthropic 原生格式 + 模型映射

- ## [One API还是用New api 还是有更好的 _202512](https://linux.do/t/topic/1378708)
- 我有一个旧的one api，渠道管理功能没法自动获取和添加渠道的所有模型，添加了新渠道要手动填写模型。
  - 但是one api可以自定义api的key，比如自定义成使用者的拼音全拼, 而newapi必须要自动生成sk-XXXX
  - 所以公司用one api的人很多，都用自己的名字作为key，想为整个公司更换成new api都不行。一换就要全部人都通知一遍，而且我们的one api添加了好多渠道, 想不影响现网使用0影响转移到newapi根本没有头绪。
  - 所以你还是直接用newapi吧
- newapi先在后台创建key，然后去数据库改成自定义的，数据库存的key没有sk-前缀，api调用的时候也可以不加sk-前缀，之前测试过，sk认证的时候会截取第一个“-”之前的部分丢掉，只使用第一个“-”后面的部分作为key认证，不晓得现在这个逻辑改了没，自定义的时候注意一下横线的问题就可以了

- Done-hub项目更好，大佬在站里
  - 支持，我就是从new API换到done hub了，功能更多，如果是第一次个人用其实我推荐done hub。

- One 最干净简洁，但很多基本功能都已经跟不上了例如参数覆盖啥的。只是以前用的 One 不想换就一直用着。

- 
- 
- 
- 
- 

- ## [天塌了, 今日Oaifree正式宣布跑路 _202411](https://linux.do/t/topic/272321)
  - 不论是打开new.oaifree.com，shared.oaifree.com还是Cloudflare Workers反代都会跳转到there is no wall

- OAIPRO是始皇对官方API的中转，绝对保真，其他的估计都会或多或少的掺假

- ## [cliproxyapi反代出来的接入到cherrystudio还能调用bananapro 出4k图吗？ _202601](https://linux.do/t/topic/1426093)
- 可以出图的，CLIProxyAPI里面配置就不需要配置cherry studio了，图是4K的

- 自定义参数设置成这样试试imageConfig json {“aspectRatio”: “比例: 比例”, “imageSize”: “4K”}

- gemini返回不止一个，cherry只选取第一个，就是最低分辨率那个，所以你无论怎么设置都不行。你需要用Antigravity-Manager那个带后缀名的就可以直接出4k

- https://github.com/bohesocool/gemini-chat

- ## [claude-relay-service 和 new-api 哪个更适合个人用户聚合中转站？ ](https://linux.do/t/topic/1415646)
  - 个人购买了几家中转站的服务，也使用了社区的一些大佬的公益站，之前一直使用CRS做聚合，但是好像很多佬友推荐用 new-api 做聚合，有佬友做过对比么，这两者哪个更适合呢？

- 个人聚合使用比较推荐octopus，axonhub, llmio这些项目嘞
  - 这些在负载均衡，模型映射上做了更好的优化吧，并且是自用的话，不会太考虑多用户使用，所以也更轻便吧。我个人在用octopus，也是站内佬的，优点就是模型映射和负载均衡挺方便的，不同渠道的同一个模型可能名字都不太一样，但是可以批量定义同一个出口模型名称，然后你调用的时候用你自己定义的名称就行，你还可以自己设定负载均衡模式，轮询还是随机还是故障转移还是加权之类的。还有一个优点就是挺美观的，看着很舒服

- 这些可以先用CLIProxyAPI等项目将其逆向成api，然后再接到聚合项目里。实测挺好用的，我就是用CPA逆向反重力，接到octopus，然后用cc switch管理
  - 我现在也是这样干的，所以想着有没有可以跳过 cliproxyapi 这个的网关系统
- 其实CPA也能导入聚合其他渠道吧，把中转站公益站的放进去就行，不过负载均衡和模型映射不知道怎么样

- 我用的one-hub就是多渠道映射什么的不太行，很久以前搭建的，现在的工具都支持多渠道映射了好用很多

- 在用站内佬做的veloera(基于newapi二开), 因为有渠道前缀的功能挺好的用来区分不同渠道的模型, 不过可惜已经不更新了

- ## [开一个公益站前期大概要准备几个号啊？ _202601](https://linux.do/t/topic/1415483)
- 七八个肯定不够用，claude两下都蹬完了。但是Gemini3flash应该够100人吧，建议先开放100个名额试试水。站内大佬应该不少用的kiro，Geminicli加antigravity双逆向，再说还有捐赠。（即使这样，也很容易被撑爆）

- 七八个不够，七八个pro再全都拉家庭组 然后设置速率限制注册不知道够不够蹬

- ## [[公益 + 开源] BetterClaude 0.2：引入 Axisnow GTM 智能调度，亚洲链路智能调度+ 公益站直达  ](https://linux.do/t/topic/1407246)
  - 更新重点：结合 Axisnow GTM 做“智能路由再优化”
  - 这次升级的核心，是把入口域名做成全局调度 + 边缘执行的架构
  - 列出了公益站的请求成功率
  - https://betterclau.de/claude/wzw.pp.ua
  - https://betterclau.de/claude/runanytime.hxi.me

- ## [对于公益站多个渠道提供相同模型怎么聚合（newapi） ](https://linux.do/t/topic/1398050)
- 在newapi前聚合呢w

- gpt-load？不过我平常直接用 uni-api 了，自用的话抱抱脸部署的都还很稳

- https://github.com/atopos31/llmio /MIT/go/ts
  - LLM API 负载均衡网关
  - 基于 Go 的 LLM 负载均衡网关，为你的 LLM 客户端 ( claude code / codex / gemini cli / cherry studio / open webui ) 提供统一的 REST API、权重调度、日志记录与现代化管理界面，帮助你在一个服务中整合 OpenAI、Anthropic、Gemini 等不同模型能力。

- ## [NVIDIA NIM - Free DeepSeek R1(0528) and more : r/SillyTavernAI _202507](https://www.reddit.com/r/SillyTavernAI/comments/1lxivmv/nvidia_nim_free_deepseek_r10528_and_more/)
- Nvidia is much slower than the chutes

- [My experience coding with open models (Qwen3, GLM 4.6, Kimi K2) inside VS Code : r/LocalLLaMA _202510](https://www.reddit.com/r/LocalLLaMA/comments/1nzal91/my_experience_coding_with_open_models_qwen3_glm/)
- K2 0905 and Qwen 3 Coder 485B are entirely free, for unlimited use up 40 RPM from nvidia api. This is exactly two times more requests than GLM 4.6 MAX plan if we devide their 5 hourly quota into minutes.
  - The quota comparison is also wrong: the “40 RPM” and from what I could find with Qwen for their free CLI 2000 requests per day numbers are counting every single low‑level API call an agent makes, and a single non‑trivial agent run can easily fan out into dozens of those. GLM’s agent quota is per agent run, which can include a lot of internal sub‑calls, so you’re not even talking about the same unit of work. Like let me give you a close number of the value you get with GLM 4.6 Max, 2400 * 20-100 = 48000 - 240000 actual requests.

- [Roo Code, Cline, Opencode, Codex, Qwen CLI, Claude Code, Aider etc. : r/LocalLLaMA _202510](https://www.reddit.com/r/LocalLLaMA/comments/1o54lfc/roo_code_cline_opencode_codex_qwen_cli_claude/)
- Nvidia nim has free kimi k2 0905, unlimited use, 40 rpm, I highly recommend it.

- https://www.threads.com/@bsunter/post/DP6atv7EdIL _202510
  - Crazy that you can sign up for nvidia and get almost unlimited free access to their models and use them in OpenCode
  - Once you exhaust free credits (1000-3000 credits), you basically have to purchase credits. Or use models locally if you have nvidia gpu
  - droid is actually better in my use case lol. sometimes opencode just cant solve the problem but droid pass the case

- ## [“Request More” (+4, 000 credits) option on build.nvidia.com - NVIDIA NIM / Access/Accounts - NVIDIA Developer Forums _202509](https://forums.developer.nvidia.com/t/request-more-4-000-credits-option-on-build-nvidia-com/344567)
- 👷 We no longer use a credit-based system for build.nvidia.com. As you noted, this has been replaced by rate limits for trial usage. The rate limits vary for each model, and we do not publish those. However, you can see your maximum rate limit in the top right of build.nvidia.com
- what do you mean by the trial usage? When I created an account and get API keys, does that count as “trial“ or should I do something else first? And about the trial “period“, is it limited by week, month, or else? 
  - When you create the account and get the API key you are using the NIM as a trial. You don’t need to do anything else first. The trial period is not limited by a time period.
  - We use ‘trial’ to mean any use for prototyping, research, development, testing, learning, etc.
  - If you are looking to move an application from development or testing to production, you are no longer using it as a trial, so will need to get an NVIDIA AI Enterprise license in this case.

- [Cannot find the amount of credits left on NIM API _202506](https://forums.developer.nvidia.com/t/cannot-find-the-amount-of-credits-left-on-nim-api/337051/2)
  - we removed the credits system earlier this year. The NVIDIA API catalog is a trial experience of NVIDIA NIM, so the number of calls allowed during a certain period of time is designed to serve evaluation and prototyping needs only. The rate of requests will vary per model queried and may vary based on the number of concurrent users. To verify rate limits of the models being used, please check your account at the top right of the navigation bar of build.nvidia.com

- [Getting 429 Too many request for NIM cloud api _202506](https://forums.developer.nvidia.com/t/getting-429-too-many-request-for-nim-cloud-api/335755)
  - We are currently experiencing 429 (Too Many Requests) response codes when using the NVIDIA NIM cloud API. Previously, the same integration was working smoothly in our project. However, we are now encountering this issue even with as few as 10 requests in a loop.
  - API Endpoint: https://integrate.api.nvidia.com/v1/chat/completions
  - Please note that the API Endpoints are only to be used for experimentation, development, testing and research

- [Model Limits - NVIDIA NIM / Models _202504](https://forums.developer.nvidia.com/t/model-limits/331075?utm_source=chatgpt.com)
  - We do not plan to publish specific model limits, since the limits only apply to the APIs which are for trial experiences.
  - For unlimited usage of NVIDIA NIM, check out NVIDIA AI Enterprise, the Hosted NIM endpoint providers (Together.ai, Baseten, Fireworks) or DGX Cloud Serverless Inference.

- [Clarification on NVIDIA embedding/reranker API access and costs - Intelligent Video Analytics / Visual AI Agent - NVIDIA Developer Forums _202512](https://forums.developer.nvidia.com/t/clarification-on-nvidia-embedding-reranker-api-access-and-costs/354320)
  - Are you running your embedding/reranker model locally? If so, it’s free; it only consumes the computing power of your local GPU.

- ## [Deepseek V3.2 is now available on Nvidia NIM. : r/SillyTavernAI _202512](https://www.reddit.com/r/SillyTavernAI/comments/1poinrj/deepseek_v32_is_now_available_on_nvidia_nim/)
- Does anybody know if there are any rate limits for Deepseek models on NVIDIA NIM?
  - There's no daily limit, just a limit per minute; if I remember correctly, it's 40 requests per minute for everyone.

- NIM has extra content moderation guardrails that the official API doesn't have - the official API is dirt cheap and works great so I don't see myself bothering with this
  - Me neither, I actually prefer using the official API. But the Nvidia NIM models aren't censored, they're on par with the originals, so I don't think they have the protections you're probably looking for.
- Ok now that I'm looking more closely it looks like the content moderation micro service is an optional component - but looking at their terms of service, NSFW is not allowed and they supposedly scan for it https://ngc.nvidia.com/legal/terms

- ## [佬们，像这种缝合怪的AI应用聚合站，是不是有统一的源码啊，我已经看到好几个了 _202405](https://linux.do/t/topic/98476)
- GoAmzAI, SparkAI, 奈斯猫 AI 你试试看这几个，以前见过的就这几个

- GoAmzAI 授权 2400 定制5000+

- 这都是各种闭源二开，有的卖源码，有的只卖授权，开源很少

- ## [【首发】全新高颜值的VoAPI正式发布，免授权，基于NewAPI开发，完全兼容支持 _202409](https://linux.do/t/topic/218357)
  - 断断续续花了几天时间开发的， 基于 one-api 与 new-api 开发的更好看和轻便的 AI 模型接口管理与分发系统，免授权使用。
  - 增加登录 / 对话 / 绘画 IP 记录
  - 注：本系统为闭源程序，免授权，若有介意请勿使用。

- ## [各位佬，你认为最好看的newapi二开版本是哪个？ _202508](https://linux.do/t/topic/889486)
- Veleora

- 除了特别偏的 api 源，大部分都支持 OPenAI 格式，所以对我而言，与其要求它有一堆我用不到的功能，不如要求它好看一点

- onehub 我个人觉得最简单好看

- ## [【T佬】公益站被非法倒卖，我有风险吗 _202511](https://linux.do/t/topic/1150763)
  - 我公益站资源被咸鱼上倒卖 1w，本身公益站提供 openai 服务就不合规，我有风险吗？
  - 无论事件真实性如何，受伤的都是我啊。关站已经成定局。不管真假，先关站规避风险。

- 个人觉得没事，因为你个人没有盈利。

- 先出公告，撇清责任，让买了的去退款。 还要标明你马上关服了，钱不是你收的。 先免责再说，谁收的钱找谁去。 不然交了钱的误会你是参与方就惨了, 1W 数额说大不大 说小不小, 够得上那啥了

- 自己买几个，然后去后台看是哪个渠道？顺藤摸瓜，摸到了就举报他，摸不到就封自己号，要求退款！

- 百度开发的一款 AI 法律工具 ，依据恐怕是有的 [法行宝-您的免费AI律师](https://ailegal.baidu.com/)

- ## 💰 [有没有大佬搞一个靠广告盈利的免费大模型api站 _202510](https://linux.do/t/topic/1045546)
- 广告费远不够覆盖 ai 成本的。既砸了公益口碑，还要自己往里面垫钱，何苦来哉

- 参考腾讯元宝现状

- API 站不是用户界面啊。 文本里自动插入广告会导致大量场景无法使用。
- 可以是每天隔几个小时去站点页面上看广告获取额度，但不能是在客户端输出广告。

- 把签到改成看广告了是吧。

- 我们做过这种站点，目前已经关停了，我个人认为这个模式不健康， 或者广告人需要摸索出一个新的良好模式。
  - fmvp 大佬建议的这种模式和 x 果短剧等流媒体平台类似，大家一定知道，这种注意力剥夺式的广告，并不适合 ai-api 调用，因为开发者需要保持很强的专注度，如果一个开发者在一个 case 中，刷了 3 个广告之后，思想一定无法腾空。
  - ai-api 站点如果间接瞄准用户怎么样？ 也就是开发者需要按照 api 站点给出的接口示例，将自己的产品打造成多次请求中，固定向用户展示一次广告的方式。 这样开发者成本降低、用户为 api 供应商直接献力。—— 这个玩法就太新颖了，首先很多供应商不懂广告，广告的模式也很粗暴，开发者不仅需要向供应商妥协，还破坏了用户的使用体验，这样的产品就难生存了。这一点我们以后可能会看到有人破局。
  - ai-api 广告的植入方式，有个新玩意，那就是根据 prompt-keywords 的关联度，触发一些预设语，让本次输出结果除了 “顺利交差”，还 “夹带私货”。 AI 搜索引擎产品，在结果中根据广告主投放，修改权重，就是很典型的例子。这个相对优雅，但是也差强人意 —— 这样的产品竞争力不行，用户信任度低（为什么纳米搜索狗都不用）
  - 以上是几个简单的分析，有很强的主观色彩，但有很多现货的案例可以佐证，后期可以细聊。我们运营改旗更张，现阶段也在调研公益站点的生存之道 —— 调研 —— 你需要什么样的公益站

- 结尾插广告不影响使用，广告就没效果，自然不会有广告商投钱；影响使用可能就转向别的了

- 我作为程序员，不太能接受广告的形式，在上班中弹个广告出来
  - 宁愿付费，公司还能申请报销

- ## [各位佬的公益站点是不是都不支持上传文件 _202509](https://linux.do/t/topic/971390)
  - 我摸索了几天 添加了好几个佬的公益站 发现都不支持上传文件
- 我知道的只有官方 Gemini 和 OpenAI 的 Responses API 支持传文件呀, 而且大部分公益站用的还是 2api

- 模型原生支持文件的不多，换个支持文件处理的软件解决更快

- 很多 2api 都没处理图片 

- ## [目前哪个公益站claude code体验比较好呢？ - 开发调优 - LINUX DO _202511](https://linux.do/t/topic/1114843)
- 付费站体验都没几个好的

- 收费的都崩，公益现在也难，别勉强了。 搞个 GLM 4-6 勉强蹬一蹬吧。 我用魔搭的 KEY，小蹬也算够用。

- gemini pro 只能用 5 次。 超额就变成了 gemini flash 。

- ## 🤔 [如何最大化利用社区key（自动故障转移切换） - 开发调优 - LINUX DO _202510](https://linux.do/t/topic/1098166)
  - 现在各家 ClaudeCode 中转都难保障 24 小时稳定性，自动切换显得灰常重要

- Claude Code Hub 虽然目前还不支持 auth token, 但是负载均衡和故障重试这一块儿绝对是杠杠的

- claude-relay-service: CRS暂不支持自动切换重试

- 感觉无论key还是token都可以全塞http请求头里，让中转商服务端自行忽略处理
  - 那样就不符合请求透传的原则了, CCH 的原则是除必要头部外不对请求做任何处理

- [怎么看每个公益站的RPM呢  _202510](https://linux.do/t/topic/1108753)
  - 公益别逮着一个薅，开轮询负载均衡一下
  - 我也想问一下关于轮询的问题，很多公益站的模型命名都不同，应该如何导航到同一个id，我尝试在veloera里手动把渠道模型id改为同样的id，但是当我调用的时候，当一个渠道的模型无法使用，也不会给我自动轮询到下一个渠道

- ## [CC封号太严重了，上车就翻车，平替用CC+GLM还是CodeX ？友友们有经验吗 - 开发调优 - LINUX DO _202510](https://linux.do/t/topic/1092260/10)
- glm用着用着，会有问题解决不了的。还是需要一个能力更强的AI

- 有几个渠道
  - 1. 最省钱的 直接咸鱼买 尼日利亚 app store充值卡, 差不多89 RMB = 15000 货币, 刚好14990 可以订阅claude
  - 2. Google play 绑定国内visa 卡 , 应该也可以直接订阅claude
  - 3. 虚拟卡, bybit之类的就可以随便订阅了吧
  - 我现在是方案1 , 什么时候这个不好使了我就用虚拟卡订阅, 梯子是要的, 但是这个网站里面不是到出都分享免费的梯子吗

- GLM4.6现在都敢和GPT-5并肩了？这几乎没什么可选的吧，CODEX CLI，除了慢点起码在做事, GLM4.6超卖严重，你愿意和其他人一起抢卡和抽奖可以试试。

- ## [目前有哪些公益站支持codex？ - 开发调优 - LINUX DO _202510](https://linux.do/t/topic/1095599)
  - 国庆节之后用了一段时间codex，感觉不错，期间也用了一些公益站的。不过自从openai减量之后好像都用不了了。使用team也会报账号关联的问题。
- No available OpenAI accounts support实际上是由CRS导致的BUG，原先只需管理员在后台手动重置状态即可，同时她适配的也有问题，我是使用OAI-KEY的形式接入，居然也会被限流拦截，然后不走企业微信推送

- 大多数公益站的gpt-5只能聊天，不能工具调用。偶尔有公益站用的是官逆的gpt-5，属于站长用爱发电了。 

- [公益站codex要怎么配置呀 - 开发调优 / 开发调优, Lv1 - LINUX DO](https://linux.do/t/topic/1017195)
  - 公益站里有一些余额，想使用codex。但是不知道怎么使用。下面的办法都不行，是不是有些压根就不支持？这个配了也用不了，大佬知道怎么弄吗？比如23公益和 xmdbd
- 有些公益站不支持Codex的，支持的在文档或者公告里都会说明

- [第一種： 用上env_key，需export api key as environment variable]
  - [第二種：用http_headers，需在 auth.json加上api key，但不用export env var]
- 我用的佬的23公益站，方法二调用成功了，感谢佬提供的方法

- 不知道你是怎么调用的，如果是调用作为mcp的话，那就偶尔才能成功。因为这个只有基本的chat功能，你可以找一些支持fc功能的站点

- ## [一个 Claude Code 公益站，支持 GLM, DS 3.1, Qwen 3, K2 等 - 资源荟萃 - LINUX DO](https://linux.do/t/topic/895380/1)
- 虽然我创建了 Veloera。但用 new api 而不是 veloera 原因很简单，veloera 还没有 cc 支持  

- ## [B4U公益站的Claude是只能对话吗 - 开发调优 - LINUX DO _202510](https://linux.do/t/topic/1066446)
- 算是b4u的技术问题，没有部署用原生工具调用的版本，所以效果不太稳定

- 也不支持图片呢
- 接 roocode 用挺好的。 cc 是不行。

- ## [【B4U公益站】是克劳德，我们有救了！（每周六限时开放注册） ](https://linux.do/t/topic/801848)
  - 渠道技术： Claude-SessionKey号池→claude2api→FC使能
  - 模型特点：支持工具调用、上下文 128K+、支持 RooCode，不推荐接入 ClaudeCode

- 大转盘是彩蛋，在投喂站里，投喂站从主贴进去就好了

- [B4U公益站接入Claude Code尝试(CCR接入) - 开发调优 / 开发调优, Lv1 - LINUX DO _202509](https://linux.do/t/topic/921779)
  - 在站内查看相关的帖子，站长也开了接cc的研究贴，效果不太满意
  - 当前缺点上下文太小，导致经常触发上下文压缩，损失项目信息，回应也更慢。上下文小可能是其他原因，还得研究研究。更新：最新尝试64K上下文也行，mcp调用没啥问题，但文件编辑错误次数有点多

- 上下文好像是最近A社限制了免费对话上下文的原因，以前如果开启网络搜索是可以128k，现在都是20k了似乎

- b4u之前就提供了实验性claude code，用这个不需要用ccr

- 直接配置用CC的话，前几次试过，体验不好，错误率太高了。各种报错

- 之前用这个公益 ＋ cc 的时候经常不能调用工具，体感不是很好

- B4U用的应该是Toolify，原先对Claude Code的tools支持确实有限。这几天Toolify做了几次比较重要的更新，包括工具调用的格式强调、tool_call消息的处理等等，现在工具调用的体验应该会好很多

- 1，上下文绝大部分时间仍是128K+（每天有半个小时会降至10K）
  - 2，newapi:v08660之后，就已经支持直接cc以及其他代理工具，基础功能、文件读写编辑都可以通过测试，稳定性、速度、智商我都不满意，所以不推荐接入cc
  - 3，一直用的是杯佬的toolify旧版本，新版0827经测试b4u的适配性、稳定性不如旧版

- kilo使用b4u，发现大概120k附近就会开始报错了。

- ## [请问公益站就是有老板免费提供API意思吗？  _202510](https://linux.do/t/topic/1036007)
- 有一部分是
  - 用限时免费的渠道，转到公益站
  - 批量注册薅的免费新人福利羊毛，转到公益站
  - 批量 2api 转的
  - 低成本薅注册羊毛，转到公益站，比如批量虚拟卡开号，或者用接码平台批量注册硅基获取邀请余额之类的

- 公益站稳定性非常一般。经常回答问题一半就挂掉了。做项目的话老老实实买吧。
  - 我只知道我后台的 GLM-4.6 和 Gemini-2.5-Pro 的报错率不到 2%，绝大部分报错都是传了敏感内容

- ## [有点好奇公益站的API都是从哪搞来这么多的 ](https://linux.do/t/topic/1606515)
- 批量注册（国外 AI 不像国内大部分只需要邮箱注册、麻烦找网站和写批量脚本）、爬虫密钥（比如 github 总有马虎开发上传 key）

- 我买的 pro 号只拿来用 sora，codex 额度不蹬浪费了，遂开了个公益站

- 爬虫密钥都是什么时候的老黄历了，现在基本上扫不到了
  - 这些 api 站点的主要来源是各种各样的逆向。

- ## [公益站的api来源是什么 ](https://linux.do/t/topic/1099545)
  - 2API和投喂为主
- Gemini-2.5Pro和绘图系列为GeminiCli逆向，可以自行部署使用较为稳定的，不做项目推荐，因为在用系统系Claude魔改版本
  - Gemini-2.5-flash有个轮询分组，来源于其名称一模一样
  - GLM系类为官转，转接与官方渠道
  - GPT系类为官转，其中5-Codex来源于逆向Codex，5来源于微软AZ
  - KAT来源于快手官方平台转接
- OpenRouter、OaiPro 这种是正价官转（不过这俩不是公益），是纯官方 API
  - 其他公益站就是明确告诉你主要渠道就是 2api，公益站一般是免费站 2api，付费站则主要是 Pro/Max 2api，当然还有 GLM ￥0.01 亿万 Tokens 这种不是 2api 的随机羊毛。偶尔也有大善人 Azure、AWS 等赠金快过期了捐给公益站这种也是纯官转 API。

- [观23公益 翰林文苑有感 麻烦佬友们进来指点一二 ](https://linux.do/t/topic/1115602)
- 大部分都是平台薅羊毛或者 2api，但是都不稳定，很麻烦，没点信息渠道或者手段很难维持的，我的已经停摆了。2api 就不说了，站内一大堆，平台薅羊毛一般都是批量注册号来白嫖免费 api，再放到中转站轮询调用，我知道的有 iflow, 硅基，七牛云之类的，不过薅多了平台风控就严重了，后两个已经限制的很严重了。然后有手段的话海外的某些平台应该也能薅。你要搞的话可以试试薅快手国际版的，站内好像没见人薅，国际版的注册一个号给两千万 tokens，单邮箱就能注册，写个程序批量注册应该不难，不过只有 90 天有效期。
  - 总之我觉得搞这玩意信息差很重要呢，有些东西发站里会被蝗虫般薅秃，或者门槛高，违 f，所以比较少人分享

01. 首先你要有渠道，没有别往下看了
02. 你要有闲置资金，时间。至少要有自己的服务器吧，没有就得各种薅，折腾。
03. 有渠道，有时间，有资金。那就开始造。
04. 可以接入，newapi/one-hub/done-hub。记得在 Linuxdo connect 中申请应用接入，配置好 L 站登入。差不多就完事了。
05. 奔着公益去开公益，不是很推荐。我们都是奔着折腾，玩弄的。就比如我的，智谱年包 lite 230 / 年，netcup 服务器 55 / 月，各种七七八八还得 100 / 月。就这都还有人贴脸说各种不行。不过我很少回应。不行别用

- ## 🤔 [深入浅出，解密 L 站内中转站的秘密 - 搞七捻三 / 搞七捻三, Lv1 - LINUX DO _202509](https://linux.do/t/topic/981851)
- 目前据我所知的中转站分为两类：
  - 1 是通过类似 new api 进行转发的
  - 2 是直接提供官方账号的 sk 的

- 通过类似 new api 进行转发的，本质上连接到 claude 或者 openai，都是同一出口，中间过了中转站站长的号池，这里会出现一个差别 ** 缓存命中 ** ，也就是说如果同一个人，短期内都用一个模型，模型会更加容易记住自己要做什么，效率更高，费用更低
  - 改成多队列，按人分列, 提高了缓存的命中率，从而降低成本
- claude的plus和max套餐，区别在于使用的tokens，那站长们除了提高缓存命中，减少tokens消耗之外，当然就要给你的账户限制额度啦，假设一个claude max一天可以瞪1000美刀，那么一般的站长就会超发，会拆成每个人100美刀，卖15个人左右，因此你会看到中转站大多数都是按月套餐，每日限额
- 优势：轻度使用时，费用低，使用简单【不需要管节点和号池】
- 劣势：重度使用时，费用高，非同key比同key效果差【本人用中转站codex和gpt-team codex对比结果】

- 接提供官方账号的 sk 的
  - 除了缓存优势外，就是不限额，这个key只有自己在用
  - 优势：重度使用时，费用低，缓存命中高，效率高，效果好，稳定性高
  - 劣势：需要自备干净节点，具备一定的基础

- 少了一种：二开插件或者包装插件的，这种就是黑盒了。

- 公益站就多了，还是得分类
  - 如果只对编程来说，几乎比较少公益站能稳定运行，因为编程的封号概率极低，他们这些号主要来源于，别人想要激发退款流，而抛出来的账号，例如max用户，订阅是1个月，大概使用20天之后，就会抛出他们的账号，让大家刷，便于退款，公益站多数收集这些账号，途径包含L站或者隔壁站点之类的，甚至飞机上会有相对于的群聊
  - codex的途径相对简单，目前都是来自1刀team的比较多
  - 其余就是富可敌国的中转站们放出来的公益，比较没人用就是沉没成本，还不如趁机推广
  - 有以前一些AI中转站推广的时候送的余额+注册机堆积起来的，像火山，openrouter，硅基之类的，也有gpc300剩余的余额用于公益站的，渠道较多，稳定性也较高，打野的除外

- 目前的codex来源大多数是用野卡1美金开了一个月team，相当于成本很低，所以大家都拿来做公益
- 其实都是辛苦费，因为你不知道什么时候，号就掉了，掉了又要担心会不会黑卡，会不会风控，如果是境外卡，风控被冻结了，人是要去国外解冻的

- 野卡连卡都是野的，没有人在乎这个的，而且1刀team的途径很多，还有通过google pay去开通，另外openai没有claude监管严格了，应该知道自己热度不行了，封号的越来越少
- 国外一堆野鸡银行的信用卡，野卡目前也只能用来开1刀team，卡未必就真的是你的实名，月末你不还款，卡就被冻结了，但是野鸡银行申请卡非常简单，一般一次能申请20-30张

- 2API只能被拿去镜像站和酒馆，因为2API的没有function call，调用不了工具
- 不能调 function call的 还有一种，就是逆向的，说白了中转的背后和你在网页版聊天一样，这样就没有按tokens计费，这种在一些特定情况下就会不太好用

- 可以看看亚马逊对这个缓存的介绍，不是简单的问题，他默认的周期是5分钟， 系统会自动检测重复的代码模式、上下文和请求，同人同key命中率能达到90%。

- ## 看到一个同行退了，所以还是 A 厂“胜利”了
- https://x.com/tuzi_ai/status/1982641845575589987
- 这行当是时间窗口期生意, 无限开卡白嫖撬信息差杠杆, 1美金开个codex团队账号, 上百人民币往国内卖, 持续补号, 直到对手开始补漏, 生意就会进入消退期
  - 但这种信息差用不了多久就会出现一次, 跑通了渠道后就可以一直换品了
  - 最不济最后就是转成正规军呗

- ## [感觉大厂 2api 才是长期公益站的最好方案  _202508](https://linux.do/t/topic/919087)
  - 2api御三家 grok，qwen，z.ai
  - 都有共同点：注册简单，token 刷新简单/长期有效，高并发，稳定，0成本…
  - 反观其它大部分api羊毛的共同点：很难长期，渠道一公开就活不久，上某三字脚本大概率封号…
  - 不过2api缺点也明显，只能聊天，很难用于科研/代码领域

- 只是占有率还不高的吧, 占有率高了可能就去反2api了
  - 2api本来就不是很稳定的 而且还不支持很多功能

- 最好的方案当然是aws, 官转啦

- 2大厂的也有可能被封号，而且随便改点参数上点验证2就失效了

- grok4和qwen一堆新模型上线，都没改过已有模型的参数 老项目直接用
  - 有验证的只有grok一家，貌似只有亚洲ip才会触发

- 我跟佬友们保持长期良好关系，是我最好的方案

- ## 🤔 [各位运营公益站的佬，想请教公益站的key一般怎么来及封号策略 - 开发调优 - LINUX DO](https://linux.do/t/topic/838799)
- 免费轮询较多，或者2api（哪来的这么多富哥）

- 站内的稳定公益站都做的很有原则，没遇到随意封号，现在慢慢的只用稳定站了。本来是想均匀用，各站都用一点，不逮着一家薅羊毛 

- ## [关于站内各种公益站的一点困惑 - 资源荟萃 - LINUX DO](https://linux.do/t/topic/846699)
  - 首先感谢各位佬的大义，提供各种key，但是站内各种漫天飞的公益帖子 ，试过不少配置好了之后发现过几天就失效了，都让我产生一种是不是来骗赞的感觉。

- 3 级的就比较稳

- 公益站这种东西很多是朝生夕灭，毕竟免费的东西也没法要求，如果真的有持久的需求还是用正式的东西，公益的适合用在一时兴起的玩具上

- 看公益站渠道来源、大方程度（随便发个一千刀的大概就是来玩票的），其他的也区分不了，不排除部分公益是集合 L 站公益或者找个某个 2api 渠道后练手部署的，见仁见智
  - 再加上可能有号商打击，所以公益死得快是情理之中的事

- 不要对免费的东西有太多执念
- 既然公益，放出来免费用一段时间就可以，这时间可能长或短

- 可以用这样的逻辑理解：支付一个赞用以换取一个短时间的服务。这就好比淘宝上一毛钱一个的wps账号，便宜吗？确实便宜。长久吗？肯定不长久。我觉得编辑帖子花费的时间精力以及信息差本身自带的价值还是值一个赞的。

- 一个人从各种渠道获得了自己用不完的资源，打算贡献出来无偿分享给大家。这是一种美德。 对于这类人，我们应该赞扬他，而不是妄加揣测。 至于你想要找寻的稳定的公益站， @tbphp 的公益站做的非常出色，推荐。
- 放下对公益站的执念就好了，心态放稳，用的时候做好下一秒就消失的准备。当然，也有稳定的，所以T佬公益站的口碑就出来了不是。

- ## [公益站好多！已经对额度麻木了 - 搞七捻三 / 搞七捻三, Lv1 - LINUX DO](https://linux.do/t/topic/1091221/25)
- 我之前也注册了很多，后来慢慢的只剩几个主力了。因为稳定性是个大问题，工作中被打断这件事比较头疼

- 感觉kyx里面claude code不好用，上下文太短，根本写不了代码

- 没几个能用cc 的，没几个额度超过 10 刀的，没几个不是高负载、号池没号的
- 真能干活的没几个，现在用这ang。。。其他几个要么没额度，要么不能直接调用，要么截断。

- [Augment没了，接下来用啥呢  - LINUX DO](https://linux.do/t/topic/1090749)
- 能用claude code最好，不然droid凑合也行，
  - 现在cc中转站因为封号要么涨价要么降智掺水，体验可能还不如droid这个cc下位了，
  - codex我今天试了下，太慢了而且我ubuntu和他那个沙盒模式有兼容问题，这也运行不了那也没权限
- codex我因为这个沙盒问题体验很糟糕，但我看很多人也认为codex和cc是一个级别的，droid我是用了几天，我感觉比cc是能感觉出差距的，但droid免费用claude4.5+gpt5，而且速度很快，codex抛开那个在我电脑上的沙盒兼容问题外，速度也是太慢了，因为我没买那种特别贵的cc中转站，现在用的我感觉是降智很明显，所以我觉得目前我最舒服的是droid

- ## [求推荐稳定的聚合AI大模型平台 - 开发调优 - LINUX DO _202510](https://linux.do/t/topic/1084727/1)
- 满足你的要求的只有openrouter

- 公益站好像都不稳定吧？

- 站内公益站很多都很稳定啊，薄荷佬的，翰林文苑的，都稳定呀
  - 收费的那就看看富可敌国吧

- 我看现在富可敌国都是做codex和cc，没几个开放api呢

- 如果要稳定又要便宜，低价的是没怎么，原价的倒是有挺多

- www.hubagi.ai, 这个有国内的模型，比官网价格便宜，可以用api调用，也很稳定

- ## [如何聚合各家公益站的api - 开发调优 - LINUX DO _202510](https://linux.do/t/topic/1005534)
  - 站内有非常多佬提供的公益站，同时各家公益站又会有很多一样的模型，我的想法是本地搭建一个new，然后配置对接各家的公益站，通过让各家的api轮询，这样子用ai的时候就能雨露均沾了，各家api通过同一个模型名称调用，实现负载均衡
- 怎么实现的？我现在是用newapi重定向功能，的确是集合了，但是不能自动切换，还需要手动切换模型

- 之前有这个讨论，不过要注意，有些公益站是不能用new api聚合，怕二次分发，所以佬友记得要看一下公益站说明

- 很简单的, 模型名一样就可以配置负载均衡了, 自己配置一下模型名到id 的映射就行了

- 目前的方案是gpt-load+newapi, 等gpt-load更新聚合分组和重定向，自用就不用再搞个newapi了

- GitHub - atopos31/llmio: llm接口负载均衡工具 我自己写过一个

- ## [求推荐免费模型api，公益站付费的太慢了，只是用于ai中文翻译成英文，速度有要求 ](https://linux.do/t/topic/1061766)
- 免费的还要快准的 那就薅平台羊毛吧，或者本地搭建一个小模型，肯定嘎嘎快

- 4396佬的cerebras，嘎嘎快

- cerebras的快, ollama cloud的速度也很快 就是上下文砍了

- ## [佬，有哪些好用的公益站llm（个人对话，用量小）  _202509](https://linux.do/t/topic/930055)
- 很多佬的公益站是不让公开的，多水水或许就遇到了呢

- 都是站内的，只要到了等级就能看到了, 你如果的等级不够才看不到，多水就行了

- 所有公益站默认均不支持和对外分享。 除非站长本人同意了。 所有公益站发布原帖子有级别限制的， 默认不转发给级别不够的佬友。 还请新加入的佬友用心升级。

- [[KYX API 公益站] 红绿榜也来了 kunkun 背景也加上了 是ikun就来抽 ](https://linux.do/t/topic/1093602)

- ## [好奇这些公益站的商业模式是怎样的，如何赚钱维持运营 _202508](https://linux.do/t/topic/833661)
  - 论坛里一堆各种api网站，b4u inst anyrouter之类，频繁提供免费api，我一天就能嫖1k左右的货币（不知道是cny还是usd），很好奇这些网站是如何保持生存的，这种行为的目的是什么。

- 一般可能是有别的业务来回血 比如区分等级 免费付费用户之类的

- 都是玩流量的，“公益”往往都是自己用不上的资源，你白嫖他，他白嫖别人。简单几个字：倒买倒卖
  - 所以，早些时候就看到有些人吐槽“零度解说”毁资源，其实这只是愤怒的一种说辞，其实很多资源分享的人，从一开始就知道这资源分享出来不会长久，也不会刻意去想着保护资源，他有自己的目的，可能是商业性的，也可能是兴趣之余回报别人。想保护资源的往往是白嫖了，又不愿意继续分享下去的中间人，这就是人性，面对利益，都想据为己有的心态。
  - 真“公益”也有的，但往往这种极少，本身作者已经是处于社会的佼佼者了，真正能做一点自己理想中的事情了，比如linuxdo，我们看一个人怎么样，往往是这个人做了什么，从论坛创建初期，到现在为止，linuxdo始终在用金钱和责任感为大家提供着一个好的交流氛围环境，这种公益目的就不那么商业化了，主要在于作者的心态，比较随心

- b4u是逆向的，就算通过ccr用在cc也不稳定吧
- b4u是普号池啊，时boom时好的 塞进去都不知道啥时候断

- 靠爱发电啊, 我公益站流量超了都是自己掏钱的, 但实在顶不住了，一天20G流量，只好关停撤啦

- ## [Resource List to build with LLMs for 100% FREE no credit card : r/learnmachinelearning](https://www.reddit.com/r/learnmachinelearning/comments/1ihvm0c/resource_list_to_build_with_llms_for_100_free_no/)

LLM

free LLM from galadriel.com (free 4M tokens/day. This is by far THE best option and i use it myself)

free cerebras and groq -- extremely fast LLM responses but cerebras needs u to sign up on a waitlist

Gemini flash: super generous free tier (1500+ requests/day)

Monitoring

posthog and sentry for monitoring (both with generous free tiers)

Cron Jobs

Free cron jobs via ubicloud.com / github actions

Modal.com gives 30$/month for GPU usage credits

AI Training

Lightning.ai gives u GPU workspace for free

Deployment

free hosting via heroku (24 months for free from github student perks)

Digital Ocean 200$ free credits (needs cc tho)

render has some decent deployment options

Database

cockroachDB (10 GB free)

supabase for DB (500MB free)

free 5GB postgres via aiven.io

- ## [Mistral "free" LLM API is a game changer for so many developers : r/SaaS _202409](https://www.reddit.com/r/SaaS/comments/1fmxg9k/mistral_free_llm_api_is_a_game_changer_for_so/)
- free tier: It's one request per second, 500, 000 tokens per minute, and 1 billion tokens per month. Except Mistral Embed, which is two hundred billion tokens per month.
