---
title: thread-domain-email-mail
tags: [126-mail, 163-mail, email, foxmail, gmail, icloud-mail, outlook-mail, protonmail, qq-mail]
created: 2026-12-07T14:47:20.936Z
modified: 2026-12-07T14:52:14.301Z
---

#  thread-domain-email-mail

# guide
- outlook

- gmail

- stalwart
  - apple mail mac app 添加邮箱时 ~~要开全局代理~~ , 更好的方式是取消mail.domain.com的代理，直接走直连

- outlookEmail
  - attachment 默认是下载， 无法预览
  - sent/已发送 的邮件无法查看, 变通方式是在邮件正文中附带历史对话

- email-hosting
  - 域名未被滥用
  - 服务器的25端口开放， 支持设置rDNS/PTR
  - 未被拒收, 如outlook需要申请从黑名单移除ip

- Alternatives/Substitutes/Competitors/Rivals
# discuss-stars
- ## 

- ## 

- ## 

- ## 

- ## 

- ## 
# discuss-tips-usage
- ## 

- ## 

- ## 

- ## 

- ## 

- ## 
# discuss-custom-email-domain/server
- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## [netcup买的de域名适合自建邮局吗？ _202511](https://www.nodeseek.com/post-520038-1)
  - de国家级域名，是不是不容易进垃圾箱？

- 邮局看的是ip；不是品相
- 和IP有关，域名无所谓

- 自建邮局最好还是 .com, qq邮箱Gmail如果把DMARC/SPF/DKIM对齐就差不多, 但是outlook容易进垃圾桶

- dmarc, spf和dkim相关DNS记录搞好就没那么容易进垃圾箱
。DE也可以

- 用起来吖
微软自己发自己的都进垃圾桶
咱们怕啥

- ## [准备搞个邮局玩玩，用哪个域名好些？ _202508](https://www.nodeseek.com/post-419294-1)
- 越短越好

- ## [如果自己建邮局应该选啥域名呢？ _202612](https://www.nodeseek.com/post-151581-1)
- 不要自建
直接zoho 你看免费的满足需求吗

我要用多域名 买的最便宜的套餐

省事多了

email这个脱离大厂用起来难受

- 看你使用需求 发件的话
自建很多被垃圾

记得前两年有个新闻 澳大利亚一个互联网爱好者，从九几年就用自建邮局
面对现实 也不得不放弃了

- xyz top这种感觉很容易进垃圾桶，给人看着就不正规

- 自建只适合收验证码，而且偏一点的域名后缀大概率不被支持，还是大厂吧，GMAIL, OUTLOOK, ZOHO都可以，注册难度也不大

- 想搞的话还是老老实实com，而且最好还是不要自建。自建你找不到那种干净IP，也是很容易进垃圾箱的

- ## [有没有那种适合做邮箱的域名 _202501](https://www.nodeseek.com/post-253758-1)
- 个性邮箱比如 wo@bujiangwude.com

- 前几天看到 gov.re 居然是可以注册的状态, 大佬快去试试.

- .re 要欧盟居住, 你是怎么注册的
  - 我居住在德国 

- 没办法，有的人只认什么163，sina，qq
建议有点自己的特色，域名这块常见后缀的都是高价，不常见后缀还要被问，不懂的给他们解释一下就行

- 邮箱这种东西就像自己的名字一样, 就是给别人看的 

- neomail点别的都被注册了，还有一个im没注册，但是我不喜欢im，没有dnssec
我还注册了一个atomail.de和protonmail.ch对着干

- ## [主力使用域名邮箱了，真好用 _202608](https://www.nodeseek.com/post-864923-1)
  - 选择域名邮箱的原因：Gmail很好用但是谷歌账号风控+国内不可访问，outlook不易封号但是不好用（啥都垃圾箱，还遇到过丢件），qq邮箱绑定国内账号
  - cloudflare注册10年com，域名挂在fastmail当作域名邮箱，在享受fastmail邮箱服务的情况下不用担心订阅停止后邮箱收回，注册绑定了几个账号使用正常，发信谷歌和qq也正常没进垃圾箱，还有就是fastmail国内也很流畅

- 国内的邮箱也就QQ邮箱好用了，主要是很多部门都懒得适配邮箱系统，只肯适配国内邮箱，国外的根本就不适配，例如12306这种的，发票邮件都不发海外邮箱，只发国内，而国内最主流最普遍而且也没广告的邮箱就是QQ邮箱。
  - 海外的话Gmail好的很，但是国内收件困难，
  - Fastmail主要是海内外都收发方便，但是域名邮箱这东西国内不是主流，所以FM即使托管了域名邮箱，也只能适用于海外网站了。而且FM可以把Gmail也托管了，这下不需要用Gmail客户端，收发件也很方便。

- 域名邮箱其实就2点麻烦，
1是必须记得续费，不过这种都会有邮件提醒，很难忘记/忽视
2是担心部分邮箱系统不适配域名邮箱，例如国内的邮箱系统，还有极少数海外的邮箱系统
但是其他的方面，域名邮箱就非常好用了：
每个服务都可以部署不同的域名前缀，例如nodeseek@域名，tg@域名，gmail@域名（这种我拿来做辅助安全邮箱），zabank@域名，hsbc@域名……这样根本不担心单个前缀泄露影响邮箱安全，而且也方便分辨到底是哪个垃圾网站泄露了我的个人信息。

- 自建不用担心封号

- fastmail 第一次听说这个
  - 也算是比较出名的邮箱，除了数据不在欧洲，没有加密，其它使用体验挺不错
- fastmail有迁移，再改下mx完事
- 有点贵，一个月得 5 刀
- fastmail价格贵，都用cloudflare了，为什么不用他的邮件转发功能，发邮件搭配resend, 全免费

- 个人用zoho就挺稳。
- zoho 不香吗？ 免费 5个账号 还有别名，收费的话也有 1 刀一个月

- 继续白嫖serv00

- 我用的阿里和腾讯的免费的域名邮箱，也没啥不便

- 你把gmail加到outlook客户端就可以正常国内访问了

- 外区icloud+送的域名邮箱也挺好用啊，没被识别为垃圾邮件过。

- 为什么 注册域名 不能免费提供邮箱服务呢 增加客户粘性

- 我一直在用 spacemail.com 的域名服务，用了大概2年了，一年5、60RMB。当时活动的时候，72RMB订阅2年。平常用起来也没问题，就是spacemail官方的App有点简陋，所以一直用的三方app

- 域名邮箱最大的问题是，过了几年你不一定还喜欢这个域名。 普通邮箱换个前缀，跟域名邮箱换整个域名，成本还是不一样的

- 用cf的域名邮箱中转不行吗？
# discuss-email-hosting
- ## 

- ## 

- ## 

- ## 

- ## 

- ## [问下各位关于25端口的问题 _202610](https://www.nodeseek.com/post-966645-1)
是不是一般25端口入站vps都是放开的，不会特意屏蔽

但是出站的要求明显更严格

但是25端口出站+rdns组合只有少数vps服务商才会提供
比如我所知的dartnode

- 绿云全开，但有部分在黑名单列表里。

- 绿云开 25 出站这点确实少见，不过 IP 段在黑名单里等于白开。想自己发信的话建议先用 mxtoolbox 查一下 IP 段的信誉，很多商家的段早被 Spamhaus 列过。真要稳，发信走 SES 或 Resend 的中继，VPS 只收信，比养 IP 省事得多

- ## [[闲聊]现在都有哪家廉价的VPS服务商支持自建邮箱？ _202607](https://www.nodeseek.com/post-839395-1)
cloudnium（可发，不能收）
DediRock
cc
RN
CCS
delux
netcup

- cloudnium啊~3块多一个月~
出站 25，是通的
入站 25，不通
❓ 实测都能收

- 25端口开的就行，没rdns进垃圾箱的概率会高一些

- ## [有佬知道dedirock支持rDNS _202604](https://www.nodeseek.com/post-687338-1)
- 支持，但是面板配置不会生效，工单申请

- ## 💡 [DediRock RDNS 要多久啊 _202604](https://www.nodeseek.com/post-703882-1)
  - 有没有兄弟工单申请了，DediRock 的 RDNS，要多久啊
  - 通过了
  - 他们家不需要理由，我工单写的： `请帮我修改xx.xx.xx.xx的rDNS指向，xx.xx.xx.xx to mail.aaa.com` ，你的域名首先要正向解析过去，然后他才会给你添加反向解析。

- 我看了下似乎可以直接添加？
  - 可以加，但是不生效，要工单加才行。

- 好奇问一问如果做邮件服务器的话，使用mail.xx.xx作为发信域名，是不是也要用mail.xx.xx来做rdns呀？
  - 是的，至少我用的是iRedMail，是需要rDNS mail. 域名的

- ## [杜甫都开25端口吗 _202512](https://www.nodeseek.com/post-533971-1)
- 有些商家不给开，有些要发工单开

- ccs的25端口和rdns都是支持的，不过后者要发工单申请

- 怕碰见滥用，滥用会导致单个IP或者整个asn会被拉黑名单，要交钱才给删黑名单，应该是怕这个
据说4000多人民币

- ## [折腾了一晚上自建邮局，最后还是选择托管 _202602](https://www.nodeseek.com/post-608741-1)
  - 整了一晚上Stalwart，搭在RN上，mailtest 9.1分，实际只有QQ邮箱能收，gmail进垃圾箱，outlook根本就是拒收，最后还是甲骨文托管邮局了。

- 进垃圾箱其实跟用什么邮局无关
  - 配置正确是基本条件，IP，域名信誉，邮件内容都有影响

- stalwart为了秀肌肉，实际根本不是给人用的东西。
见过最烂的文档没有之一。
如果你有机会，可以试试Mox，配置简单，且遵循RFC标准，目前拿所有支持的测试都是10分。

普通的邮件交流目前投递Gmail和Outlook都没进垃圾箱

- 甲骨文做邮局好弄吗
  - 免费龟龟里面的，每天200封，每分钟限速10封，够用。

- 之前用阿里企业邮箱，满分，不进垃圾邮件

- 哈哈太真实了，自建邮局就是这样，技术上能跑通但实际送达率是玄学。大厂对小IP的信誉度要求太苛刻了，花时间养IP还不如直接托管省心。

- 已经在mox禁用ipv6了。

我第一次发信测试qq、outlook 进垃圾箱了，查看发信ip、mox的dmarc列表，才知道用了ipv6，spf校验没过~

- 建议还是把v6发信关闭吧 只有坏处没有好处

- 企业邮箱服务是要多点部署，防止单点故障，stalwart支持分布式部署，承载百万甚至千万级别的发件量

stalwart是企业邮箱方案，个人使用确实过于复杂，也不必全部否定

- ## [使用 Stalwart 自托管邮局服务 | Dejavu's Blog _202601](https://blog.dejavu.moe/posts/hosting-mail-and-collaboration-server-with-stalwart/)
- Rust 编写的高性能邮件与协作服务器，兼顾了极致的运行效率与从个人到企业级的扩展灵活性。
- 空闲状态下 RAM 占用约 100MB，是资源受限系统的理想选择。
- 并发处理：系统默认设置为全协议共 8192 个连接，更高并发场景下，也支持多节点负载均衡部署。

- 选择 25 端口开放、支持 rDNS 解析 的云服务提供商，这是自托管邮件服务器的基本门槛。
  - Netcup 全系产品原生开放 25 端口，无需提交工单申请。若是新购买的 G12 代产品，只需登录 SCP 控制台手动删除默认的防火墙策略即可。
  - 在 Netcup 客户面板，设置 rDNS 记录

- 本文以 mail.via.moe 作为测试邮件域名，我们将获得类似 helo@mail.via.moe 的邮箱。
- 在设置服务器的 rDNS 解析之前，先完成域名到服务器 IP 的解析。
  - 请勿开启任何 CDN 来代理此流量，DNS 记录全球同步需要一些时间，趁着这段解析空档，我们继续下一步。

- Stalwart 遵循「安全即默认」原则，系统内部已集成了针对暴力破解、账户枚举、漏洞扫描及 SYN 泛洪攻击的防护机制。
- 我们将采用官方推荐的 二进制安装 方式（而非 Docker）。通过官方提供的 Shell 脚本，可以快速完成部署。后续升级只需手动替换单个二进制可执行文件，维护压力极小。

- 在 Cloudflare 控制台 新建一个用户 API 令牌，这将用于 acme.sh 用于 DNS 验证

- 官方文档逻辑混乱，Web Admin 控制台操作反直觉、用户交互体验差、维护和更新困难，我认为它远未达到生产级别的可用水平。

- 👥 

- 现在用的是cloudflare提供的域名邮箱，后面接的是自己的微软邮箱，体验上不错，对外展示是自己的域名，后台可以随意切换实际收信邮箱
  - 不能发信，只能收信

- ## 🌰 [邮件服务器系列教程 - 香菇肥牛的博客 _2025](https://qing.su/mailservers)
  - [Stalwart Mail 邮件服务器的单服务器部署 - 香菇肥牛的博客 _202501](https://qing.su/article/stalwart-mail-single-server-nginx.html)

- ## [关于自建邮箱 - LINUX DO _202501](https://linux.do/t/topic/378090/2)
- 自建容易但是收发信极容易被拉黑的，因为你的域名和 ip 之间只有 mx 解析没有反解。建议还是用第三方吧，量不大的话腾讯企微就可以了

- 个人搭建的话，如果不是很熟悉自建邮箱，比较推荐 mailinabox.email, 这是一个成熟的一体化套件，所有东西都给你装好安排好了，包括备份、文件储存、日历、DNS，等等，很适合新手。

如果想要体验新的功能，这里必须得推荐用 Rust 写的 Stalwart mail, 可以进行极其精细的自定义，而且超级轻量，速度还快。Stalwart 应该是去年以来国外最火的自建邮箱解决方案了。我现在也已经从 mailinabox 搬到 stalwart 了。不过这个东西配置的时候坑特别多，不建议新手用。

普遍意义上的域名邮箱主要有三个部分，1 是 MTA （可以理解为 SMTP 服务器），2 是 MUA （可以理解为 IMAP/POP3 服务器），3 是客户端软件（比如基于本地的 Thunderbird, EM Client, Foxmail，基于网页的 Roundcube, Snappy, SquirrelMail 等等）。

技术层面，除了一些商用闭源软件外，市面上用得多的 MTA 主要是 Postfix 和 Exim, (Mailinabox, Poste, iRedMail 等等用的都是 Postfix)，这是二十多年前 C 语言写的程序，现在还是主流。最近几年发展起来的比较新的 MTA 有用 Java 写的 Apache James 和用 Rust 写的 Stalwart.

市面上用得最多的 MUA 是 Dovecot, 和 Postfix 一样，这也是二十多年前 C 语言写的程序，现在依旧是主流。最近几年发展起来的比较新的 MTA 有用 Java 写的 Apache James 和用 Rust 写的 Stalwart.

客户端软件就有很多了，用得最多的开源网页邮件客户端还得是 Roundcube, 用 PHP 写的。个人更推荐的是轻量的 Snappymail 或者功能更丰富的 SOGo.

- Serv00 个性邮局打造过程（调试详细步骤）
lark
自建 找开放 25 端口的小鸡
买别人的服务 比如 mxroute

- ## [【分享】Mailu&Poste.io自建邮局的比较及避坑指南 _202503](https://www.nodeseek.com/post-296754-1)
  - 为了充分利用闲置的Vps，用Mailu和Poste.io分别自建了一次邮局，其中也踩了一些坑，特分享一下。
  - 推荐支持设置rDNS（一般是找提供主机或VPS的厂商设置，部分厂商在控制台也可以自行设置）
  - 顶级域名（TLD）推荐使用 .com、.net或各国缩写的后缀，不容易被列入不可信的TLD名单中，此项主要影响发出邮件后产生的垃圾邮件评分
- 推荐使用Cloudflare等比较大型的DNS解析商配置，会比较清楚，Cloudflare还提供了针对Email配置的DMARC Management，帮助你检查DNS的配置情况。
- Mailu和Poste.io的比较
Mailu是开源全免费的，Poste.io也是免费使用但部分功能需要专业版解锁
Mailu支持自动根据Let's Encrypt证书生成TLSA记录，Poste.io需要自行生成，当然TLSA生效的前提是域名需要支持DNSSEC
两家都支持反病毒和反垃圾邮件的功能，其中反垃圾邮件Mailu支持对收、发的邮件都进行扫描，Poste.io对发的邮件进行扫描是专业版服务，如果你的邮箱不止你一人使用，想避免被滥用发送垃圾邮件可能需要关注
Mailu支持用户直接注册，Poste.io的免费版本不支持，只能帮助创建用户，用户登录后自行修改密码
两家都支持管理后台，Poste.io的管理后台颜值更加高一些
- 一些坑点
在配置DNS的MX记录的时候，name可以使用@代表你的域名，一些比较正常的解析商如果你输入yourdomain.com在name里也没问题，但一些比较蠢的DNS解析商会帮你解析为 yourdomain.com.yourdomain.com，导致一直解析不对
如果用Cloudflare做解析，记得与Mail相关的解析记录都不能开代理，包括Mail对应的那条A记录、CNAME记录等
部分域名解析商的DNSSEC是收费服务，免费版本无法开启
如果使用的主机或者VPS内存比较少，可以开一下Swap，也是可以跑起来的
完成后记得用mail-tester之类的工具测试一下发送邮件的得分，如果一切正常应该会得到如下结果

- 补充下：我是用的netcup1o鸡部署的，域名也是用的de的域名，都是没问题的（之前用过top的，会被扣分）
我自己最后留的是poste.io，主要原因是2个，一个是我一台机器先后部署的不高兴动了，二是poste.io的后台管理端颜值确实高点

- 还有一条重要提醒：1个月以内的新域名不能用来发信，不然直接黑名单。

- 有什么其他便宜稳定主机推荐自建邮局吗？
  - 主要是需要放开25端口，有放开的一般都可以的，查了下RN、OVH之类的都行
  - 常见的有nc、rn、cc这些吧
- 哪个更适合低配置vps
  - 2个占用都不高的，不开扫病毒就行，我的netcup1o鸡内存占用60%，swap用了300m，cpu更是只有个位数占用

- 最好把邮局和网站分开，因为你网站可以套个CF开小黄云保护源站，但是邮局开不了小黄云，这样会暴露源站ip
  - 我现在就是网站之类的web服务一台VPS，邮局专门弄了netcup的1o鸡，解析的时候在一个主域名下分开

- 前几天我也在1o上部署了poste.io，用的是nginxproxymanager做的反向代理，需要把.well-known同时挂载给poste.io容器才行，不然smtp这些端口申请不到证书。
虽然写在博客里了，但是还是贴一下配置吧，需要使用docker volume create well-known先创建卷。

- 测试了下，当https都由nginx反代提供的情况下，poste使用nginx的反代很方便，mailu非常麻烦，webmail那边总是502。

- ## [分享一个，和论坛邮箱类似功能的，来自simplelogin，我也是最近学习到的 _202607](https://www.nodeseek.com/post-805996-1)
  - 能注册，能push，但是只能10个别名
  - Proton 家族背书： 2022 年被大名鼎鼎的隐私邮箱巨头 Proton 收购了。现在和 Proton 体系深度整合，稳定性有绝对保障，不用担心小厂跑路。
  - 100% 开源 + 支持自建 (Self-host)： 它的代码完全开源
  - 支持自定义域名 (Custom Domains)： 这是高级版最香的功能。你可以绑定自己的域名，开启泛解析（Catch-all），配合它的目录（Directory）功能，实现无限后缀别名。
  - 支持 PGP 加密： 极客福音。它可以把收到的邮件用你的 PGP 公钥加密后再转发，这样即使是你的主邮箱提供商也看不到邮件的具体内容。

- 论坛有个佬自建了simplelogin，很多人交易都用的 https://app.yuanyou.de/auth/login
  - 我试过了 他是把创建的别名邮箱收到的邮件转发到你的注册邮箱里 逻辑跟seek.li不一样

- ## 🌰🌰 [教程：使用 mailu 搭建LINUX DO Mail同款域名邮箱服务器 - LINUX DO _202502](https://linux.do/t/topic/453502)
  - Mailu.io 是著名的基于 Docker 的邮件服务器管理系统，它的前身是著名的 Poste.io 系统。与 Poste 相比，Mailu 的功能更加丰富，在服务器集群部署的环境中也有较好的可拓展性，但资源占用较高，且部署起来没有 Poste 那么直观。相对来说，Poste 更适合小团队，而 Mailu 可以用于较大规模的团队和社区的部署。
- 本篇教程总共包括下面的几个部分
搭建开始前的准备
域名 DNS 的设置（第一部分）
Reverse DNS 的设置
生成 Mailu 服务器配置文件
安装 Mailu
域名 DNS 的设置（第二部分）
添加用户与其他域名
测试邮件收发
配置 MTA-STS (可选)
设置 SMTP Relay (可选)

- 用下面的命令判断 25 端口是否被阻断。
  - 如果收到类似 220 smtp.mail.yahoo.com ESMTP ready 的回复，说明 25 端口正常，可以发信。
  - 如果超时，且防火墙没有禁止 25 端口，则说明 25 端口被阻断。 示例信息 telnet: Unable to connect to remote host: No route to host
- 如果您使用第三方 SMTP 中继服务来进行发信（比如 Linux.do 使用了 MXRoute 作为中继），那么 25 端口的开放就不是必须的。

```sh

telnet smtp.aol.com 25
```

- 给服务器设置一个单独的子域名，作为邮箱服务器的服务器名，这里将假设为 mx.linux.do.
- 如果您使用 Cloudflare 作为您的 DNS 服务器，请关闭上述 A 记录的 CF Proxy 功能（把解析记录边上的小云朵关掉），否则会导致收不到邮件。

- Reverse DNS (rDNS) 是邮件服务器必不可少的配置。
- Reverse DNS (rDNS) 的作用是将 IP 地址指定为一个子域名。如果您的发信 IP 地址没有设置 rDNS，发送的邮件将会被很多邮件服务器拒收。
  - rDNS 需要在您的服务器的主机商处设置。几乎所有的国外主机商都提供了自助设置 rDNS 的服务，您需要在您的服务器后台设置，一般会出现在 "Network" 或者 "IP Address" 等地方。如果您找不到相关的设置，请发工单给主机商，他们会帮你设置好或者告诉你在哪里可以自助设置。
  - 当然，如果您使用第三方 SMTP 中继服务作为发信节点，那么就不需要给你自己的服务器设置 rDNS 了。

- 之前，我们已经设置好了邮件服务器需要的大部分 DNS，包括 MX, SPF, DMARC 等。搭建好邮件服务器之后，我们还需要根据系统生成的 DKIM 密钥来配置 DKIM 记录。
  - 进入服务器后台 https://mx.linux.do/ , 点击左侧 Mail Domains，可以看到如下图的域名管理界面。
  - 生成 DKIM key 记录。您需要添加这条 TXT 记录进您的域名的 DNS，用来 DKIM 签名。注意不要把 DKIM 的内容复制错了，如果复制粘贴出错了，会导致 DKIM 验证失败，导致发送的邮件被拒收。
如果您需要支持各种客户端的自动配置，也可以按照页面的提示设置好 SRV 记录（不必须）。
如果您的域名支持 DNSSEC, 那么也可以按照页面提示设置 TLSA 记录（不必须）

- 全部设置完毕后，我们来添加用户。也可以添加其他的域名。
  - 进入域名管理界面。在 Manage 模块中找到 User, 可以新建邮箱用户

- Mailu.io 支持配置 MTA-STS. 启用 MTA-STS 可以硬性要求发件方往你的邮件服务器发送邮件时使用 TLS 安全链接，这样可以在一定程度上提升邮箱的安全性，防止中间人攻击。

- 
- 

- ## 🌰 [自建邮局 | Poste.io邮箱服务搭建教程 _202308](https://www.nodeseek.com/post-20417-1)
- [Poste.io邮箱服务器搭建教程 _202410](https://www.nodeseek.com/post-169958-1)
  - 无ptr/rdns

- [【教程】使用Docker快速搭建邮件服务器 _202501](https://www.nodeseek.com/post-253926-1)

- ## [想自建邮件 有哪家服务商能帮助配ptr吗 _202606](https://www.nodeseek.com/post-767798-1)
- ccs独立服务器，日本樱花，德国netcup这三家能做ptr

- aws ec2 可以prt

- ## [迷上了自建邮局，请问服务器选哪个好？ _202609](https://www.nodeseek.com/post-919365-1)
  - 要求开25端口
- DediRock(CCS系) 或者 NetCup 或者 正价瓦工 或者 EuGameHost的 UK

- 自建推荐加1或2个备用邮局服务器 这样主mx炸了也不会丢件

- 我用的cloud mail，直接CF works+resend，收发信都没问题
  - 没办法imap smtp

- cloudnium的服务器默认开25端口而且控制台就能设置反向dns，我搭了3个stalwart

- RN的都可以开25端口，支持工单改PTR解析
你觉得哪款便宜配置够就用哪款

- ## [最近已经把邮箱全迁到自建邮箱了 _202406](https://www.nodeseek.com/post-125892-1)
- 第一是，总会在后期想换更好的域名，就会变更邮箱，巨麻烦。
第二是，有时候你从未想过出售或者放弃，但是人就是很奇怪，想把这个域名扔掉，但是你发现很多地方绑定的这个邮箱，你会记不住，最后发现登录不上去某个站，损失惨重。
第三是，域名邮箱和专业的邮箱服务、功能、各方面差距实在是太大了，折腾来折腾去，我最后还不如用专业的邮箱服务。
所以最后又全都折腾回去了，现在我的域名邮箱仅仅用来收些特殊的邮件。

- 去年我和你做了一样的事，把所有邮箱全部变成自建，然鹅，上个月把所有域名邮箱全部改回了outlook。。。。这给我累的。

- 域名邮箱我都用来注册各种盗版网站

- rn, ccs, naranja都不限制（我印象）

- 對公用域名郵箱，對私用 outlook or Gmail

- qq上面最多能添加3个邮箱
# discuss-gmail
- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## [我的Google邮箱有点多，辅助邮箱填相同有影响吗 _202501](https://www.nodeseek.com/post-246558-1)
  - Google邮箱添加辅助邮箱，能不能都填一个，或者两三个邮箱填相同的，有没有影响啊？

- 我五六十个gmail 大部分填一样的 没啥大问题 不过最好还是做下区别

- 我outlook也害怕填相同的出问题，所以都填了不同的，不过可能只是自我安慰，毕竟经常用同一个IP和浏览器登录，就看微软啥时候心情不好开杀了

- 几十个邮箱 辅助邮箱都填的qq邮箱 最近QQ邮箱老给我弹xxx谷歌邮箱两年没登录让我登录 我现在用的也不是之前的设备和IP了 搞得之前的一堆账号也很难登上去

- Outlook 可以添加邮箱别名。我是一个 GMail 对应一个别名。除非两家的数据串到一起，否则应该很难查出来吧。

- ## 💡 [How to ACTUALLY mark all of your emails as read in your inbox (2025) : r/GMail _202507](https://www.reddit.com/r/GMail/comments/1m78zti/how_to_actually_mark_all_of_your_emails_as_read/)
- I went down this rabbit hole and could not for the life of me figure out how to mark all my emails as read. I'm sure you guys have followed the most commons steps:

1. Go to your google inbox

2. is:unread in the search bar to populate all of the unread emails

3. hit the check mark in the top left above the first email and a message "select all conversations that match this etc" will pop up

BUT wait - it doesn't pop up, no matter how long you wait.

4. This is the secret, key step. In the top right of your inbox, you will see your email sorted by "Most Relevant". You can only mark all of your emails as unread if the emails are sorted by "Most Recent".

Once you make this switch and follow the above steps, it WILL work. 

- This method works in the iOS app:

To mark all emails as read in the Gmail app, open your inbox, tap and hold the first unread email to select it, then tap the "Select all" checkbox that appears at the top to select visible messages, and finally tap the open envelope icon (Mark as Read) at the top right. For a very large number of emails, you might need to scroll and tap "Select all" multiple times, or use the desktop version for easier bulk actions, as the mobile app handles them in batches.

- iOS only allows me to select 30 emails when I have several thousand

- ## [求gmail邮箱账户的购买渠道 - LINUX DO _202609](https://linux.do/t/topic/2857425)
  - 最近公司想买一批 gpt 账号，找好了代充但是要我们自备邮箱，听说 gmail 耐用一些，想问问佬友们哪里可以买得到靠谱的 gmail 邮箱账户？自己创还要养有点麻烦，暂时不考虑
- 代充是怎么个代法？
  - 给session

- 不要买新号 现在老号很多存量的 直接买老号 我说的就是老号的价格 10 块到 20 块左右

老号它的风控没那么严 不用验证手机号了

- 可以开通 google workspace，一个账号可以生成 30 个邮箱地址。收费版比较稳定。

- mail.com 只有注册比较吃 ip（更建议直接买邮箱然后换密码） 其他的风控什么的都还好 并且 mail.com 自动化更容易
  - proton 的话也挺稳的 但是 proton 接码自动化没做好的话容易导致邮箱被封 邮箱风控相对高一点
  - 我目前卖的成品号量大的也都是走 mail.com 的

- 买的 gmail, 买后不要立刻修改密码 只修改 2fa, 并绑定手机和辅助邮箱，过一周后修改密码 基本不会出现 2 验，或者也有些邮箱申请的时候就没绑定手机，二验也只是输入辅助邮箱名称 不影响 我年前买的 当时 2-8 块左右 有学生认证的贵一些 现在倒无所谓了 我看还有 10 块一下的 不过我没买过 不知道质量怎么样

- 之前也买过 10 来个，都正常，然后突然有一天开始陆陆续续挂了 4 个，其中三个在同一天挂，IP 与其他存活至今的完全一致，有关指纹也正常，全都是曾经有过异地设备并已经剔除和挂失的即有关绑定全部换新并且还闲得没事去油管搜索播放过 

- ## [gmail邮箱购买经验求指导建议 _202607](https://www.nodeseek.com/post-808947-1)
  - 昨天买了一个 Gmail 邮箱，然后上去一顿操作，然后被封了。上去我就改了密码，然后修改了辅助邮箱，添加了 RFA 验证。这一顿操作猛如虎，然后直接挂了。

- 新号改了环境上去不要改敏感信息 一周后再改

- 重要警告（必读）
禁止立刻修改密码！ 登录后请勿立即更改密码，否则极易触发风控导致封号。因登录后立刻改密导致的封号，不提供任何售后！

请勿频繁切换登录！ 不要频繁登入登出，建议在固定设备上保持登录。

养号期（7-30天）： 建议始终使用固定且纯净的IP（推荐美国IP）登录使用，稳定使用 7-30 天后再进行修改密码、绑定手机等敏感操作。

- 购买后先不要着急改这些信息，先去设备里面看，如果设备里面显示有三星手机登录的痕迹，很遗憾，百分之99这个号是号商使用模拟器接码注册的，哪怕你绑定自己的手机，后续风控了也要求验证原始手机，号直接废了，需要等几个月有概率让你重新绑定手机。

- ## Proton ["Account is no longer available due to inactivity" : r/ProtonMail _202411](https://www.reddit.com/r/ProtonMail/comments/1gl35ek/account_is_no_longer_available_due_to_inactivity/)

- [Inactive accounts | Proton  ](https://proton.me/support/inactive-accounts)
  - If you’re on a Proton Free plan, your account must stay active to avoid deletion. To keep your account active, sign in to Proton and use one of our services at least once a year.

- ["Account is no longer available due to inactivity" even though I opened my account before this policy change took place : r/ProtonMail _202411](https://www.reddit.com/r/ProtonMail/comments/1gtefcg/account_is_no_longer_available_due_to_inactivity/)
- Multiple people complaining about their emails gets deleted 2 years before April 9, 2026 is the problem.

- I had the same thing happen. I created another account, and used it to contact them about the original account, providing the details. After a few back and forth emails they restored the original account.

- ## [How can i use more than 10 gmail at a browser? : r/GMail _202512](https://www.reddit.com/r/GMail/comments/1pd5niu/how_can_i_use_more_than_10_gmail_at_a_browser/)
- With chrome, you can set up different profiles - one for each google account. I often have 5 or 6 chrome sessions open with each logged into a different account. I flip to the chrome session of interest to do something, and then flip to another.

- [Maximum Number of Accounts : r/google _202502](https://www.reddit.com/r/google/comments/1izo9mi/maximum_number_of_accounts/)
  - Is there any way to add more than 10 accounts to a single Google profile? I work for an agency and have 15 clients but can only have 10 accounts on my profile at a time.
- Setup profiles in your browser for each client to help prevent data leakage.
  - I have a dozen or so Google accounts, so far, each with their own Chrome browser profile. I also have each one remember the tabs I had open on them, and set to send my main email notifications if the account is at risk of deletion due to inactivity. Also have 2FA on each.

- ## [How many gmails can be opened under one number? - Google Account Community _202502](https://support.google.com/accounts/thread/324205080/how-many-gmails-can-be-opened-under-one-number?hl=en)
- You can create up to four Gmail accounts using the same phone number for verification. Opening a second Gmail account for work purposes is both possible and safe. Having multiple Gmail accounts is common and can help separate personal and professional communications.
  - While Google allows you to create as many Gmail accounts as you want, the limit of four accounts per phone number is a security measure to prevent spam and abuse. If you need more than four accounts, you'll need to use a different phone number for verification. Using multiple Gmail accounts is safe as long as you follow good security practices like using strong, unique passwords for each account. Having a separate work account can actually improve your overall email security and organization.

- ## 💡 [How many Google email accounts can I have? : r/GMail _202601](https://www.reddit.com/r/GMail/comments/1qc58lb/how_many_google_email_accounts_can_i_have/)
- You can use multiple addresses with a single account using plus addresses. If you have joesmith@gmail.com, you can give addresses to multiple sites as joesmith+site1@gmail.com, joesmith+site2@gmail.com, etc.
  - The last time I checked, Google didn't have any hard limit on the number of accounts you have, but it does seem to have a hard limit of how many accounts you can set up with a given phone number. That limit is 4.
- There is no limit off Google accounts but if you use it for free storage then Google can disabled your account but if you do not use to store photos on the account there can not be anything wrong. i have 13 Google accounts and have on 2 accounts Google One paid. but beware doent use your free account for "Free" storage because Google then will disabled your.

# discuss-outlook
- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 🆚 Option 1: Built-in "Outlook邮箱授权" (Automated Email + Password → OAuth Token)
  - Option 2: Built-in Manual OAuth2 Helper ("🔑 授权并保存 Outlook 账号")
- Option 1 (extract_graph_refresh_token) sends automated HTTP POSTs with your password from your VPS (requests. Session spoofing a Chrome/130.0.0.0 User-Agent) directly to login.live.com. Doing this for 25 accounts from a datacenter IP is risky
  - Option 1 requires saving your real Outlook passwords in the VPS database so the server can log in on your behalf.
- Option 2 lets you sign in through Microsoft’s real login page in your own browser (supporting 2FA, passkeys, and CAPTCHAs normally). Your VPS only talks to Microsoft’s official /oauth2/v2.0/token API using the authorization code.
  - Option 2 uses standard OAuth 2.0 Authorization Code exchange (code → refresh_token), which does not depend on scraping HTML.
  - If a token ever expires or gets revoked later, the app has a built-in "重新授权" flow

- Does option 2 use the built-in thunderbird id? is using my own azure id safer than using the built-in thunderbird OAUTH_CLIENT_ID  9e5f94bc-e8a4-4e73-b8be-63364c29d753 ? registering azure app seems not free.  
  - Yes, by default.

- If you choose Option 2, do you need to register Azure or pay anything?
  - No
  - Even if you choose to register your own Azure app later, Microsoft Entra ID App Registrations and Microsoft Graph Mail. Read / IMAP OAuth usage are free ($0)—there are no API fees or subscription charges for reading emails.

- 🤔 Why people think Azure is paid / why README.md mentions E3/E5 ?
  - Microsoft requires a Microsoft Entra ID tenant to register an app (bare personal @outlook.com accounts can no longer register apps without a directory). 
  - Creating a brand-new Azure/Entra tenant via Azure Free signup usually requires a credit card for identity verification (you won’t be charged if you don't create paid Azure cloud resources, and the Entra ID Free tenant + app registrations keep working even after the 30-day Azure trial expires). 
  - If you don’t have a credit card or an existing Entra tenant, you can’t easily create one—which is why the project includes the default Client ID.

- Is your own Azure App ID safer than Thunderbird’s ID?
  - Same IP/behavior rules apply — Microsoft bans/locks accounts based on login behavior, datacenter IP abuse, and polling bursts, not because Thunderbird’s ID was used.

- ## 💡 [Microsoft OAuth Authentication and Thunderbird in 2026 | Thunderbird Help _202607](https://support.mozilla.org/en-US/kb/microsoft-oauth-authentication-and-thunderbird-202)
  - Prior to Thunderbird 153, the Microsoft OAuth dialogues are presented in a tab inside Thunderbird. Versions 153 and higher display the Microsoft OAuth dialogues externally in your system’s default web browser (Firefox, Chrome, etc.) instead.
- 9e5f94bc-e8a4-4e73-b8be-63364c29d753 is the Microsoft Entra (Azure AD) Client / Application ID for Mozilla Thunderbird used for OAuth 2.0 authentication with Microsoft 365 / Exchange Online accounts.

- ## [【求助】微软outlook的oauth授权必须要有Azure账号，而且要验证信用卡吗？ _202605](https://www.nodeseek.com/post-711822-1)
  - 我只是为了授权我自己的应用管理outlook账号，有没有办法跳过信用卡验证的，海鲜市场买好像都是几十块钱一个账号。听说教育邮箱学生验证好像不需要验证信用卡，不知道是不是真的？
- 记得从两年前开始微软oauth的app registration就要求得有azure订阅了吧。azure学生也不一定有这个应用注册的权限，要看学校管理员开没开。

一种方法是用信用卡注册azure，有订阅后会自动给你生成个ad目录；另一种方法找个烂大街edu邮箱申请azure学生(需用个人outlook邮箱)，即使无资格也会给你个ad目录。此外可以找别人注册个oauth app只给你用(风险较高)

为什么一定要ad目录？因为oauth app是挂到ad下的。

- ## [使用微软的 OAuth2 要注册 Azure 吗？ - V2EX _202612](https://www.v2ex.com/t/1261995)
  - 想用微软的 OAuth2，但是发现好像要注册 Azure 账户才能用？还是我操作方式不对？
- 我还没注册过 Azure 呢，好像还要绑信用卡和手机号，国内的能用吗
  - 免费的，有微软账号就行。买服务才需要绑定信用卡，不买东西就不需要。即使绑定卡，国内银行发行的 visa 和万事达都可以。

- [网站集成微软账户一键登录(支持Windows Hello 面容、指纹等)-微软Azure的Oauth2.0的集成 - TechMoeTiger - 博客园 _202512](https://www.cnblogs.com/sunyl/p/19377070)

- ## [今天2026-09-14，证实前段时间免费的E3-开发者账号，OneDrive，我的3个号已经全部坠机！ _202609](https://www.nodeseek.com/post-928190-1)
- 今天看了一眼e3，已经限制为10g，子号开着都没用过

- 一个e5被限10g 两个e3 dev一残一废 还好有e3 sy

- ## [outlook邮箱注册分享 - LINUX DO _202604](https://linux.do/t/topic/1996756)
  - 纯手工注册，仅仅测试玩玩，
  - 环境：win11、outlook客户端、日本节点
  - 一口气连续注册好几个都成功了，信息都随机填写，关注下机器人验证那边，步骤如下：
  - 纯手工注册，一般可以连续成功8个左右，出现异常，就换个节点

- 谢谢佬友分享！之前用网页端注册无论怎么换节点、用指纹浏览器、开无痕模式都经常被机器人验证卡住，改用outlook客户端注册之后非常丝滑，不换节点也可以连续注册多个邮箱。
  - 再补充一点踩坑经历：clash网络设置使用系统代理时，outlook客户端注册弹窗会报错0x80190001。需要把clash网络设置改成虚拟网卡模式（TUN模式），代理模式改成全局。

- com注册简单，主要想注册几个别的国家后缀的，一直没成功
  - 注册outlook时账户信息的国家填你要注册的邮箱后缀的国家，然后在outlook设置里添加邮箱别名，就可以选择国家后缀的邮箱。
  - 比如你想注册@outlook.sg后缀的邮箱，那么注册outlook时国家选新加坡。注册完成后，打开以下页面添加邮箱别名，后缀可以选择outlook.sg。https://account.live.com/names/manage

- 嗯嗯，一个节点过段时间也可以注册多个，反正邮箱肯定够用的；另外cloudmail+indevs.in域名邮箱也可以注册好多账号

- [outlook为什么注册门槛这么低？ - LINUX DO _202603](https://linux.do/t/topic/1761522/15)
  - 因为微软强制win11 oobe注册这个，想想如果打开新买的电脑然后注册不上进不了系统

- [现在outlook.hotmail注册对于我来说真的太难了。那个人机验证按麻了都不行 - LINUX DO _202604](https://linux.do/t/topic/2081470/2)
- 下载APP啊，用app注册，最慢3分钟都能注册一个出来了

- 别折腾了 几分钱一个的东西 甚至还能用支付宝红包，直接买你会快乐很多
- 3分钱一个的东西这么自己干什么呢，随便到处买的呀
- 以前是三分，但是后来大家都用这个来注册oai以后，涨价了好多倍了 

- 别走代理，用指纹浏览器，每个窗口只注册一个号，从来没弹过人机验证
# discuss-email-vendors
- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## [E5没了，有什么邮局推荐吗？ _202612](https://www.nodeseek.com/post-1102161-1)
outlook的邮局真是方便。带着自己域名直接catch-all。
E5现在没了，有什么好用的邮局，最好还能是微软大善人这种白嫖的（）用量实在太少了……
outlook用习惯了要迁移还挺舍不得。正价微软是没财力支持了……

- dedirock/netcup/ovh都还可以的

- NameCrane 终生 25域名
MailBig 终生 无限域名（容量小）
SMTPDog之类的就好多选择

- 20刀三年的NameCrane

- ## 👀 [NameCrane不让用了，感觉对客户真不友好，有啥其他的替代 _202511](https://www.nodeseek.com/post-497091-1)
  - 昨天心血来潮，看着坛友发的测评想买NameCrane，有个BuyVm账号，默认在NameCrane能登上，然后下了两次说欺诈不让下单，说信息问题，信息都是真的，下单页面有个使用新信息换了个邮箱和使用了当前IP地址的地址（看了攻略，之前用的是信用卡账单地址），然后用了，能下单，结果第二天号被封了 
  - BuyVM用的挺稳定的想着NameCrane也可以打算长期用了，下单的都是3年付的虚拟主机
  - 用国内visa卡付的，不是pp

- 有tg群的，有tg客服可以问问

- 用alipay支付就可以跳过欺诈，
用PayPal支付会审查IP地址和填的信息地址是否一个位置

- 这家要有个经验，用支付宝付款而不是pp, pp支付就是要风控
- 其实可以挂个梯子，换个地址，换个节点，换个浏览器，换个邮箱重新注册应该就行，付款用支付宝

- 真想作祟的反手指纹浏览器虚拟卡切IP了，耐着性子发半天ticket不容易

- icloud+ 0.99，6个域名，支持catch-all，直接转发到icloud邮箱，自用爽，50G网盘。

- ## [Tuta邮箱感觉比proton还坑啊！ _202402](https://www.nodeseek.com/post-67981-1)
  - 刚想注册个这个Tuta(Tutanota)邮箱，发现这货6个月不登陆就删号，注册的时候还得勾选只有一个免费账号和不能用于商业用途的选项。

- 所以我收机碰到稀奇古怪的邮箱我都不收

- 这玩意主打隐私，不适合日常使用
另外proton之前泄露过用户ip，算有前科不太敢用

- 

- ## [cock.li 邮箱注册 2025 版 _202504](https://www.nodeseek.com/post-306529-1)
cock.li 现在又恢复了，也改版了，所以再发一帖

这个邮箱的优点
容易注册
匿名
允许多账号
不乱封账号

缺点：发信容易进垃圾箱，甚至直接被拒收

其他：可以修改密码，但无法找回或重置密码，忘记了密码就再也登录不了邮箱了，也没有二步验证、辅助邮箱、辅助手机这些，密码就是你唯一的登录手段
无法找回或重置密码，所以要记住你的密码，忘记了就登不了邮箱了，找谁也没用

注册
填邮箱前缀，选一个后缀，输入密码2次，填写验证码，勾选同意 ToS 和隐私政策，点击 Register 按钮
只要邮箱符合要求没被注册，密码符合要求且2次都相同，验证码正确，就注册成功了
注册成功后，邮箱只能收信，发信需要到 https://cock.li/unblock.php 进行解锁
在解锁页面，首先是勾选红框的那个框，这样在挖矿完成后就自动提交，不需要手动去点击下面的提交解锁按钮了

收信别名
邮箱的别名和之前一样，在你的前缀后加一个点再加上任意合法字符就行，比如说
以下都是 都是 moonay@cock.li 的别名
moonay.mail@cock.li
moonay.nodeseek@cock.li
moonay.mail+nodeseek@cock.li
别名只是用来收信的，发信还是默认你自己的邮箱

删除账号
在这个页面提交删号申请 https://cock.li/delete.php
注册不足30天的账号会在满30天后才被删除，删除后的邮箱应该不会被再次注册，我没删除过所以不清楚

活了，甚至多了个后缀可以注册

- 随时倒闭，居然还有人推，非蠢即坏

- 活了吗？之前一只提示捐款警告之类好像要死掉样子
# discuss-email-tools
- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## [最近买邮箱发现的一些批量邮箱管理软件整理 - LINUX DO _202605](https://linux.do/t/topic/2168982)
- 我的 winPC 和 MacBook 邮件管理几年来一直都是在用雷鸟 (thunderbird)，稍微折腾下可以安装很多插件，只不过有个雷点是没有 iOS 端。

- 很多邮箱存邮件多了以后性能下降严重
# discuss
- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 
