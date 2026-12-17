---
title: devops-deploy-community-vpn
tags: [devops, network, vpn, vps]
created: 2024-11-16T10:52:39.113Z
modified: 2026-06-17T05:51:04.215Z
---

# devops-deploy-community-vpn

# guide

- tips
  - 临时的需求可以用LDC在 ldstore 买一些proxy/vps
    - 还可以在类似大大怪/纳泰云的交易市场买个节点， 用完了再卖出去
    - 论坛市场类似 ldstore 也提供了积分兑换， 可按积分价格排序

- ios-clients
  - 部分功能如wloc只支持付费的 surge/shadowsocks, 不支持开源的clash

- network-choices
  - 价格, 速度, 延迟, 丢包率, 带宽, 流量限制(双向/套餐)
  - 日常节点获取难度: 澳洲节点不常见, 经济发达地区的节点优先(日韩优于马来西亚)
  - 使用率高的代理可以多买一些备用， 使用率低的落地鸡可以等用到时再临时买一个月
  - 需要时可在NAT厂商购买指定地区NAT, 或者买临时的代理, 不需要提前准备多个地区的机器
# myip/ip-quality
- [ping0.cc - 高精度IP地址归属地查询-IP风控值查询-原生IP查询-IP类型查询-家庭宽带IP查询-全球小鸡监控平台 ](https://ping0.cc/)

- [IPLark - 查看本机IP地址 - IP查询](https://iplark.com/)
  - 能看到代理前的出口ip, 也能看到厂商
  - 能看到关联域名, 可能有过期的域名
- [IPPure - IP地址信息和纯净度检测](https://ippure.com/)
  - 能看到机房如colocrossing
  - 能看到cloudflare风险系数
- [IPSuper - IP风险信息聚合查询 ](https://ipsuper.com/)
  - 多源IP风险
  - [IPSuper，一眼看透IP纯净度、IP风险、原生与家宽、VPN与恶意流量识别 _202607](https://www.nodeseek.com/post-824558-1)
  - IPSuper有两种运行模式，简易模式和专业模式
  - 如果你是高级用户，有更专业全面的检测需求，可以考虑通过安装浏览器扩展启用更多的功能，比如流媒体解锁测试等
  - 开发这个网站前，是IPQuality脚本、IPPure、IPLark的忠实用户，认真研究并参考了几位前辈的优秀作品，如有雷同，责任在我。
- ipfinal [IP Purity Check · IP Lookup · Split Routing & Browser Environment ](https://ipfinal.com/en)
  - BGP Topology

- [ifconfig.me ](https://ifconfig.me/)
  - 表格信息
- [GeoIP Lookup — Free IP Geolocation Lookup & API | GeoIPLookup.io ](https://geoiplookup.io/)
  - ASN Organization: HostPapa
  - ASN Number: 36352
- [What is My IP Address? - IP Geo Location & Security Lookup ](https://ipgeolocation.io/what-is-my-ip)

- [IP-API.com - Geolocation API ](https://ip-api.com/)
  - map
- [whatismyip ? See Your Current Public IP ](https://www.whatismyip.com/)
  - map
- [IPinfo ](https://ipinfo.io/what-is-my-ip)
  - map
- [Geolocate the Location of an IP Address | Geolocation ](https://www.geolocation.com/)
  - map
  - 不准确
- [Geo IP Address View - View GEO IP address information and locate IP on map ](https://www.geoipview.com/)
  - map
  - 不准确

- 
- 

- [查 IP 信息哪个网站最好? _202609](https://www.nodeseek.com/post-954179-1)
  - https://ippure.com 最强大准确，功能全面，如果只推荐一个，用这个
  - https://ipsuper.com  越来越喜欢用，最好用的多个数据库并行查询
  - https://iplark.com  想看下c段有没有丧心病狂的邻居时查一下
  - [从夯到拉，常见ip风险系数测试网站排名，基于风险系数动态变化进行测试 _202601](https://www.nodeseek.com/post-568684-1)
  - [IP测评类网站评价、历史、汇总 _202608](https://www.nodeseek.com/post-850667-1)
# DNS
- [网易DNS检测工具 ](https://nstool.netease.com/)
- [阿里昆仑用户诊断工具 ](https://cdn.dns-detect.alicdn.com/)

- [DNS查询 ](https://myssl.com/dns_check.html)

- [阿里云网站运维检测平台 ](https://boce.aliyun.com/detect/dns)
- [Dns检测|Dns查询 - 站长工具 ](https://tool.chinaz.com/dns)

- [DNSPod 域名检测工具 网站健康免费诊断 - WHOIS查询 ](https://whois.dnspod.cn/)
  - 很多域名不支持

- [Dig（DNS 查询） ](https://toolbox.googleapps.com/apps/dig/?lang=zh-CN#A/)

- utils-ip
  - [【分享】几个检测IP的网站，检测结果的准确性可靠性 _202405](https://www.nodeseek.com/post-107402-1)
# utils
- https://github.com/foru17/neko-master /2.8kStar/MIT/202607/ts
  - A modern and elegant dashboard for network traffic visualization and analysis.
  - https://x.com/grgerwcwetwet/status/2077362897697849494
    - 可以把家里网关的流量实时可视化，一眼看清网络到底发生了什么。
    - 一般路由器的后台页面都可以监控看到
# discuss-stars
- ## 

- ## 

- ## 

- ## 

- ## 

- ## [这应该是首个研究中国“机场”生态的论文（1667份有效问卷，3431个机场） - LINUX DO _202607](https://linux.do/t/topic/2541628)
  - 论文里有3个数据值得注意
  - 95%的机场是用 V2Board 或 SSPanel 搭建的，若这2个面板出漏洞，会有大规模的隐患。
  - 55.41%的机场在使用Shadowsocks协议。我是无法理解SS协议为什么还能有超过一半的市占率，现在GFW都部署到省级了，不少机构也部署了翻墙检测系统，这协议拿来做国内中转我都害怕。
- 作者自费订阅了一些节点，并对其稳定性和网速进行了测试，每个图例都至少有3个样本。结论是
  - 便宜的机场没好货
  - Middle-aged（成立了一段时间，但又不算很久）的机场不稳定
  - Scan（网络中扫描出来）的机场稳定，但网速慢。
  - 价格中等偏上的、刚成立的、老牌的、流行的（Popular）机场会比较稳定且快
- 用ss一般都是专线, 不过墙没必要伪装/加密

- 墙不是只在国内-国外这一段才有的，境内流量也监控，而且也更容易监控

- ## 竟然还有人不知：外版 eSIM 手机 + 境外 eSIM 套餐 = 无需 VPN 直连国际互联网。
- https://x.com/xiaoming_xxx/status/2070227033549148264
- 还有很多人不知道其实梯子不用花钱买，用 CF 就可以免费搭，自用足以
- 一个开源项目可以把网络大善人CF的全球成千上万的边缘节点用来翻墙，ip 随心所欲换地儿， 一分钱都不用花，速度还贼拉快，部署极其简单
  - 我用过这个项目。后来莫名其妙被墙了，然后我就老老实实的买vpn了。
- 协议不要用默认的，改 SS 再试试

- 都是万人骑的脏 IP，如果只是随便浏览下网页倒无所谓，万不可登录紧要业务账号。

- 问题是境外eSIM流量贵啊

- ## 🆚 [自己买vps和ytb上面用cf搭建有什么区别啊 ](https://linux.do/t/topic/1105829)
- 选机场最好，稳定性有保障，不用你天天维护天天看着，专事专干

- 说白了都是流量转发，cf 只是使用 cf 的无服务语法编写了协议。协议支持比较少，cf 节点需要节点优选，而且部署代理容易 cf 封号。

- 如果按照现在说的话，那就是自己小鸡自己负责，cf 部署容易封号

- 原理都一样，自己买 vps 可以买更优路线

- 建议小号，真封了很麻烦。优选也是。

- VPS，IP 不乱跳才是最重要的啊！有一些网站服务检测到 IP 变化，就得重新登录。 而且 VPS 自己搭建的也安全啊！
# discuss-frp/ngrok
- ## 

- ## 

- ## 

- ## 

- ## 

- ## [fatedier/frp: A fast reverse proxy to help you expose a local server behind a NAT or firewall to the internet. : r/commandline _202302](https://www.reddit.com/r/commandline/comments/1115j7y/fatedierfrp_a_fast_reverse_proxy_to_help_you/)
- The classic in this space is ngrok. Works great for temporary exposing a local machine to the internet, has a free tier.
- I think cloudflare also have a product that does this - cloudflare tunnels - that is more suited to permanent links.

- I used to use this to route nvidia gamestream to a vps so I could use moonlight from where ever. dont really recommend it for that but its pretty good for less realtime applications like webservers or backends
# discuss-tailscale
- ## 

- ## 

- ## 

- ## 

- ## Mac上的Tailscale有3个版本。
- https://x.com/corndogjpn2/status/2103408248355434760
  - AppStore版，废物；
  - 官网下载的PKG版，不能SSH，能传文件；
  - Homebrew版，能注册成系统服务，能开放Tailscale SSH。
  - 今天搞了半天，就是因为对方想要开TS的SSH，但对方用的是官网下载的版本。

- 还有 sing-box 版

- ## [A word of caution about Tailscale : r/selfhosted _202312](https://www.reddit.com/r/selfhosted/comments/18evofr/a_word_of_caution_about_tailscale/)
- Headscale looks nice. Another option that I don't see mentioned much is Slack's Nebula (https://github.com/slackhq/nebula).
- The plus on using tailscale is that you don't need a public address. With headscale, you still need a public address like wireguard, openVPN, and others...

- Nebula doesn't use WireGuard
  - While true, both Nebula & Wireguard are based on the Noise Protocol Framework, so their roots are similar

- What is the difference between something like this and FRP?
  - These are all VPN solutions, they wouldn't supplant the need for load balancing and presentation via reverse proxy - I would think you always need that for sanity's sake.

- Hopefully those who use it already know this. It's not that different from using cloudflare tunnel in terms of entrusting your key to a third party provider. People still do it because they deem the risk acceptable.
  - Cloudflare decrypts your traffic on the edge, Tailscale doesn't hold the keys needed to decrypt anything, the communication can be purely peer-to-peer and if it's not, it's still being forwarded in an encrypted state. Headscale also exists, which lets you use 100% self-hosted Tailscale infrastructure.
- Tailscale controls the identity and permissioning of your nodes. Among other things, they can (theoretically) MiTM your traffic by inserting a new identity and route through DERP or an exit node that they control. Yes, Tailscale supports and prefers direct P2P but it's not "purely" P2P, and it wouldn't be immediately obvious when it switched from P2P to DERP / exit node + a fake node identity. I'm not saying Tailscale would do this; merely that from a risk perspective there is significant amount of third-party trust that is NOT mitigated because Tailscale is P2P.
  - That’s why tailscale lock exists. Should you enable it, a new node cannot be trusted on the tailnet without first being manually signed by another ‘trusted’ and designated signing node on the tailnet. This means that a new node cannot be introduced into the network by tailscale themselves or even if someone gains access to an admin account.

- You always have to trust someone. It’s either your privacy respecting ISP, your definitely not shady VPS provider, a VC backed network controller. Even if you are running your own network, someone can always fuck you up.

- From what I know, Tailscale tunnels are P2P and encrypted. Network communications are "direct" and don't go through Tailscal, except at the beginning of the process to know the routes. Am I right? 
  - Tailscale has a good blog post explaining the differences between their additions and base wireguard. There are scenarios where tailscale will act as a relay of encrypted messages, but private keys are only client side (the client is open source) so tailscale is unable to decrypt the messages. I'm guessing if you didn't need this feature you could disable it and tailscale will only resort to relaying if other more direct routes are unavailable.

- 

- ## [tailscale经过clash分流直连，成功打洞，但不够优雅 - LINUX DO _202605](https://linux.do/t/topic/2177060)
  - 旁路由安装了 openclash，启用的是 fake-ip 混合模式 使用 tailscale 会打洞失败
  - 具体表现为使用 tailscale netcheck 得到的 ipv4 地址为代理 ip 地址，不是国内运营商的
  - 主要原因还是分流的问题，tailscale 的 derp 服务器的 ip 还是走代理了
  - 不管是 openclash、还是本机 clash 开启 tun 模式，只要分流的规则没写好，应该都会有这样的问题
  - Tailscale 在这里发布了他们的 https://login.tailscale.com/derpmap/default DERP 服务器的所有域名和 IP 地址, 那么我们只需将这些域名和 ip 都加入 clash 的分流规则即可，让其直连。
  - tailscale 的 DERP 服务器的 ip 跟域名会变化，比如新增服务器啥的，这样就得持续更新 clash 的规则表，不知道有没有更优雅的解决方式。
  - 实测，即使使用上面的解决方案，由于旁路由多加了层 nat 的原因，也会打动失败。
  - 我已经舍弃旁路由，改为主路由，成功打洞。

- 可以考虑在路由器用 tailscale 然后开子网路由
  - 但是这样好像又会有 tailscale 跟 openclash 冲突的问题，比如 dns 接管啥的

- mihomo 支持 tailscale 了，我前几天刚刚试过，还行，alpha 版本

- Android 可以共存吗？手机上使用 tailscale 不是会创建一个 vpn 吗，和代理软件没冲突吗？我用的 ios + 机场私有客户端，如果要开 tailscale 的话，就必须关了机场私有客户端，Android 也是同样的道理吧
  - 用 clash 的话可以把 tailscale 变成一个代理节点走分流规则，就把 tailscale 当作一个正常的节点来用，不过机场私有客户端应该不行，另外这样就不是点对点了需要有一台机器专门跑这个服务当中转
  - 用这个方案就是不直接用 tailscale 进行连接，相当于你通过 vpn 连接到一台运行了 tailsclae 的服务器把这个服务器当跳板连接 tailscale 网络

- ubuntu 实测，fakeip filter 需要加上 tailscale 相关域名，否则重启后 tailscale 无法登录，原因是 tailscale 数据包连接时候底层打上了 fwmark，绕开了 tun，但是 ip 却是 fakeip，导致无法连接。

- 一直用 openwrt 软路由做主路由，小米路由器做 AP，稳定使用很多年了，不知道为什么很多人做旁路由

- ## [小火箭Shadowrocket与tailscale相关问题 - LINUX DO _202607](https://linux.do/t/topic/2561133)
  - 最近看到小火箭 Shadowrocket 新增了 tailscale，于是想通过 tailscale 连接部署好的 code-server 进行远程开发。我使用域名 code.example.com 解析了 code-server 所在的虚拟内网服务器 ip（100.64.0.1:38080），并使用 nginx 进行了反向代理实现 443 端口访问。
  - 通过 100.64.0.1：38080，我成功访问到了 code-server。 但是当我通过 code.example.com 访问 code-server 时，却无论如何也访问不了，通过 Shadowrocket 的日志，我发现他将 code.example.com 转发到了代理，并没有走直连通过 tailscale 访问。 于是我在 clash 的订阅文件里面增加了 rule: DOMAIN-SUFFIX, example.com, DIRECT
  - 目前的解决方案是在 Shadowrocket 的 default.conf 增加 DOMAIN-SUFFIX, example.com，此时 code.example.com 成功走了直连。

- 直接在本机写 hosts 表指定 ip 和域名呢？ 我记得本地 hosts 表的解析优先级是最高的
  - 我希望是维护一个文件，然后多端实现同步，如果更改本机 host 的话达不到所有设备同步的方案。

- 虽然严格来说我没有搞懂你困扰在哪里。但是又一个办法肯定可以解决你的问题：小火箭支持 “模块”，而模块是可以从 url 导入的。所以你可以考虑多维护一个 “模块” 文件，挂在你的任意服务器上，然后让小火箭订阅这个模块就完事了。并不需要去改 default.conf。

- 版本 2.2.91 (3388)

测试内容：

· feat(tailscale): route subnet destinations through packet tunnel

我加了官方 tg 群，看了一下测试版的最近几次更新日志，这一版应该就是解决这个问题的，等正式版发布吧（目前 App Store 最新版本是 3378）

# discuss-tunnel/forwarding
- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## [给自己的 dmit 加cdn(cloudflare)，死活加不上 - LINUX DO _202606](https://linux.do/t/topic/2490216)
- dmit网络都是经过优化的，为啥要挂减速云，速度不变慢了吗
  - 为了隐藏ip啊，怕被墙啊。除了套cdn 还有什么办法吗？
- 毫无必要，你配置得当根本不会封，我还一台没封过，而且你套cf的话根本就没必要买优化线路

- 首先：dmit是优化线路，套了cloudflare就没有优化作用了，你只是花更多钱买普通线路；
  - 其次：能不能套cloudflare不仅与端口有关，也与协议有关，cloudflare不是端口转发，会涉及SNI相关的修改

- 我还以为是T1套cdn，合着单纯怕被墙啊，套cdn买优化线路还有啥意义，这就相当于一个正常人怕腿受伤天天拄拐杖

- 使用目前安全的协议就好，我印象中dmit也有免费更换IP的策略；以及被封了再套cloudflare使用也不迟

- 直接用ipv6就行，我就是封了v4用v6的

- 首先先解决vps直连能用，加cdn之后不能用的问题。xhttp刚出的时候，尝试了一下，同样出现这个问题（直连能用，cdn后就不能用了），折腾了半天解决。
首先得确定所使用的传输方式，ws或xhttp……
然后在cloudflare后台中允许对应的传输方式，位置在 域名->网络-> WebSockets\gRPC (Domain->Network->WebSockets\gRPC)
传输方式是ws就打开WebSockets，xhttp就打开gRPC。
用DMIT再用cloudflare挺浪费的，众生平等。推荐是用两个域名，一个域名直连，另一个用cloudflare，主要用直连的，cloudflare的用来应急，防止失联。

- 我两台DMIT都是直连。vless+reality

- dmit 的 ipv6 也是优化的，用 ipv6 就可以；ipv6 目前不会被墙，甚至可以用 ss 协议

- 大妈是线路鸡不是落地鸡，别去折腾cf了，直接reality或者anytls直连就行，cf是给只有落地鸡的人用的，不仅不稳定还要折腾。
别看什么套cf测速跑满之类的帖子，他们只会告诉你在白天拉满带宽看起来贼爽，但不会告诉你ip需要频繁优选晚高峰会炸裂而且不是一直都可以满速的，相反高延迟降速丢包才是日常，还有cf并不喜欢优选所以还可能面临tos封号

- 我也不知道非要纠结套cf干嘛，其实个人小流量用ss2022，trojan这些协议都不会封，更别说还有更好的reality和anytls了，大妈套cf可以说是集百家之短了，本来大妈ip就不怎么干净他要丢掉线路优势拿来做落地，一个富贵鸡玩成了小辣鸡

- 之前没有问题，但是最近一个月还是2个月，甲骨文的美国IP都被屏蔽了。之前用了一两年

- ## 用 Cloudflare Tunnel 做了个内网穿透，配合上域名，让 Nas 上的某个 Docker 服务产生的数据，可以在公网访问，完全免费。
- https://x.com/houjoe1/status/2069067795288244439
  - 省掉了花生壳或者节点小宝一年 100 的费用呀。

- 还可以看看 zero trust ，对于不想公开的域名可以设置邮箱等验证方式进入。
  - 还可以设置验证，太完善了，不过我今天这个是为了能公开访问。
- 如果是在国内，部分地区不太友好，访问速度偏慢可以修改cloudflared 的通信方式，由原来的udp 改为http2，配合科学上网，对网络的优化非常大

- 有个坑，最好切成http2启动，默认使用UDP，但是运行一周到两周后UDP就开始频繁的断，应该是又被限制了，换成TCP一直稳定

- 免费的，延迟高，要去国外节点绕一圈，甚至会去荷兰，速度慢基本只有1-2M带宽，只能说能通，用来RDP VNC那鼠标飘的乱飞，ssh输入都有延迟，好处是对公网。自己用的话还是tailsacle香。

- ## [除了花生壳还有其他可以免费使用的内网穿透平台吗？ - LINUX DO _202606](https://linux.do/t/topic/2404538)
- 花生壳是真的挺不好用的, 不如免费的蒲公英, 虽然免费给很抠, 但算是挺稳定的; 

- frp可以试试也挺好用的支持win linux

- Cloudflare Tunnels 最省事, 前提是访问cf没有问题, frp需要一个公网服务器, 或者买服务商的, tailscale和EasyTier是组网的自己用挺方便的, 以前EasyTier有官方公开节点, 现在没了还得自己整服务器或者用别人的共享的
- 推荐试试 cloudflare。可以留 sakura frp 做个备选

- 我一般用ngrok，谷歌登录很方便。不过建议还是cf大善人吧(

- EasyTier 节点平等且独立，无需中心化服务

- natapp，之前用过的一个平台。地址：https://natapp.cn/
  - 这个临时用还不错，就是重启会变域名

- 那我就按照你组建局域网的思路。带有公网ip的服务器用zerotier跟你需要内网穿透的服务器组内网，然后在公网ip服务器上进行反代，正常来说速度比cf快

- ## Vercel Labs 做了个端口转发工具，用稳定的命名 .localhost URL 替换 localhost:3000 这些端口号，让人类和 AI 代理都能轻松访问本地服务。
- https://x.com/geekbb/status/2023645651092075008
  - 以前开几个本地项目，端口记不住、端口冲突，现在代理自动分配随机端口，用命名URL替代数字端口。
  - 工作原理就是：跑一个本地代理在1355端口，所有 *.localhost:1355 都路由到它，然后它根据子域名转发到实际的应用端口。
- 你是否在找，nginx？

- ## 在海南需要翻墙上网吗，我就关心这个
- https://x.com/LuoSays/status/2001979463312302491
- 普通大众需要。 白名单内的人才和公司在岛内可以直通海外，形式是 SDWAN。
- 那这群白名单人才办的手机卡和别人不一样？
  - 卡是一样的，但是运营商会根据你在白名单的手机号分配线路。

- sdwan费用高吗
  - 费用不需要你出，你就照常付流量费即可。

- apn/Dnn, 扯啥sd-wan 

- ## ngrok 的一种替代方案: cloudflared tunnel --url <你的本地域名>
- https://x.com/jaywcjlove/status/2000619356401606707
- ngrok最大的问题是免费账户只能有一个域名。 你这个是支持多个域名么？ 不然调试不同程序的时候，还得切域名也麻烦。

- 这个确实很香。 各种协议都支持，目前内网ssh默认用cf tunel 转发

- 安全性如何？等于给自己电脑开了一个门

- 如果传输的数据经过靠谱加密，还蛮有趣；否则的话，更倾向于选择直接通过 Cloudflare Pages 直接部署。

- ## [Is there any reason not to use the free cloudflare ssl, and dns management? : r/selfhosted _202510](https://www.reddit.com/r/selfhosted/comments/1oknia1/is_there_any_reason_not_to_use_the_free/)
- Assuming you mean the Cloudflare Tunnels: There is a cap on transfers of around 100 mb. Sometimes it works, sometimes they drop those connections.
  - Also, you’re giving away free unencrypted access to you home infrastructure to an American company, including all data that is being sent between the app clients and servers. You can of course encrypt that yourself, but it is still a nasty backdoor

- For anyone serious about exposing a homelab to the internet, take a look at NPMplus: https://github.com/ZoeyVid/NPMplus
  - They support Crowdsec out of the box and it makes managing and securing a reverse proxy a lot easier.
- Or just use a TCP reverse-proxy to pass fully TLS-encrypted to your home, where your home's reverse-proxy terminates TLS. HAProxy and Nginx support it, maybe Caddy and Traefik.

- You can of course encrypt that yourself
  - I'm not aware of any method to encrypt traffic inside TLS. Unless you mean using E2EE like client-side encryption for the traffic's content, or using a remote desktop?

- Yes, privacy. Since they have the private key to your SSL certificates, they technically can look at all the data that is coming into your system. If it is free, you are the customer/product.

- Other than whatever privacy concerns you may have with Cloudflare sitting in the middle, no not really. Fwiw I don't really mind letting cloudflare be my monkey in the middle since their services provide a good benefit to me, but up to you.

- I just use them for my DNS registrar, domain renewals are the same price as the initial registration (unless there are general price increases) - they don't have a separate pricing tier for initial and renewal like how other sites get you. I use ddns to update the IP address to home and then connect directly with wireguard

- ## 你目前在用哪种方式翻墙呢？ 🆚️
- https://x.com/__Inty__/status/1905650995750649966
- 这图挺误导人的，而且已经有些过时了
- v2RAY 很流行，软件多，节点多，提供商作坊多，trojan，提供的作坊比较少。支持的软件比较少
- 最安全的是 ssh 隧道，不过一般人搞不来。

- ## 一款内网穿透工具 Frp 的跨平台桌面客户端：Frpc-Desktop。
- https://x.com/GitHub_Daily/status/1893616798718685446
  - 开箱即用，提供简洁可视化配置界面，支持所有 Frp 版本，轻松实现内网穿透。
  - 还支持开机启动、快速分享 frps、所有配置的导入导出、批量端口等功能。
  - 兼容 Windows、macOS 和 Linux 系统安装使用。

- ## 内网穿透方案之tailscale+cloudflare tunnel
- https://x.com/Stv_Lynn/status/1878316656998649969
  - 很多homelab玩家拿到机器遇到的第一个问题就是怎么把服务部署到公网。
  - 有的人会选择frp，但考虑到国内服务器带宽和价格的情况下frp效果实在太差。
  - 也有人使用tailscale这种p2p方案，但这种并没有把服务暴露到公网。这里分享一个我的解决方案。
  - 首先你需要在本地机器和一台海外vps上都部署tailscale并且完成登录。关于vps的选择，推荐使用新加坡的vps（可以做到一机多用，能够正常代理ChatGPT，大多直连效果也不错），不推荐使用国内的vps，因为后面还要连接cloudflare。

- ## 有人用过 tailscale 的开源实现 headscale 吗？感觉也不错…想折腾一下。 
- https://x.com/tualatrix/status/1879877738733130087
- 都用，这类工具的核心是要打洞成功率。我一直都是  tailscale 和 zerotier 一起用，在我场景下，zerotier 的成功率明显高于 tailscale

- 没啥区别，到最后只要能打洞就行。headscale好就好在可以自建derp和无限机器。无限机器我们用不到，tailscale的就够用能直接打洞就不用自建，所以不如都有IPV6好

- 不好用，我就是用过那个之后才换到 tailscale 的。 另外， zeronet 也没有 tailscale 好用

- headscale只是tailscale的后端而已，用它可以不依赖tailscale的官方后台自由度高一点，客户端仍然还是用tailscale

- 个人感觉 headscale 完全没有必要，直接用 tailscale + 自建 derp 就行。

- 用过了，因为自建所以稳定性比不上官方，功能缺失挺多不好用，不如官方服务。

- ## 🆚️ proxy VS reverse proxy
- https://x.com/bytebytego/status/1885934707944345892
  - 正向代理侧重客户端限制，反向代理侧重服务端
- A forward proxy is a server that sits between user devices and the internet. A forward proxy is commonly used for: 
  - Protect clients
  - Block access to certain content
  - Avoid browsing restrictions
- A reverse proxy is a server that accepts a request from the client, forwards the request to web servers, and returns the results to the client as if the proxy server had processed the request. A reverse proxy is good for:
  - Protect servers
  - Load balancing
  - Cache static contents
  - Encrypt and decrypt SSL communications

# discuss-vpn-awesome
- ## 

- ## 

- ## 

- ## [【白嫖指南】免费台湾家庭宽带！GLaDOS 教育计划 + 自动签到实现无限续期 _202607](https://www.nodeseek.com/post-803594-1)
  - GLaDOS（知名网络加速服务）针对高校师生推出的一项长期福利。只要你拥有符合条件的教育邮箱，就可以免费使用一年（到期可续期），非常适合日常查阅学术文献、访问海外学习资源。
  - 免费时长： 首次认证成功即可免费使用 1 年（只要邮箱有效，每年均可续期）。
  - 基础版流量： 只要使用 edu.cn 邮箱认证，每月即可免费获得 100G 流量。
  - 医学类特权： 如果使用的是医学类相关专业的 edu 邮箱，每月免费流量直接翻倍，高达 200G！
  - 该教育计划的节点主要分布在中国台湾和美国两个地区。虽然区域不多，但含金量极高：
  - 中国台湾家庭宽带： 目前提供珍贵的家宽节点，原生度极高。
  - 双 ISP 住宅 IP： 台湾节点会经常更新出双 ISP 家庭宽带 IP。
  - 最近的家宽由于使用人数较多, 质量下降了, 不过就我长期使用的经验看, 时不时的官方会更新节点IP
  - 登录 GLaDOS 官网，进入后台找到 “Education”（教育优惠） 板块。 输入你的 edu.cn 或医学类教育邮箱进行验证。 查收激活邮件，输入验证码即可解锁长达一年的免费体验！

- 好久之前就有了，不过我学校的教育邮箱没办法领这个优惠

- ## 说一个有意思的事情，由于过去十几年里开源社区对各种翻墙软件的不断贡献，相关协议和实现早已内化到大模型里了。
- https://x.com/m0d8ye/status/2055990957158384095
  - 比如你买个阿里云国际的服务器，在本地用任何一款国产 code agent 都可以十分钟内部署好服务器和客户端。愿意折腾的话甚至可以帮你写一套定制的混淆协议。这大概就实现了当年 shadowsocks 倡导的去中心化部署和协议混淆自定义的愿景。
- 你自己实践过吗？实践了跑了多长时间。阿里的云国际服务器你只要敢部署翻墙梯子试试！要不了多久直接关停，账号封停！别扯什么这混淆那混淆技术，阿里的云服务器自带阿里monitor进程，并且进程是无法强制杀死的。要部署自用梯子的还是用国外的搬瓦工，vultr吧，国内的风险大，别听推主瞎指路不慎去喝茶

- 小流量用ssh隧道就行。关键是如果跑大流量，可别自己瞎折腾。就用业界最成熟的那些方案和协议。自己写个协议觉得牛逼哄哄，实际上没有经过实践检验，不如直接ssh隧道来得稳。
  - vless+reality+vision分流规则客户端，我用不同大模型实现过。哪怕有Golang版本参照，大模型完全实现正确都鸡味块困难。基本都要迭代两三天。小流量其实偶尔走明文都没事，我以前就遇到过海外VPS访问各种AI就走明文，

- 别瞎说，用国产的大模型搭梯子，你的数据可是提交到国内服务器，哪天帽子叔叔搜索你的记录直接按此定罪。好好的gpt直接用不就行了

- ## [强制开启Firefox内置的VPN功能，每月免费50GB - LINUX DO _202605](https://linux.do/t/topic/2163443)
  - Firefox从149版本开始内置了VPN功能，目前只面向美英德法加用户，但可以通过自定义配置文件强制开启这项功能。

- ## TrustTunnel - [Adguard竟然把vpn协议开源了 _202601](https://linux.do/t/topic/1507556)
- 有tls in tls的经典特征啊，已经是老掉牙的问题了。 而且它也没避开双重加密，性能咋样也要打个问号。 这感觉更像标准的h2/h3隧道嘛。

- ## [求各位佬推荐靠谱的机场 _202510](https://linux.do/t/topic/1071814)
- 可以考虑 $3 买台落地 VPS 自建，套 cloudflarecn2 提速
- cf 在国内不是很慢吗？
  - 所以要优选啊，有些 cf 节点是香港新加坡的 cn2 线路，或者找反代了 cf 的 IP

- 如果佬对梯子都要求不高，低价机场就可以满足

- 便宜的有一元机场或者油管不良林的直播有免费公益的，贵的有奶昔等一线机场，也可以自建。

- 用的一元机场马马虎虎，可以尝试一些免费的一些节点网址 [免费节点 - v2rayShare](https://v2rayshare.net/f/freenode)

- 要求不高的话，宝可梦免费的应该就够
  - 这两个都是大机场，谷歌一下就能搜到，价格会比较高

- ## [关于机场节点多年使用以及深度测试的一点经验 _202509](https://linux.do/t/topic/967981)
- 作为一个机场重度应用者，一些经验与看法跟大家聊一聊。
  - 1 市场上至少有不下于 100 家节点机场我有试用过。
  - 2 软件除了 V2R 不怎么使用其它的主流都有日常使用.
  - 3 基于热爱，每天还会去搜集各种节点，包括开源公益网站。

- 如果对于机场要求不是很高，平时搜集一些公益节点足够使用。如果每天需要用来工作，至少要购买两家节点以上。一家常态化使用。一家长期流量备用。特殊时期容易出问题，就比如最近。节点不要买太长时间，如果试用过稳定的时间。最多一次性买一年。不熟悉的节点先买一个月试用，跑路节点多不胜数，一定要选择全员在外落地的机场。

- 本人最近收集的节点比较多，但昨天来了一个大暴击，可能是城墙又厚了。发现之前好多优秀的节点不经打。最后蓦然回首，发现之前自己买的订阅坚挺得很。

- 机场才是最终的归宿，一二线机场一般都不会出问题

- 另外还有一点补充，选机场的时候就看机场的导出订阅。是不是有多协议可选？如果只有一个通用订阅那一般是个人搭的小机场没实力。

- 我试过二三十家机场，后来发现还是一线机场牛逼，贵就是好
  - 毕竟花了钱人家才会花大精力去维护。正向循环，但真的购买时间不要太长，太多跑路的了。
# discuss-vpn-paid
- tips
  - 别急着付费, 也许用手机流量或电信/网通的宽带就可以访问
  - 目前方案: 主力jms + 临时良心云/花云

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## [花云-flowercloud 是跑路了吗, 线路极其不稳定, 持续很久了 - V2EX _202606](https://www.v2ex.com/t/1220583)
- 之前用 TAG ，也是炸了又炸 恶心
  - 我也是 TAG 的受害者，本来我 AI 的规则都是走 TAG 的，我买的最贵的机场，这个月都不知道炸成什么样了

- 我用了四五年花云了，25 年前的花云不管从哪一方面来说确实算得上 T1 档次的，前几年我一次订阅都不用更新，24 小时稳定，晚高峰速度也快。25 年后开始到今年，稳定性就越来越差了，这也不能怪花云，大环境变了，他们说的奶昔 oix 什么的，都变差了。所以只能换直连机场，中转时代涌现的大机场现在都不如新出的精品直连机场了
- 直连机场目前有几家做的蛮厉害的，不过目前还是 tg 机场小圈里流传，还不算出圈。google 仔细搜也是有相关信息的，可以自己了解下。我新开的 vk 这几天用下来确实还不错，一个月 1.2T 流量，线路和落地机器都很豪华，算是顶级精品路线了。不过只有高级套餐才有精品线路，低中套餐还不如花云。但高级套餐就是最低只能季付，价格就是我之前说的季付 360 ，年付 960 。官方 aff 返佣 10%，可以选择和别人拼 aff 省几十，或者直接和别人拼车，毕竟一个月 1.2T 流量根本用不完，我曾经最多的一个月也就用了 200G
  - 当天看到你说 vk ，我就去搜来买了一季度，用下来确实挺爽的。这玩意还是要提高门槛，用的人少，问题就少

- 现在都是这个样子, 没中转了, 全是直连境外, 流量一大直接墙
感觉现在可能小众的机场反而更好些, 反正都是直连

- 可能我想法比较奇怪吧，我倒没有买老牌大机场，我都是买三四个便宜的直连和中转机场，自己写配置文件，把节点放在一起，反正几个机场一起保险，这个不行，那个总行，目前用着还不错

- 自己搭节点的问题是出口国家固定，临时想切个国家的 IP 就实现不了了

- 现在没办法的，流量一大不管是专线还是直连必死的

- ## [梯子太贵如何自己部署 - LINUX DO _202608](https://linux.do/t/topic/2769102)
- 自己部署成本更高，还得自己维护！配置不好被墙了换 IP 也是要钱的！可以考虑下自建部署拼车的，成本会下来些 (拼车也要注意 pz, 中间跑路的)
- 梯子太贵自己部署？？？我没看错吧，不应该是自己部署太贵去找机场吗？
- 自己部署更贵，还有可能封掉你的 IP，再去花钱换 IP
- 有些时候特殊日子，很多服务商的整个 ip 段都会被 gfw。过了那段时间就放出来了

- 自己部署高于，买坤场的
1，需要手动能力
2，需要维护
3，基本单节点，除非加钱
4，高于坤场价
5，电信基本需要加钱世界可达

比如一台美西三网 bwh，2t 流量需要 320 左右 1，1 年传家宝溢价 1k+
这还是一个单节点，150-200ms

亚太地区的话更不用说起码几百一个月几百 G 流量

- 建议日常便宜的机场 + nat 鸡，我自己用的机场季付 19 左右，机器都是大妈的，就是节点少。两台 nat 鸡（光帆新加坡和日本），自建 snell，一个月不到一刀。感觉这是最便宜的方案了。PS：我一个月流量用不到 50G，纯属爱折腾。

- 去拼一个瓦工或者大妈的，一年 80-90 挺稳的

- 现在免费主机不太好白嫖，但也还是有。
甲骨文的看运气，谷歌云 200G / 月但可能被反薅。
如果只是需要节点，对网络质量也没有太高，可以考虑去隔壁 IDC 买个 nat 主机，便宜的可以达到 10 / 年。
拿到 nat 小鸡，再用两个一键脚本搭建好，做做优选，就能用了，搭建时长正常情况下不超过十分钟。

- 甲骨文免费但是纯看运气注册，建议用谷歌云油管有教程，每月 200G 免费流量，美国机子，访问 CF 网站会有一点 CDN 互联费用基本等于全免费了
- Youtube 上直接搜谷歌云永久免费关键词，照着教程来选配置就行，但是需要绑一张有余额的卡，我用的是工行星座卡。每月前 100G 免费，超过了会扣费。如果 Google 的政策不变就一直是免费的。

- 只是为了便宜，建议就是买个便宜机场链式代理落地小鸡服务器，好的线路鸡实在太贵了，比你买机场还贵
- 便宜的话不考虑自建了吧，自建是为了稳定并且线路优。万人骑那还不如用站内的宝可梦，福利机场不花钱。

- 我觉得机场主要是地区选择多，自建是比机场要稳的，至少你能掌握主动权，机场说炸就炸
自建的节点肯定比机场的要干净，有多少人抢 cdk 的时候碰到有相同 ip 领取结果失之交臂了
如果不搭建服务，可以买便宜的线路机 nat，一个月几块钱，有的时候商家也会做活动，一年几十块的 vps，线路也不差（就是要蹲，要抢）。如果是移动的话，移动快乐机很多，价格也不贵。

- 随便整个 vps，注册 cf 账号，打开 claudecode，让他帮你部署

- 没三网优化你就用吧，翻了跟没翻一样。 还是拼车合算，不过我也不懂行价，我是自己 $10 一个月自己用，没敢找人拼车，万一涉政我弄不清

- 自己部署还是划不来，在有限的预算下你只能一个中转一个落地，买机场想切哪个国家切哪个，而且 20 多块钱的机场肯定都有纯净很高的家宽，真划不来，劝你收了这个心吧

- 白嫖 cloudflare Workers 加优选 IP，不用自己买服务器

- ## [我对国际以太网和中转的看法和推荐（不定时更新更换） - LINUX DO _202510](https://linux.do/t/topic/474082)
1. 什么是国际以太网专线？
通俗点讲就是iepl，已高速低延迟出名，缺点就是好用的都贵，基本在400到1000之间（当然也有特例）

1. 什么是中转？
通俗讲就是数据需要经过中转服务器，这样才不会这么容易被“盯上” ，缺点就是依赖服务器

1. 什么是直连？
直连在不被墙的情况下，比中转甚至专线都稳定。这里说的稳定不是延迟，而是可用性。
好的直连一般比中转体验更好。甚至比专线更好。不要贪图便宜还有白嫖

1. 为什么不推荐白嫖？我白嫖里面有专线家宽这么棒
天下没有免费午餐，免费的才是最贵的，我一直坚信这句话，怎么可能会送家宽给你用，如果是通过这个链接https://ping0.cc测试IP，那还请三思

- 1. 顶级一线jc，适合壕无人性

- Nexitally(624/1年200g，顶级100+)
https://nexitally.com/shop.aspx

- AmyTelecom（690/2年150g，iepl60+）
https://www.amytele.net/cart.php?a=confproduct&i=1

- TAG(154/1年200g，iepl一线200+)
  - 永久官网(会自动跳转) https://tagxx.vip
    - https://tagweb.vip
  - https://tagss.pro/#/shop
    - ¥185/季: 250G/月 
    - ¥162/年: 200GB/年，用完可手动重置流量 92 CNY /次
      - ¥260/年: 400GB/年
    - 最多【5】个设备同时链接使用，分享订阅将会限制冻结或永久封号
    - 服务仅限于中国大陆海外&新疆无法使用（包括港澳台）
    - 250+ 条高速加速线路，覆盖全球 100+ 个国家和地区(含卫星网络)
    - 解锁ChatGPT、Claude、 Gemini、Cursor等主流 AI 工具的区域限制

- 花云（346/一年，iepl80+）
https://flowercloud.net/cart.php?a=confproduct&i=0

- Dler Cloud（299/一年1000g，iepl）
https://dlercloud.com/user/shop

- 
- 
- 
- 
- 
- 

- ## [各类机场几乎都撑不过半年，求个新的机场 - LINUX DO _202604](https://linux.do/t/topic/1926530)
- 花云速度快吗，他还只允许一台机子登录呀，用不用他们自己的客户端
  - 花云在现在来看绝对是资源最硬的，到现在还有国内的三个专线入口没下，之前波动也就只掉线了一小会好像
  - 奶昔现在看反而真的拉，清明时候国内入口下了导致整整三天不是专线，还特别贵
  - 如果你追求延迟（打游戏之类的）或者极致体验可能还是花云，但是推荐还是月付保平安，没人知道下一步会封杀专线成什么样，可以买个良心云之类的便宜直连机场防止失联（其实当主用也行，aws真的挺爽的，比很多便宜的亚太机都好）
- 顶一手，这次机场大面积掉线用花云没什么感觉，稳定性还是挺不错的
- 用了大半年花云了，之前一直只用美国节点，最近两个月发现特别拉胯，各种AI不稳定。Googleplay更新不了，然后换了个新加坡节点一切恢复正常。
  - 整体来说感觉挺稳定的，但是一个月40确实不便宜，主要是150G流量根本用不了每个月都是浪费

- 4.1开始中转机场基本上都废了。国内机房基本上都拔线了。目前就找个直连的用用吧，只能等风过去了。

- 一直在用ikuun，都用了几年了，还是很稳定的，一次买一年也才一百多，稳定，速度也不错
  - ikunn机场被拿来跑注册机，而且ip泄露严重，建议快跑。我用了好几年了。昨天发现直接跑了，不敢用

- ## [好机场和便宜机场的区别是什么 - LINUX DO _202606](https://linux.do/t/topic/2320998)
- 好的机场是IP质量好，解锁好。线路好，晚高峰不卡。
- 贵的机场一般不会限速，或者是限速比较少 节点纯净

- 利益无关，我在用的良心云，佬友可以自行搜索入口。但是我认为它在非重度使用的场景下，兼具“好机场”和“便宜机场”的特质

- ## [【文档】避雷各种坑爹机场 - LINUX DO _2026](https://linux.do/t/topic/1438320)
- 
- 

- [部分非一线机场性价比统计表格 - IDC Flare _202606](https://idcflare.com/t/topic/15861)
  - 由于部分机场没有月付选项，使用年付性价比排序

- ### [梯子机场避雷，大家来吐槽 - LINUX DO _202605](https://linux.do/t/topic/2205884)
- 以前用了很久的ikuuu，基本上都能跑满我的500下行+70上行，经过这一轮浪潮，也是没落了，刚刚测速了一下上下行都在30到40了
  - 现在ikuuu出了客户端，用客户端速度会快一些，要是不排斥客户端的话可以试试。但是因为我这带宽低我也没测到底能跑到多少。

- 奶昔现在被揍，现在买奶昔性价比不是很高，但奶昔的神话不是一个月的不稳定就能抹杀的 :rofl: 作为霸榜多年的超顶尖机场奶昔，也作为曾经的重度用户，我是真觉得只有奶昔对得起超顶尖机场这个称号 其它的机场 吹得再离谱 在奶昔面前也是弟弟

- 用赔钱机场，根本无法登录LD，只能换别的机场，登录后，再换回赔钱机场

- ### [现阶段还有那家梯子能好好用啊? - LINUX DO _202604](https://linux.do/t/topic/2080621)
- 为什么我感觉ikuuu不好用啊，难道是我用免费的原因吗，我MC之前hypxiel服务器挂ikuuu的快被打屎了，一顿一顿的。平时用用倒是还行。

- 看用途吧 只是普通浏览的话cloudflare都够了。如果要求IP质量，等打折时候自建比较稳

- 我用haita（这个我GitHub上找的然后用了一年多了15元100g），然后备用是一元机场，两个目前都没问题给你个参考两家延迟都挺低的
  - haita我前面也在用，前一个月突然全挂，网页也进不去，我都以为跑路了，后面好了之后新加坡和美节点质量下降的厉害，到期就没续了。
- 一元机场连 GPT 都不能正常上，我就是因为这个原因放弃他的，现在备用都不用他。我主要 taishan 和良心云。

- 良心云的美国节点L站不让登录 每次只能切到其他节点登录 然后再换回来…
- 为什么良心云这么便宜，而且还都说稳定好用，甚至可以说是我目前看过最便宜的了
  - 无敌便宜，性价比逆天。就是 claude 节点不好搞。他会跳。

- SS协议基本裸奔，即使加了各类插件也不行了，推荐转VLESS + Reality或者Hysteria2？
- 热门协议配置好了其实不裸奔 我刚才说的SS协议裸奔是因为他实在是太容易识别出来了 所以我才说裸奔 而VLESS + Reality 这种现在流行 且GFW要针对成本会提高很多 流量看起来更像正常网站的 TLS 访问 而且这套东西也算比较成熟稳定了 https://linux.do/t/topic/520757 可以参考这个 魔改协议的话 小众不代表强 异常流量本身就更容易被关注 再加上很多方案缺少安全审计和长期实战 最后可能协议自己先出问题

- ### [现在急求个中转机场 - LINUX DO _202501](https://linux.do/t/topic/357987)
- 直连不一定高延迟哦，专线不过墙，但是入口到出口算上端内延迟有时比直连高

- 看了你很多帖子找到了三个我自己心仪的jc，能帮我做个三选一吗， 跑不跑路无所谓，延迟高低无所谓，只要能有稍微一点的安全即可 
  - 青云梯：96/年，60G/月
  - 肥猫云：72/年，60G/月
  - HK-BEUP:69/年（兑换码优惠），100G/月
# discuss-家宽/住宅ip
- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## [Webshare这个住宅ip质量怎么样，要不要长期持有 _202612](https://www.nodeseek.com/post-1130272-1)
- 常用的就是社媒养号，ai，电商，支付这些风控严格的业务吧，别的我也不知道。总之如果你不知道是否需要家宽，那就是不需要

- 不都是抽卡，抽到不错的可以考虑留，就算是美东也影响不大吧，延迟多二三十毫秒而已
  - 美西洛杉矶到美东纽约 直线距离约4000公里 等于从中国最南三亚到最北漠河了, 差不多得有70ms实际延迟

- ## [webshare的代理如何在苹果手机圈叉这个app上使用 - LINUX DO _202505](https://linux.do/t/topic/683970)
  - 买了 webshare 的代理，用苹果的小火箭导入使用没问题，但要怎么导入圈叉呢，找了个遍没有教程

- 用 socks5
不过大部分都是弄一个 vps 做链式代理

- 就是链式链接，clash 里的 dialer-proxy
圈 X 真他妈杀软 , 一年下来不怎么更新，不更新协议，净圈钱.

- ## [webshare可以访问wise, n26吗 _202606](https://www.nodeseek.com/post-784993-1)
  - 之前用的DataImpulse屏蔽这些金融机构，都访问不了， webshare这家可以访问吗？
  - 我测了确实可以，不过这家IP好脏啊
- webshare说是有审计
但至少我没试出来
随便打开几个美国银行都能打开

- ## 📌 [【已出】 Webshare伪家宽 套餐$8.58/年 250g/月 当前ip质量还可以 _202609](https://www.nodeseek.com/post-908339-1)
  - 套餐 $8.58/年（新套餐已经涨价到$12.6/年）
  - 1 proxy, 250g单向流量/月, 50次刷新/月
  - 一个ip，每月50次刷新机会
  - 刷新的时候可以选ip段和asn，找到好的ip段和asn刷出来纯净的ip就比较容易

- [webshare替代品 - LINUX DO _202506](https://linux.do/t/topic/727471)

- ## [[2026]保姆级webshare家庭IP成品节点从选配到clash配置一站式教程 - LINUX DO _202608](https://linux.do/t/topic/2708515)
  - 在 clash verge 上配置 Webshare 链式代理

- ## [webshare 今天刷干净IP呢 发现降价了？一年的Private档位直接12刀了，老套餐买的贵的直接从新订阅就会退款多付款的到余额了，买的贵的哥们快去从新订阅下退款吧，《已有多人成功可便宜7-8美金》 _202611](https://www.nodeseek.com/post-1040894-1)
  - webshare 今天刷干净IP呢 发现降价了？
  - 原来的价格10个更换IP的Private档位是$16.7美元一年, 现在的50个更换ip是$13.86一年比原来的10个还便宜
  - 现在最低配的Private10个更换IP一年12刀
  - 之前都没12刀了 现在又有了之前Private最低价的就是16.7刀 现在是12.x刀 价格变动有点奇怪 羡慕8刀的我也想要8刀的
  - Private档位降价了，如图演示一样50个ip的比以前10个ip的还便宜，但是Dedicated这个档位根据评论区来看 价格没变动，很奇怪不知道为什么
  - 贵价买的订阅哥们，可以直接去更换下套餐就降价了, 多付的钱会直接退到账户余额

- 他家的ip好像禁了电商平台的，你试试 dashboard.stripe.com 能不能访问
  - 屏蔽了银行支付的有两个一个是gpt的 还有一个忘了 查一下就知道了 这方面是不行了 难受不过支付的也比较少我 影响不大

- 我们的代理服务器限制了对 Stripe 作为目标的访问，包括结账页面以及仪表盘中的账户验证页面。
此措施是应 Stripe 要求实施的；完成 KYC 认证不会解除对该目标的限制。

这个Stripe是肯定屏蔽了问过 然后别的的话
是的——出于安全考虑，我们的代理网络已屏蔽 Stripe 和 Link。针对这些域名的请求无法通过代理，您需要直接连接互联网才能访问它们。
其他网站也可能受到限制，尤其是在轮换型住宅代理上。常见的受限类别包括：
银行和金融机构
政府网站
流媒体平台
票务服务
邮件服务
部分娱乐平台
要查看您的账户中实际被屏蔽的域名：
前往仪表盘：https://dashboard.webshare.io/
打开“统计”→“错误”
点击 forbidden_host 错误，即可查看您尝试访问但被屏蔽的域名。

- 下载带宽在多少

- ## 🐛 [黑五来了有啥家宽值得买的？不想用垃圾webshare了 ban了stripe _202611](https://www.nodeseek.com/post-1067782-1)
  - 搞gpt绑卡都加载不了 气死了 一查才知道webshare ban了支付网站！！！之前都没有的！！
  - 想看看有什么划算一点的能买？proxy-seller? rolaip?

- 动态我有哦 但是我想静态的 挂AI啥的
  - 那就买 Socks 5

- ## [有没有人也用webshare的 _202611](https://www.nodeseek.com/post-1071539-1)
  - 有没有人也用webshare的，我纠结IProyal跟webshare

- webshare我有在用，2-10档的，所有ip我都测过了基本就是伪家宽，欺诈分低的没几个，c端画像普遍50+代理，双isp也就那样，我现在已经吃灰了，刷了几个好ip，留着当一个动态流量ip玩了

- ## [求类似webshare 的商家 _202611](https://www.nodeseek.com/post-1065228-1)
  - 类似的商家 可以买家宽/伪家的 ip 可以免费换的 求推荐 想链式当落地

- 1024proxy、birghtdata、iproyal、onesproxy

- 之前还嫌弃webshare伪家宽ip质量不行，结果现在8刀一年简直香迷糊了

- ## [鸡腿求webshare平替 _202511](https://www.nodeseek.com/post-514696-1)
需要webshare s5代理 平替商家
要求是: 全球随机地区 长效 固定/轮换ip 不限流量 不限连接数
月套餐价格在110刀左右 ip单价0.018刀左右

- 這家不是已經很便宜了嗎
  - 被封两次了
  - 我买的套餐 122.1刀/月 1200ips 高并发 用了几个小时就给我封了 退款了

- ## [webshare替代品 _202506](https://www.nodeseek.com/post-365643-1)
  - webshare 目前新账号已经没有美国代理可选了，虽然之前的账号还有，但是指不定哪天也没了，居安思危，有无大佬推荐一些类似 webshare 这种的性价比比较高的家宽 / 伪家宽代理？

- 可以尝试thordata，高性价比住宅代理，https://www.thordata.com/?ls=lt&lk=nodeseek
  - 账号被ns封了

- 8u年付的是那个plan，我没找到
  - 静态住宅，隐私，250G每月，一个ip，20次刷新次数，其他什么都不要，最后改成年付就是8u一年

- 之前跟风注册的号，今天一看，欧洲没德国，北美没美国了，好多人共享的那个套餐才有

- webshare吗？但好歹也算个伪家宽，很多对于IP有质量要求的他也都能过。不过现在已经买到一个家宽的鸡了，用起来还不错

- ## [webshare里的plan是之前开的9刀一年，会自动续费吗？ _202610](https://www.nodeseek.com/post-975448-1)
- 破案了，没绑卡没开关

- ## [webshare上刷了个ip在iplark 居然是100分，能用吗？ _202610](https://www.nodeseek.com/post-998907-1)
- 以前8美元，现在涨价了，差不多13左右吧
- 需要这么多吗？我看不是4刀左右吗？静态住宅ISP
  - 我是指那个2-3个人共享的，年付13左右

- 华盛顿吗，可能大多数的ip出口都会在洛杉矶吧。然后导致洛杉矶那边很多脏ip反而华盛顿ip不错

- webshare我也买了一个ip在帕洛阿尔托的还可以，不过比你的数据差一点，用了一个月ai和流媒体目前还没问题，其他地方不清楚

- 他家有些 ip 还挺好的，我 claude 出口用的也是他家，现在快两周了还没封

- 我买过，测出来ip无敌，无痕模式下谷歌跳人机，你敢信么。

- 有测过带宽吗？
  - 测过，不固定，最高有200Mbps最低也有几十

- ## [【极高性价比美国静态住宅IP推荐】教程篇 — 如何低成本在webshare屎里掏金 _202509](https://www.nodeseek.com/post-463034-1)
  - 在webshare里，据我目前所知，只有美国的ATT这个ASN适合买。而其他的地区或者ASN的ip，检测结果都是中国红满篇，并不推荐大家购买。
  - 在购买了一个或多个静态住宅以及一定轮换次数之后，才能开始寻找最优ip。（购买的轮换次数指的是每个月都有这么多次刷新的机会）
  - webshare的轮换机制主要是两种，第一个是基于ASN选择，第二个是基于已经用过 已经用过 已经用过的ip段来选择。
  - 这也就是说对于一个新号，想要批量选择某一个ip段的ip，只能先从ASN的摸奖开始。

- 为什么我的asn里没有7018啊摔，是不是买到了假的webshare

- ## [Webshare的美国IP都炸了吗 _202607](https://www.nodeseek.com/post-823934-1)
- AT&T 肯定是真家宽，伪家宽说的是 GTT, NTT, Cogent 这种的

- 这家好用吗？感觉不是独享的ip有点脏
  - 还行，这价格不奢求什么自行车了
- 说不上好用，订阅之后会给你送替换次数。我换了八次才换到一个 AT&T 的，之前的 IP 质量都很拉胯，这个 ATT 的还可以，但是偶尔会连不上，经常会限速
- 现在能刷出ATT了？
  - 我上星期刷出来的，当时数量也不多，估计现在没了
- 好家伙，是一点都不知道，我都用了快一年了，刷了一千多次没刷出来

- 要选的话是选动态家宽还是静态家宽的ip？机房的ip看起来便宜，但算下来还不如入个🐔呢。

- webshare 肯定是伪家宽啊，有的数据库也会识别成机房的

- ## [Webshare 每月仅需5块钱 可以享受 3Gbps带宽的美国家宽 _202512](https://www.nodeseek.com/post-561761-1)
- 注册账户后给的十个随便抽几个都是高风险

- 一个月选抽ip次数选22个ip不会额外加钱
- 50次换IP的机会 帖子测试图是抽了六次抽到的

- 这玩意我去年底就用过了
很早很早开始就有人说过了
每个时间段都有人推这个

这个玩意 确实有质量好ip
一般这种高质量ip都是 那两三个段
你在replace ip 的时候应该发现 能随机 能按照asn能按照ip前缀 去换吧
其实ip前缀就那几个
你多换两下 就会发现好ip就是那两个段
然后 想要更好的ip 就在那几个段里挑几个

没啥讲的 这玩意在论坛都讨论了至少1年了吧
算是伪家宽的 价格低的 一个优解

- 这个还是能刷出好IP的（能过sheerid就算好IP）

- ## [对于ai和谷歌系列而言，webshare和静态家宽 和 各种nat的动态家宽，哪一个好一点？ _202610](https://www.nodeseek.com/post-961322-1)
  - 想找个便宜的落地，问了哈基米，告诉我webshare的更好，但是各大论坛好像都对webshare嗤之以鼻

- 没什么区别，webshare口子小

- 看你的用途，webshare这种也是万人骑，但是速度还没有nat快

- 用大厂ip，claude用aws，gpt用azure，gemini用gcp，一般不咋降智

- Webshare 这种机房池子早被万人骑烂了，喂给 AI 和谷歌动不动就弹验证码或者降智；图便宜省事不如直接找台便宜小鸡挂 WARP 分流，不仅免费还稳得多。

- 真正的家宽就是动态分配的……哪个国家都一样。一般3-7天一轮

- ## [有人用过 webshare 的家宽ip吗 _202412](https://www.nodeseek.com/post-220322-1)
  - 它好像只提供sk5账密，是要通过二级代理才能当落地解锁吗？

- 你的是8.58刀/y吗？会不会中途偷偷给你换ip啊
  - 我是一刀一个月，目前没有中途换过ip，但是这IP刚测下来居然是dns解锁，太逆天了

- 他给的IP是会变的，亲测使用了十几天就失效了，应该是换了一批新的IP，一直需要一个IP的不要用这家了。

- 这家的不算是家宽，预算低的，需要纯净IP的用这家还行。我现在已经换成six家的ATT了。

- ## [佬们，有没有便宜的服务器链式代理webshare家宽 - LINUX DO _202606](https://linux.do/t/topic/2406011)
- 我现在用的dedirock，感觉现在便宜机器基本要被dedirock dedione两个替代了，我就是用的dedirock链式的webshare
- DediOne是不是最便宜12.99刀一年？dedirock好像我看着一年$9
  - 差不多，dedirock我黑五买的$7, 现在应该也是差不多$10，一个月还是断过两次，一个小时都能恢复，不过考虑这个价格也就还好

- ## [想问问IP纯净度问题，以及各类解锁，可以通过"养号"慢慢优化吗？ _202512](https://www.nodeseek.com/post-525591-1)
据我所知，一个IP干不干净，除了脚本测试，就是通过是否跳谷歌验证，能不能解锁一些流媒体，还有几个网站上面标注的欺诈度这些来综合衡量的。
我有个小鸡轻度使用两三年了，邻居估计有一部分是鸡场，IP万人骑的，但是我一直遵纪守法，正常使用(偶尔登录一些有谷歌验证的网站表示存在感)，经过时间的洗礼，它会变得干净点吗？能不能少跳点验证码之类的

- 应该不会，IP论 段
- 按段的，你没招

- 很难变干净。 单靠你一个人的“良好表现”，无法改变这个 IP 的整体信誉。你的个人行为确实是正常的。但是，大公司判断 IP 是否干净，不只看你这一个 IP，还要看它的“出身”和“邻居”。

- 不可能 因为大多数mjj拿到新🐔都会无脑跑脚本 脚本本质就是不停发包污染ip 跑多几次ipqs猛猛涨 xhj007 而且越便宜还有故意送中的或者买来搭一些意义不明的项目或者跑一些恶意脚本 你顶不住mjj之力的

- ## [看大家都在追求干净 IP, 但在日常使用中，脏 IP 也没太多影响啊 _202410](https://www.nodeseek.com/post-184411-1)
  - 之前用了好几年的机场，整天换IP, GOOGLE, X, FB之类也没啥影响呀。
- 日常用问题不大，运营就不行了

- 打开网站就跳cf 验证 一直跳
- 脏ip每次打开ns都跳cf验证挺烦的
- 油管都要验证你是不是聊天机器人

- 那些检测IP质量的网站就是个娱乐罢了，哄傻子的，
大厂都是自建IP库，尤其是谷歌系，你觉得谷歌会用野鸡网站的数据吗，他们连maxmind都瞧不上
整天在叫脏脏脏的人怕是连maxmind都不知道是啥玩意。

- 有区别的，举个简单例子，我用claw的ip登录hytron官网，每3分钟就会自动把我踢出，要重新登录，但是我用比较干净的美国机ip登录，就不会，还有谷歌搜索验证，必应搜索自动跳国内版之类

- 我的几个谷歌账户某次被集体封停，怀疑就是ip的锅
- 你应该吃吃亏 ，封封号就老实了

- 因为mjj做的事本就不干净，再用一个脏ip，这buff就叠得厉害了
比如你说的gmail youtube，正常人稳得一批，但mjj就要被封号
当然，mjj名言，我什么也没做
- 这才是正解，不管是ns还是loc亦或主机bbs或者别的bbs，说真的有些mjj干的事真的摆不上台面，挺难评
- MJJ被封号日常：肯定是IP问题，从不在自己身上找原因

- 有些人买个大盘鸡非要流媒体解锁好

- 因为很多站ip干净了容易过cf盾和google验证码，打开reddit啥也不用登录账号就能直接进

- ## [LayerOne：佛州 1C1G20G，$14.4/年，WOW 商宽 IP _202608](https://www.nodeseek.com/post-871673-1)
  - https://layeronecloud.com/let-promo/
  - 这家也算是老商家了，之前叫 ReviveHost、Pulsar67，最近又改了名，从 2020 年成立到现在。但是一直不温不火，
  - 我之前也短期买过一个月，稳定性还不错，还支持 alipay 对国人挺友好的。
  - 这台机器最大的优势是 IP。不过并不是所有数据库都一致认可的“纯家宽”：IP2Location 仍将其识别为机房 IP，部分数据库也存在滥用标记。因此，更准确的说法是 WOW 商宽 IP，但多数数据库识别为家宽，如果对 IP 质量要求极高建议还是加钱去买真家宽，如果你不太在意延迟且预算有限那这机器还是不错的。
  - 佛罗里达州距离美西较远，美西访问延迟约 70ms
  - 对延迟不敏感的话，比较适合用作美国落地、流媒体解锁或轻量代理

- ## [性价比最高的🇺🇸家宽和伪家宽推荐一下 _202609](https://www.nodeseek.com/post-923003-1)
  - 最好稍微带点优化，实在没有也可以

- 看你怎么定义伪家宽了，这个概念就很魔幻，双ISP非家宽？

- 家宽正常情况下都没有优化的，也不推荐直连。
  - 性价比最高的现在就是诺联家的cox了吧，要求必须是AT&T的话就是aaitr了。

- aaitr: 149/月

- 伪家宽一般都是回程9929优化，反正我觉得只能当个干净的解锁落地机。

另外建议最好也了解一下自己有没有需求，真家宽价格都不便宜。

- 买个代理IP使用链式代理就行了

- 云悠的GTT伪家宽

- Cloudleadinno 伪家宽 3刀一个月 挺好的

- 其实只要不影响流媒体 TK AI 社媒这些使用就行了

- 如果不介意延迟可以看看这家，机器在佛州，现在 let 有活动 15 刀一年 https://layeronecloud.com

- ## [有什么性价比高的us伪家宽 _202609](https://www.nodeseek.com/post-937775-1)
  - 1个月20以内的，真家宽用不起，买个us伪家宽凑活用用
- 诺联 云悠 zoro
- NovixLink的cg20一个月挺绿的
- 我也推荐NovixLink，我自己买的就是这个，20一个月 
- NovixLink（诺联） - LAX-BGP Lite 轻量版
• 1 vCPU 核心
• 768 MB DDR4 内存
• 10 GB RAID10 SSD 硬盘
• 500 Mbps 峰值上行带宽
• 500 Mbps 峰值下行带宽
• 1000 GB 每月双向流量
• 1x 独享美国双ISP原生住宅IPv4
• 测试IP：38.58.108.2
• ☁️ 全球 Tier-1 骨干网络
• ⚠️ 无中国大陆连接优化

ℹ️ 美国 Cogent 双 ISP 住宅 IP 国际带宽 VPS（伪家宽落地）

💰 价格：$4.99 CAD 每月

- 25以内一个月的ntt家宽 怎么样？
LAX ISP Nano
CPU 1核 ｜ 内存 1024 M
硬盘 10 GB ｜ 带宽 1000M
2048G/月 ｜ 超出限速共享 1 Mbps
重置流量 $4.99
IPv4 1个 ｜ IPv6 0个
$71.88/年
USISP-NANO-60 6折优惠码 3.6刀一个月 有测试ip啥的。
下单链接：https://panstar.ai/servers

- ## [ai要不要买家宽的真实体验 _202609](https://www.nodeseek.com/post-921568-1)
个人经历，只供参考
chatgpt claude grok gemini 等主流ai都使用，codex claude 是高频 半年使用机房原生ip vmiss demit 没有任何影响
但确实 网页版chatgpt 最高档pro 从来没成功过
后来需要网页版chatgpt最高档pro，拼了家宽，最后一点拼图就完成了

家宽每月费用增加30-40元，如果不是用网页版pro，干净的机房ip足够用

- 楼主总结得挺对 看用途严不严
codex claude api这些松的 干净机房ip完全够 上家宽纯浪费 就网页版chatgpt pro这种严的注册风控卡机房 才值得上住宅
楼上说得对 机房ip不是没被标记 是标了风险值高 只是那服务现在没严格针对你 一旦收紧或换个严的服务就卡 现在能用不等于永远稳
别一刀切说ai必须家宽或者家宽智商税 严场景住宅刚需 松场景机房够用

- AI我感觉的没必要上家宽，一直一个原生IP，没有发现降智也没被封，用那些什么测试IP的网站测试IP，都说风险值高

- 家宽主要是情绪价值

- IP不是太差就问题不大

- 那种测IP网站给的风险值别太当真，IDC段本身就算扣分项。真卡人的是出口IP在公开滥用库里有没有记录、同段有没有批量注册史，买之前要个试用IP自己查一遍

- 网页版chatgpt 最高档pro。我用大妈，瓦工，zouter还有各种小鸡，从来没有出过问题。除了个别送中的。

- ## [claude的家宽IP一般都是按量还是按月 _202609](https://www.nodeseek.com/post-951970-1)
- pro没那么严格，家宽该封还是封，很多机房IP用着都没事的，没必要非上家宽，心理作用而已，只要ip感觉，足够稳定就行

- 我是AWS日本机房数据中心的，自建，scamalytics.com欺诈评分0

- aaitr性价比最高，自测claude稳定。

- 我用机房IP已经3个月了，Max 5x毫无问题

- ## [开Claude 推荐用什么家宽好 _202610](https://www.nodeseek.com/post-958000-1)
- pro无所谓 风控都说不严

- 我用的六六云，55每月，5X没封过。可能人家cloude看不上

- 我之前搬瓦工开了几个月都没事，用的是iOS美区礼品卡订阅的，现在没开了

- ## [请教大家用Claude是什么线路 _202605](https://www.nodeseek.com/post-730553-1)
- 我个人认为 Claude 完全没必要用家宽，我用的是 rfc jp，max 5x 用了三十多天还活着，已经续上了

- 新人第一课别买lisa，性价比极低，论坛口碑差

- 试试乌龟壳，sg的乌龟壳，跑5个200$。半年了，屁事没有。

- 日本确实不便宜，独享的性价比如boil的家宽，日本的大概98美金一个月起步。所以那些便宜的很多可能分出来N个人用，也可以找找boil日本家宽的车，或者找个台湾的家宽车，毕竟日本到台湾也就30ms，还行
- 你美国家宽成本200人民币一个月共享还是独享？这个价格足以买台湾seednet的独享家宽了，动态IP，那是最干净的

- ## [佬们，推荐一下，有没有适合中转claude的小鸡 _202604](https://www.nodeseek.com/post-685730-1)
  - claude的封号太厉害了，想自建一个，有没有干净一点的小鸡？
  - 我的号已经被封了，一直都是家里和公司自用。估计还是和万人骑机场有关

- 不看IP的，主要是自用不要分享出去，不要接第三方客户端

- 不要登两台电脑 也有概率封

- 支付有问题都是当场封的，第一时间不封就是使用环境有问题

- 我是直接用的中转，用了很长时间，很稳定

- ## [常见各种家宽ipVPS的推荐和碎碎念 - LINUX DO _202504](https://linux.do/t/topic/585764)
US
VICRS
目前我认为最好买到的真家宽，确实真家宽，即使他的 ping0 属性和 ipdata 不够完美 (看起来是 ipdata 和 ping0 自己的问题)，但使用下来体验确实最佳，没收到这个 ip 降智的问题，而且如果整段 ip 送中了还会更换 ip，唯一美中不足的就是 50M 的小口子让人难以下手，其他属性几乎趋近完美，没有什么问题。如果佬友们只想用它看 ai，会是非常好的选择！

qq.pw
新兴夏威夷 oneman 商家，有独一无二的夏威夷家宽 ip，机器性能强劲，ip 质量好，相同价格下口子是 VIRCS 的 8 倍，更有超量停机不限速策略，相当不错。美中不足的是位于夏威夷导致延时会比美西高 60ms，但总体而言物有所值，有需要的可以购买。

sixtynet
一代神机重生归来，ip 质量相当不错，稳定性有待观察，具体可以看测评帖子。

webshare/ip2world 等系列
这类就是专门贩卖住宅代理的，交付形式往往是 socks/http 协议，这类的特点就是 ip 家宽属性很好，但是真万人骑，绝对伪家宽，很多时候不如机房 ip，当然价格非常美丽 (1 刀 / 月)，有需求的小伙伴可以考虑使用。

- ### [【转帖】常见各种家宽（住宅宽）提供商的推荐和吐槽 _202504](https://www.nodeseek.com/post-321780-1)
- 补一条sixtynet这家拿来加速游戏哪怕用沪日专线拉也是半小时一掉线，不晓得是国际优化问题还是本身机子的问题

- 做tk 心思都在生意上，月 200 他们可能也不觉得贵

- 做TK其实只要是干净一些就可以，不需要什么家宽（没有这个属性），原生IP，甚至广播都可以。
这个我实测是对的 直播不知道 养号是对的
我都用几块钱的ip 做了 三十个左右 美区万粉了

- 美区感觉都好贵。。。请问有没有几十块以内能用的？干净原生就好，不用家宽
# discuss-vpn-server
- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## [我是真 out 了，试用 hysteria2 协议，效果简直不可思议 - V2EX _202504](https://v2ex.com/t/1122804)
  - 折腾下自己的 vps ，部署了 hysteria2 ，体验直接炸裂，响应极快，速度直接满上了。
  - 用了一周，白天提升是非常明显，晚高峰还是那样。

- 这个容易被当作 ddos 流量 而且 udp qos 也比较严重

- 流量大了封端口，并且国内 QOS 严重，UDP 不招人待见。

- QUIC 确实很容易被 QoS ，在公司用固定 IP 的专线连 Hy2 的节点都会被电信限速。

- 用免费的谷歌云搭的 hysteria2 ，一直很流畅，直到谷歌发信说疑似 ddos 攻击把服务器给封了

- hy2 一上手的时候确实惊艳，响应快，速度快，但是用久了就会发现，时不时的就连不上了，过一会儿又恢复，很难受
  - 来反馈一下，确实如你所说，容易断，晚高峰也不太行 

- tcp 主要用 vless reality 或者是 stls+ss 这套。

- 这个协议就是利己不利人的，和以前有个 UDP 疯狂发包“改善网络”的很像

- ## [个人用户入坑半年经验总结 _202601](https://www.nodeseek.com/post-593805-1)
- 不知不觉进入NS已经半年了，把自己半年的经验总结梳理一下，供参考。

个人需求：AI，油管和国内被墙的常用网站。

最终选择：一个美西三网优化且解锁较好的VPS，一个一线主流机场。

首先是前者，选择美西主要考虑就是为了AI不降智的问题，而这一条也是很多个人用户入站自建的出发点。AI降智背后逻辑常人不得而知，且没有必要去尝试搞清楚，只要大多数时间不影响自己的体验即可。
但是一定要独享，且AI应用固定使用这一个节点连接。不要乱跳IP，也无需使用指纹浏览器，AI知道你是用的VPN，不需要家宽那种纯净度；
一定要独享，无论是机房还是家宽，你只要分享了，超过一定数量的同IP连接，大概率就会降智，而且拼车这个问题，你是不知道同车的人会干什么，除非认识，否则极度不建议去拼车；
至于选择哪家，这个没有固定的，这个月人少，好了，下个月人多，又差了，只能自己寻找，且最好避开热门线路比如DMIT和搬瓦工这类，家宽的话个人只推荐购买vicrs，且AI应用使用常规付费而非教师、拼车以及学生这类账号；
地点个人建议选择美西。
自建大多数情况是稳定的，和机场在稳定性上个人没有感觉出差别，AI使用VPS解决后，因为美西的VPS确实因为地理位置原因延迟较高，亚太机的VPS价格较高，个人购买的难以和机场质量相比，所以入一个一线机场的基本套餐结合使用，对IP要求不高的时候很好。。选择结合海豚以及毒药网站推荐购买。
另外关于大流量emby的问题，这个对于IP更没有要求了，直接拼车或者买个AWS机场即可。但是近几年来买了很多emby，付费和公益服都用过。常年闲置，还是自己想看什么，去PT找相应资源即可。

买到了VPS以后就别看网站了，这东西初入简单，但是深了以后细节很多，为了追求一点细节提升，成天泡在上面挺浪费时间的。不要在意活动价格，一般也就几十块钱差价。

最后一句话，需要啥买啥。与君共勉。

想了下把搭建VPS的过程发一下。1. 购买VPS。2. 搭建节点，正常机器推荐使用youtube上面的教程。使用s-ui搭建vless+reality搭建，使用v2rayN. Alpine使用一键脚本

- DMIT/搬瓦工+小众VPS，日常常规使用，没有啥问题，家宽需求许多都是一些商家刻意制造紧张氛围，好卖他家的货，一般人根本不需要伪加宽需求，该用啥用啥

- 线路一般和解锁以及 ip 质量不兼得，要想体验好一点减少降智的概率还是配一个冷门的落地就可以，vps+落地来应付 ai 和需要 ip 质量的场景，机场应付大流量场景，落地也不太需要家宽，家宽太贵了，nat 家宽不如干净一点的落地
# discuss-vpn-client-ios 🍎
- ## 

- ## 

- ## 

- ## 

- ## 

- ## [示警想要共享小火箭，需要十分注意安全 - LINUX DO _202610](https://linux.do/t/topic/3071822)
  - 前面在 X 上看了一个开发:ladder: 的，大概意思是现在有一类专门针对数字资产 / 助记词等做定向偷窃的:ladder:。昨天我刷到佬友一个共享小火箭的帖，因为我晚上刚把一个老手机还原，刚好就去尝试一下这个共享。发现这类 ID 关联的都是虚假的小火箭 App，可能就是 X 上描述那种情况。希望佬友们重视自己的数据安全（佬友，可以自行找论坛里发过共享小火箭的帖子，去验证这个情况）

- 还是得认准正常的小火箭是没有中文的，全英文

- ## 🚀 [【苹果id】分享几个能下载小火箭的苹果id分享网站 - LINUX DO _202511](https://linux.do/t/topic/1117211)
  - 部分账号无法登录已被锁，或者登录进去才发现没有shadowrocket
  - 如登录时出现双重认证界面，请点击界面下方「其他选项」-「不升级」。
  - 结论是不如自己买礼品卡, 能长期使用

- 站里搜一下宝可梦，随便注册个号上去，里面也有共享账号，可用性比公开共享的那些好一点

- [桔子小铺 ](https://juzixp.com/)
  - [最新小火箭账号/已购Shadowrocket美区共享APPLE ID账号，小火箭美区账号分享 | 果学坊 ](https://docs.applexp.com/free-accounts/Shadowrocket)

- [免费小火箭美区Apple ID 共享站 - 每日24h更新可用 ](https://id.jincaii.com/)

- [2026苹果ID免费共享，免费小火箭账号分享，iOS海外账号共享/Shadowrocket免费账号 - 小火箭账号购买，美区小火箭 ](https://ccbaohe.com/appleID/)

- [Shadowrocket 基础教程 ](https://pg.xxjiajia.com/)
  - 教程截图详细

- [美区共享苹果 ID | 52ID 苹果共享账号 ](https://52id.org/apple-id-us.html)

- [小火箭共享账号 - 免费Shadowrocket共享账号 | 美区共享Apple账号 ](https://ios.juzixp.com/)

- 
- 

# discuss-vpn-client/clash/v2ray
- ## 

- ## 

- ## 

- ## 

- ## [佬们。我研究了一晚上也没想明白为什么有人用reality偷自己 _202610](https://www.nodeseek.com/post-981759-1)
既然自己已经有域名有证书，直接tls+fallback不就行了，这样起到的作用是一致的呀。

另外，reality的最佳实践是偷邻居大厂对吗，但这样如果对方用了cdn，为了防止被作为跳板，要用nginx做sni分流，但这样分流回落一下似乎又会增加特征。（这里解法似乎就是尽量找没用cdn的，或者直接target他源站，但这种站似乎不好找）。

所以我的问题就是：
1，reality的作用除了假装访问大厂、省的自己配证书和域名等以外，还有别的妙处吗？
2，为什么有人会用reality偷自己的证书，带来了什么好处。

- 就是为了不想用自己证书才去偷啊 
- 大家都在偷的时候，你不偷特征是不是太明显了。偷自己的也是偷
- REALITY的最佳实践是用大厂云藏木于林，而不是用大妈瓦工去偷什么亚麻、CF，还有AMD、苹果、微软这种用全球甚至包含国内节点CDN的

- 方便，而且域名掌握在自己手里
- reality 可以 vision，tls 的好像就没有了。vision 后不用再次二次加密，CPU 占用低很多，测速也能拉很高

- 查你的时候，各项指标完全对的上。
偷大厂有小概率被薅
偷邻居要防邻居突然跑路

- ## i am running https://github.com/MetaCubeX/ClashX.Meta on my macbook, in settting there is a alpha meta core, should i turn it on to use it?
- unnecessary

- using verge.aichorage.de added the overhead of dns.  do you think it is a good idea to use the direct IP ?
- the DNS "overhead" argument is weaker than it looks — and the domain carries a real operational benefit in this repo.
  - mihomo resolves the proxy server's domain once (via proxy-server-nameserver, bypassing fake-ip) and caches it. Hysteria2 then keeps one persistent QUIC connection and multiplexes every new TCP/UDP stream over it — DNS is not in the per-request path. You pay one UDP lookup (~10–50ms) at core startup and occasionally on redial. So switching to the IP won't make browsing faster in any measurable way.
  - `use-hosts: true` is already in the DNS block, and mihomo consults the hosts map when dialing the proxy server too — so you get zero DNS queries, the config still documents the domain, sni and cert validation stay exactly as they are, and if verge ever migrates you just update (or delete) that one line instead of touching the proxy entry. Going fully direct with server: ip + sni: verge.aichorage.de also works, but saves you nothing over the hosts: pin.

- ## [问一下大佬们 安卓现在最好用的代理软件和模式是什么 _202511](https://www.nodeseek.com/post-514353-1)
- 一类
FlClash
全协议支持、分流、相对省电、异常勤快的更新频率，对Meta写法的配置文件可视化适配极佳 仿 Surfboard UI（但功能上青出于蓝），覆写可选项比CMFA少

Nekobox ～自建党/单节点梭哈
全协议支持、稳定、简单易用、链式代理易操作 分流繁琐；UI走经典的Material Design公模风

Clash Meta for Android (CMFA)
全协议支持、分流、更新积极、覆写可选项全、MetaCubeX/Mihomo官方分支 UI一般/交互逻辑不太合乎直觉，对带icon的proxy-group及rule-providers等Meta写法的配置文件可视化效果一般

Sing-box for Android
全协议支持、分流、最强DNS处理、省电优化好、衔接Tailscale内网穿透、更新积极、免费，迭代激进/屎山代码风险小，基本能做到一个配置文件通杀《全平台》 GUI极其简陋、学习曲线陡峭；配置难度高/覆写全靠手搓config.json；迭代激进/旧配置文件可能跨版本不兼容

二类
Husi (虎兕) ～自建党/单节点梭哈
基于sing-box核心，稳定、简单易用、链式代理易操作 新协议、新特性都迅速跟进，纵向对比各平台 App/Core，都属协议覆盖率的前列 分流繁琐，但好在提供 Rule-set 匹配查询功能；UI走经典的Material Design公模风

Exclave ～自建党/单节点梭哈
基于v2ray核心，稳定、简单易用、链式代理易操作 🟢新协议、新特性都迅速跟进，纵向对比各平台 App/Core，都属协议覆盖率的第一！ 分流繁琐；UI走经典的Material Design公模风

Karing
基于sing-box核心，分流规则开箱即用、对新手最友好的sing-box GUI之一，全平台通用 覆写可选项少，最大缺点可能是UI一般！

V2rayNG 自建党/单节点梭哈
基于v2ray/xray核心，最早问世的代理工具之一，成熟稳定、简单易用 分流短板；UI走经典的Material Design公模风；👴🏻老同志App

Surfboard (冲浪板) ✂✂✂ 阉割主流协议
魔改v2ray核心的分流，UI 美观并对 Android 代理工具的审美情趣有极大贡献！ 协议残缺严重(如SS2022/TUIC/Vless-Reality/HY2/anyTLS)，覆写可选项比FlClash少，核心本身已进入👴🏻老同志序列

三类
ShadowSocks-Android 当代代理工具的开山鼻祖（2014.07） ✂✂✂ 阉割主流协议
... 分流短板；UI走经典的Material Design公模风；👴🏻老同志App

InsightBox (原v2rayInsight)
基于v2ray和sing-box核心的分流、简单易用、UI简洁美观 仿Surfboard的UI，v2ray核心本身已进入👴🏻老同志序列

Xray GUI
基于Xray核心，主流协议支持较全 分流短板

Clash Mi
基于Mihomo核心，全协议支持、分流，Mihomo核心的其他优点 KaringX的新开项目

MikuBox for Android 🆕
基于sing-box核心，全协议支持、分流，其他参考Nekobox 从 Nekobox fork 的新项目，其他参考Nekobox

Vproxy 自建党/单节点梭哈
基于Xray核心，颇有想法的三位一体（VPS 节点搭建探针代理客户端），界面美观 较新的项目；分流短板（至少目前如此），导致仅匹配“自建党”的需求

Hiddify 🔴伊朗2024.11拆墙后，已断更
魔改sing-box核心，简单易用，波斯风味app 虽基于singbox但分流短板；因断更已久，anyTLS等新协议支持不足

FlyClash
Mihomo类的另一GUI客户端，界面美观 较新的项目；仍在测试，apk安装包待发布；代码质量遭非议

另类（依赖Root）
Box for Root
一站式包揽mihomo/Clash、sing-box、v2ray、xray等全明星阵容核心库，支持redir/TProxy/TUN等多模式 依赖 Magisk Manager、KernelSU Manager 或 APatch 安装

Box4Magisk
一站式包揽mihomo/Clash、sing-box、v2ray、xray等全明星阵容核心库，支持redir/TProxy/TUN等多模式 依赖 Magisk Manager、KernelSU Manager 或 APatch 安装

Box for Android🆕
从成熟项目Box for Root分支而来，一站式包揽mihomo/Clash、sing-box、v2ray、xray等全明星阵容核心库 较新的项目

akashaProxy 🆕
基于mihomo，支持TProxy/TUN模式 依赖 Magisk Manager 或 KernelSU Manager

Clash MIX 🆕
基于mihomo，支持TUN模式 依赖 Magisk Manager 或 KernelSU Manager

其他
V2ray/V2fly [裸核] ✂ 阉割主流协议 当代代理工具的里程碑（2015.09）
成熟稳定、消耗少 分流很折腾，需要手写定义outbound；跑裸核过于原教旨主义；虽有V2fly团队后继，但协议等跟进缓慢，👴🏻老同志

Xray [裸核] V2ray的演进（2020.11）
协议高大全、性能强 基于该核心的App/插件相对较少，跑裸核过于原教旨主义

Mihomo [裸核] (原Clash. Meta) 社区最活跃的代理核心（2021.12）
协议高大全、易用性高 跑裸核过于原教旨主义

Sing-box [裸核] 正在发展的潜力股代理核心（2022.08）
协议高大全、性能强；极致体验党的福音，哪怕real-ip、哪怕不采用auto_redirect，它仍属迄今"最快国内体感最快国外体感"的唯二方案（另一是爱快/RouterOS虚拟网卡"伪多拨回环"分流方案，体感更极致但也更难部署） 部署对新手不友好；新兴核心的迭代过于激进，尤其1.10.x版本前/后，导致config.json很难向下兼容；跑裸核过于原教旨主义

一些已不再活跃的Apps，不再赘述 🔴已断更

补充：由于全球最大广告公司Google在Android 7.0（2016年8月）后不再允许非官方证书进行中间人(MitM)攻击，其后的安卓系统都无缘像iOS同类型Apps使用MitM去广告等。

- 如果clash系的话，那我只推荐flclash，因为你配置文件里面写的是怎么样的，它就怎么执行。而别的的话，多少会有一点复写，在 DNS 分流这方面的话，尤其明显

- Clash meta在用，主要多节点分流方便，SingBox配置要不停的跟着版本走。其他的不能分流或者不方便。要么就是套壳

- v2rayNG，分应用代理很好用，而且不用管clash系繁琐的配置文件，就直连，黑名单，大陆以外三种模式

- nekobox可以针对不同规则选择不同节点进进行分流
V2rayNG只能选择三种模式

- ## [机场专属客户端的优化真有这么厉害？延迟92ms变7ms - LINUX DO _202606](https://linux.do/t/topic/2415184)
- 我通过cx逆向了，不同客户端请求，返回的地址不一样，而且还有加密

- 选的什么地区啊，我广东连香港也才10ms 

- 两种手段：
  - 开了 unified-delay，这种不算作弊，能达到 7ms 也算很厉害了
  - 测速劫持到机场自己的服务器上，这种纯属作弊

- 两种可能
  - 1. 显示的是你本地到中转服务器/专线入口之间的延迟。
  - 2. 自家的客户端当然想怎么写就怎么写，反正你又感觉不出来
  - 顺便一提，能有7ms那一般是广东到香港的延迟，其他地方做不到

- 92ms为clash 测试的真实HTTP 延迟， 7ms 为客户端测试的到国内中转的TCP延迟

- ## [佬们，mac 用啥代理软件呀 - LINUX DO _202606](https://linux.do/t/topic/2326970)
  - 之前用 surge 然后机场更新了不支持 anytls 换了 singbox，但是配置太麻烦了，又换了 clash verge 但是微信钉钉图片加载不出来也发不出去，佬们有啥推荐的软件吗
- 我用的Clash Verge, 微信发图片很慢需要把ipv6给关了就好了.

- 如果是M芯片的话，就用小火箭吧，简单方便, 小火箭一次付費，用到現在還可以Mac和iOS共用性價比高。

- v2rayn，很好用，之前windows一直用的这个，现在也出mac版本了，和windows上的体验差不多

- surge 6.0版本是支持anytls协议的呢。
- 之前一直都用的surge，但是一直等不到vless，然后ios上转小火箭了，mac上也是转v2rayN
- 我之前也是用的surge，和您遇到了同样的不支持问题，现在用的stash 支持anytls协议，感觉也挺好用

- singbox开源的可以了解一下, 配合guiforsingbox我觉得可以平替surge部分功能

- ## 📌 [各平台代理工具汇总（半年一更） - LINUX DO _202501](https://linux.do/t/topic/375351)
- v2rayn还能自定义分流。。我也是今天才知道
  - 在设置——>路由设置——>预定义规则列表中可以自定义
- V2rayN是真的好用，可惜的是现在不支持Clash内核了，差一点完美

- mihomo内核作为客户端出站协议比其他几家都全面很多，其他客户端需要vless与anytls时需分开使用xray与sing-box

- 
- 
- 
- 
- 
- 
- 

# discuss-vpn-net/proxy
- ## 

- ## 

- ## 

- ## [为什么现在机场都只能使用自己的客户端？ - LINUX DO _202606](https://linux.do/t/topic/2293168)
  - 现在大部分机场都推出了自己的客户端，不能使用第三方开源的客户端如Clash verge，V2rayN …

- 不知道你进过机场群么, 里面几乎24小时都人有抱怨用不了、不好用, 那么多客户端，那么多版本和内核，出问题真的很难去排查, 不如直接打包成一个客户端

- 直接导火索是四月份中转大规模拉闸, 部分机房就是订阅泄露被标记的
  - 根本原因还是自建客户端符合机场主利益，恰好出了事便顺势而为

- ## 🧩 [[网络知识扫盲]网络结构与 VPN / 代理服务区别 - LINUX DO _202605](https://linux.do/t/topic/2152601)

> 文章的图片由AI生成，因为我的visio打不开了，PS、可画又太重，AI太好用了

> 站内最近来了好多新佬，于是根据自己所学和工作内容写一点扫盲贴 

### 碎碎念

很多初学者刚接触网络时，会把“联网”理解成：电脑连上 Wi-Fi（无线局域网），然后就能访问网站。这个理解不算错，但它只看到了最表层。真实的网络访问过程并不是电脑直接和网站服务器通信，而是经过了多个中间环节：终端设备、无线 AP 或交换机、路由器或网关、运营商网络，最后才到达互联网上的服务器

可以先把网络想象成一套“分层的交通系统”。你的电脑、手机、平板就是出发的人；家里的 Wi-Fi（无线局域网） 或交换机相当于小区道路；路由器相当于小区门口的岗亭和出口；运营商网络相当于城市主干道；互联网上的网站服务器则是你最终要到达的目的地。数据在网络里传输，也需要先判断“目的地在哪里”“从哪个出口走”“下一站交给谁”。这也是我们常说的“VPN”“代理”“翻墙”所要解决的核心问题甚至运行时的底层逻辑

一个最简单的家庭网络结构通常是这样的：

在这个结构中，手机和电脑并不是直接连接互联网，而是先连接到家里的路由器。路由器再通过光猫或运营商线路连接到互联网。很多家庭设备里，“光猫、路由器、交换机、无线 AP”的功能可能被集成在一个盒子里（智能家庭网关），所以普通用户会感觉“一个路由器就完成了所有事情”。但从网络原理上看，这些功能是可以拆开的

至于ISP、互联网之间的架构和互联关系，那复杂去了（
以中国骨干网演示，其包含：
包括中国科技网（CSTNET）、中国公用计算机互联网（CHINANET）、中国教育和科研计算机网（CERNET）、中国金桥信息网（CHINAGBN）

具体发展可以看维基百科： [中国互联网骨干网 - 维基百科，自由的百科全书](https://zh.wikipedia.org/wiki/%E4%B8%AD%E5%9B%BD%E4%BA%92%E8%81%94%E7%BD%91%E9%AA%A8%E5%B9%B2%E7%BD%91)

---

整个网络访问的底层逻辑就是：

 **找到目标地址，然后一跳一跳把数据送过去。** 

这里面最关键的几个角色分别是：

 **终端设备** ，也就是你的电脑、手机、平板。它们是发起访问的一方

 **Wi-Fi / 交换机** ，负责把你的设备接入局域网。无线设备通过 Wi-Fi 接入，有线设备通过网线接入

 **路由器 / 网关** ，负责判断数据要不要出门。如果访问的是家里同网段的设备（局域网），比如访问 NAS、打印机、旁路由，那可能还在局域网里转；如果访问的是 L 站、百度、Steam、ChatGPT 这类互联网服务，那就要交给网关往外发

 **运营商网络** ，也就是电信、联通、移动这些 ISP 提供的网络。家里的路由器再往外走，通常就进入运营商网络了

 **互联网服务器** ，也就是你最终访问的网站、游戏服务器、接口服务等

这里有个很重要的点： **电脑并不知道整个互联网怎么走，它只需要知道“下一跳交给谁”。** 
对于普通家庭网络来说，这个“下一跳”通常就是默认网关，也就是家里的路由器。比如你的电脑 IP 是：

```
192.168.31.58
```

而路由器地址是：

```
192.168.31.1
```

那么电脑访问外网时，大概率就是把数据先交给 `192.168.31.1` ，后面的事情交给路由器处理。

在真正访问网站之前，还有一个很重要的小步骤： **DNS 解析** 。

因为人方便记的是域名，比如 `google.com` 、 `bilibili.com` ，但网络设备真正通信时用的是 IP 地址。所以浏览器访问网站前，会先问 DNS 服务器：

```
google.com 对应的 IP 是多少？
```

DNS 服务器返回一个 IP 地址后，电脑才会拿着这个 IP 去查路由表，判断目标是不是本地网段、要不要交给默认网关、下一跳该往哪里走。也就是说，DNS 解决的是“目标地址是谁”的问题，路由和网关解决的是“数据怎么过去”的问题

简单理解就是：

```
DNS：把域名翻译成 IP路由：决定去这个 IP 怎么走网关：负责把数据转发到下一跳
```

所以 DNS 很重要，但它只参与“找地址”这一步，并不等于真正帮你建立了一条到目标网站的通路

这时候就能顺便理解一下早期很多“冲浪姿势”的区别了。最初级的做法，可能只是不用运营商默认下发的 DNS，改成其他 DNS。这个动作本质上只是改变了“域名找谁解析”，比如你访问 `google.com` ，先要问 DNS：这个域名对应哪个 IP？如果原来的 DNS 解析不正常，换 DNS 可能会让你拿到一个看起来更正常的结果（有将DNS解析到中间代理服务器以达成本地不使用代理软件也能访问google的效果，前提是 本机-DNS代理服务器-解析后IP 这条路径没断）。但注意，DNS 只负责把域名翻译成 IP，它不负责帮你把数据送到目标服务器。所以如果后面的路由、连接、策略本身已经不通，那单纯换 DNS 就没用了

再往上一级，就是大家早些年常说的“蓝灯 VPN”这类工具。普通用户会把它统称为 VPN，但从原理上看，它更像是在本机和远端服务器之间建立了一条“中间通道”：你的浏览器请求不再直接走“电脑 → 路由器 → 运营商 → 目标网站”这条原始路径，而是先交给这个客户端，再由它转发到远端节点，最后再去访问目标网站。也就是说，它解决的不只是“域名解析”的问题，而是进一步改变了流量实际经过哪里

所以从低级到高级可以这么理解：

```txt
改 DNS：
只改变“域名问谁解析”

代理：
改变“某些应用请求交给谁转发”

VPN / 隧道：
改变“系统或部分流量从哪条路径出去”
```

这也是为什么有时候换 DNS 有用，有时候又完全没用；为什么有些工具只影响浏览器，有些工具却能影响整个系统。它们本质上动的不是同一个层面：有的动 DNS，有的动应用流量，有的动路由和隧道。理解了这个分层，后面再看 VPN、代理、透明代理、旁路由，就不会觉得它们都是一团胡辣汤了（胡辣汤真好喝吧）

---

说到这里，就可以正式区分一下 **代理**和**VPN** 了。

很多人平时会把这类工具都叫成“VPN”，比如蓝灯 VPN、机场 VPN、科学上网 VPN。但从技术上看，它们未必都是真正意义上的 VPN。有些是代理，有些是隧道，有些是代理客户端加规则分流，有些才是比较标准的 VPN

---

### 网络代理

先说代理。

代理的核心逻辑很简单： **你不直接访问目标网站，而是把请求先交给一个中间服务器，让它帮你访问** 

比如原本访问路径是：

```
电脑 → 路由器 → 运营商 → 目标网站
```

使用代理之后，路径可能变成：

```
电脑 → 本地代理客户端 → 远端代理节点 → 目标网站
```

这时候，目标网站看到的访问来源通常就不是你本机所在的出口，而是代理节点的出口。对用户来说，感觉像是“换了一个出口上网”；对网络来说，本质是请求被转发了一次

常见的 HTTP 代理、SOCKS5 代理、Shadowsocks、V2Ray、Trojan、Hysteria、TUIC 这类东西，虽然实现方式不同，但从大方向上看，都可以理解为： **让某些流量先交给代理节点，再由代理节点访问目标服务** 

所以现在很多代理客户端里面会有“规则模式”“全局模式”“直连模式”这些选项，并且流量出口的IP质量（落地IP）很大程度上（99%都不为过）决定了你访问目标服务器时的“网络质量”，这也是为什么那么多佬买代理服务时写着“解锁流媒体、chatgpt”等标注，并且各个节点、平台的价格区分也很明显，如果落地IP被标记为风险IP，通过这个IP地址访问的请求会被目标服务器拦截

简单理解：

```
规则模式：该走代理的走代理，不该走代理的直连
全局模式：大部分流量都交给代理
直连模式：不走代理，按原始网络路径访问
```

---

### VPN技术

然后再说 VPN。

VPN 的全称是 Virtual Private Network，中文一般叫“虚拟专用网络”或者“虚拟私有网络”。它原本更多是企业场景里的东西，比如员工在家办公，需要访问公司内网的 OA、文件服务器、堡垒机、数据库、代码仓库，就可以通过 VPN 接入公司网络

它的感觉更像是：

```
我虽然人在外面，但通过一条虚拟隧道，临时接入了公司内网。
```

传统 VPN 更关注的是“接入一个远端网络”，而不是单纯帮你访问某个网站

比如公司内网是：

```
10.10.0.0/16
```

你在家里连上公司 VPN 后，电脑可能会多出一块虚拟网卡，然后获得一个公司分配的虚拟地址。之后访问公司内网资源时，系统会把这些流量送进 VPN 隧道

所以 VPN 更像：

```
给电脑多接了一根虚拟网线
```

而代理更像：

```
找了一个中间人帮你转发请求
```

二者都可能改变流量路径，但改变的方式不一样

可以粗暴总结成：

```
代理：重点是“请求由谁代发”
VPN：重点是“设备接入哪个网络”
代理更偏应用层：浏览器、软件、域名、规则
VPN 更偏网络层：虚拟网卡、路由表、隧道、地址池
```

当然，现实中这两个概念经常混在一起。很多所谓“一键 VPN”工具，底层未必是传统企业 VPN，而可能是代理、隧道、虚拟网卡、规则分流混合在一起。用户不关心它背后到底是 SOCKS、TUN、HTTP、WireGuard 还是其他协议，只要能让目标服务访问成功，就会统一叫它“VPN”，我甚至见到过X音、X站上，拿着截图说国家不是禁止VPN吗为什么手机系统设置里有VPN设置，XX品牌是不是有异心（

这就像很多人把所有联网设备都叫“路由器”，但实际里面可能同时包含了光猫、NAT、DHCP、无线 AP、交换机、防火墙等功能，甚至将IPS、防火墙、负载均衡等网络设备统称为“电脑”的行为（毕竟框式、盒式设备，你就说外层那个能不能被叫“机箱”吧）

从工程角度看，最好还是拆开理解：

```
DNS：解决域名到 IP 的问题
代理：解决某些请求交给谁转发的问题
VPN / 隧道：解决流量从哪条虚拟路径出去的问题
规则分流：解决哪些流量直连，哪些流量走代理的问题
旁路由 / 透明代理：解决不在每台设备上单独配置客户端，也能接管流量的问题
```

写到这里，就能解释现在常见的“机场”了

所谓“机场”，一般不是单独指某一种协议，而更像是一种服务形态。它通常包含：

```
节点订阅、链接代理、协议、流量倍率、分流规则、客户端配置
```

用户买到的不是一个“VPN 软件”，而是一组可以导入客户端的代理节点。然后再用 Clash、sing-box、v2rayN、Shadowrocket、Stash 这类客户端进行管理

所以现代机场更像：

```
机场服务商提供节点、客户端负责连接节点、规则决定哪些流量走节点、远端节点负责访问目标网站
```

这和蓝灯的区别在于，蓝灯更像一个封装好的工具，用户只管打开；机场更像一套“节点订阅 + 客户端 + 分流规则”的组合，可玩性更高，但理解成本也更高

最后还要提一句安全和隐私问题

只要你使用代理、VPN、机场、蓝灯这类中间转发工具，本质上都是把一部分流量交给了中间节点。即使 HTTPS 可以保护网页内容不被随便看见，中间节点通常仍然可能知道你连接了哪些目标 IP、哪些域名、连接时间、流量大小等信息

所以这类工具不是“绝对安全”，更不是“完全匿名”。它只是改变了流量路径

通俗点说：

```
不用代理：你信任本地网络、运营商、目标网站
用代理 / VPN：你额外信任了代理节点或 VPN 服务商
```

所以选择这类服务时，风险不只在技术协议，也在服务商本身。来路不明的客户端、奇怪的订阅链接、免费节点、盗版安装包，都可能比协议本身更危险

----

### 代理协议

传统代理协议和现代代理协议

说到代理协议，就很容易出现一个误区：很多人会把“代理软件”“代理协议”“代理节点”“订阅链接”“客户端内核”全部混在一起叫

比如有人会说：

```txt
我用的是 Clash 协议
我买了一个 V2Ray
我这个 VPN 是 SOCKS5 的
我导入了一个机场协议
```

严格来说，这些说法都不太准确，交流、排障时容易造成误导

更准确的拆法应该是：

Clash / sing-box / v2rayN / Shadowrocket：
客户端、前端、内核或规则管理工具

HTTP / SOCKS5 / Shadowsocks / VMess / VLESS / Trojan / Hysteria / TUIC：
代理协议或代理协议族

TCP / UDP / TLS / QUIC / WebSocket / gRPC：
承载代理流量的传输方式或封装方式

订阅链接：
把一堆节点信息打包给客户端读取的配置入口

机场：
提供节点、订阅、流量计费、线路维护的一种服务形态

所以不要看到一个软件名字，就以为它本身就是协议。软件是软件，协议是协议，节点是节点，规则是规则

简单类比一下：

```txt
协议：
规定双方怎么说话

客户端：
负责帮你把话说出去

节点：
负责远端帮你转发

订阅：
负责把一堆节点信息发给客户端

规则：
负责决定哪些流量走哪个节点
```

---

### 传统代理协议

比较典型的传统代理协议有：

```
HTTP Proxy
HTTPS Proxy / HTTP CONNECT
SOCKS4
SOCKS5
```

这些协议出现得比较早，设计目标也比较直接： **让应用程序把请求交给代理服务器，由代理服务器帮忙访问目标** 

比如 HTTP 代理，主要服务对象就是浏览器、爬虫、下载器这类使用 HTTP 协议的应用。客户端不是直接访问目标网站，而是把 HTTP 请求发给代理服务器，代理服务器再去访问目标站点

访问路径大概是：

```
浏览器 → HTTP 代理服务器 → 目标网站
```

如果访问的是 HTTPS 网站，就会用到 HTTP CONNECT。它的逻辑可以简单理解为：浏览器先对代理服务器说：

```
我要连接 example.com:443，你帮我打通一条 TCP 通道
```

代理服务器同意之后，浏览器再通过这条通道和目标网站进行 TLS 握手。这个时候代理服务器更像是在中间帮你“打洞”和“转发字节流”，而不是直接理解里面的 HTTPS 内容

所以 HTTP CONNECT 大概是：

```
浏览器 → 代理服务器：CONNECT example.com:443
代理服务器 → 目标网站：建立 TCP 连接
浏览器 ↔ 目标网站：在这条连接里进行 TLS 加密通信
```

这就是为什么 HTTPS 网站的内容一般不会被普通 HTTP 代理直接看到，但代理服务器仍然可能知道你连了哪个目标地址、什么时候连、流量有多大

SOCKS 代理比 HTTP 代理更“通用”一点

HTTP 代理主要面向 HTTP/HTTPS 流量，而 SOCKS5 不太关心上层到底是什么应用协议。你可以把它理解成一种更底层一点的“通用转发协议”

它不管你后面跑的是：

```
HTTP、HTTPS、SSH、游戏流量、IM通信、其他TCP应用
```

只要应用支持 SOCKS5，或者客户端能把流量转给 SOCKS5，它就可以帮忙转发

所以 SOCKS5 的感觉更像：

```
应用程序：我要连接 1.2.3.4:443
SOCKS5 代理：彳亍，我帮你连
```

它比 HTTP 代理更通用，但它本身并不等于“安全”。很多传统 HTTP 代理、SOCKS5 代理在协议层面并不自带强加密。也就是说：

```
SOCKS5 是代理协议不是加密协议
```

如果你裸连一个不可信 SOCKS5 代理，它能转发你的流量，但不代表这条“你到代理服务器之间的链路”天然就是安全的

---

传统代理协议的特点可以总结成这样：

```
HTTP 代理：更偏 Web 场景，主要处理 HTTP / HTTPS 请求
SOCKS5：更通用，可以转发更多类型的 TCP 流量，也可以支持 UDP 相关能力
优点：简单、成熟、兼容性好、很多软件原生支持
缺点：本身通常不强调加密和复杂网络环境适应能力很多时候需要应用主动支持代理
如果 DNS 处理不当，可能出现 DNS 泄露如果代理链路裸奔
安全性依赖外层加密
```

这里的 DNS 泄露也很好理解

比如浏览器使用了 SOCKS5 代理，但 DNS 解析还是本机自己向本地 DNS 服务器查询，那么就可能出现这种情况：

```
网页请求走了代理
DNS 查询没走代理
```

这样一来，虽然真正访问网站的数据流被转发了，但“你查询过什么域名”这件事，仍然可能暴露在本地网络或运营商侧（ **现在来看，如何解决DNS泄露，也是防拉闸的必要学习内容** ）

所以代理不是只看“能不能连上”，还要看：

```
应用流量走没走代理
DNS查询走没走代理
UDS流量走没走代理
IPv6流量走没走代理
规则有没有匹配错
```

这也是为什么很多人会遇到这种情况：

```
浏览器正常、命令行不正常（chatgpt能打开，但是codex、claude cli、反重力没法用）
网页正常、游戏不正常（同样是chatgpt、google能打开，但是一些国际服游戏没法正常登录）
IPv4正常、IPv6泄露访问网站正常，但是DNS检测不正常
```

因为它们走的不是同一层逻辑。

---

### 现代代理协议

现代代理协议之所以出现，是因为传统代理协议在现实网络环境里逐渐不够用了

传统 HTTP / SOCKS5 的目标很单纯：转发请求

但后来大家需要解决的问题变多了：

```textile
代理链路要不要加密？
移动网络丢包高怎么办？
UDP 应用怎么处理？
多个连接能不能复用？
规则分流怎么做？
DNS 怎么接管？
不同网络环境下怎么保持稳定？
客户端如何统一管理多种协议？
```

于是就出现了很多现代代理协议或协议族，比如：

```
Shadowsocks
VMess
VLESS
Trojan
Hysteria
TUIC
NaiveProxy
```

还有一些经常和它们一起出现的传输或封装方式：

```
TLS
WebSocket
gRPC
HTTP/2
QUIC
Reality
uTLS
```

有的协议不仅用于代理，你也可以在easytier这类软件上看到

这里要注意，后面这些不一定都是“代理协议本体”，很多是传输层、加密层、伪装层或握手特征相关的方案。现实里它们经常组合在一起，所以普通用户会感觉名词特别多

比如一个节点可能看起来是：

```
VLESS + TCP + TLS
VLESS + Reality
Trojan + TLS
Shadowsocks + plugin
Hysteria2 + QUIC
TUIC + QUIC
```

这就像你寄快递：

```
代理协议：包裹里面的内容怎么组织
传输协议：用货车、飞机、轮船还是高铁送
加密层：包裹要不要上锁
规则分流：哪些包裹走哪条线路
客户端：快递驿站和调度系统
```

所以现代代理不是单一技术，而是很多层东西叠在一起，是一种多种技术不断迭代互相承载使用的结果

以已经被揭解剖的 Shadowsocks 为例，它可以粗略理解成一种“加密的代理转发协议”

传统 SOCKS5 更像是：

```
应用 → SOCKS5 代理 → 目标服务器
```

而 Shadowsocks 更像是：

```
应用 → 本地 SOCKS/HTTP 入站 → 本地 Shadowsocks 客户端 → 加密连接 → 远端 Shadowsocks 服务端 → 目标服务器
```

应用本身可能只知道自己在连本地的 SOCKS5 端口，比如：

```
127.0.0.1:7890
```

但后面的加密、远端连接、节点出口，都是代理客户端和远端服务端在处理

所以用户看到的是“我设置了一个本地代理端口”，但实际背后可能是：

```
本地应用流量→ 本地代理端口→ 代理客户端加密封装→ 远端节点解密转发→ 目标网站
```

这也是现代代理客户端常见的工作方式： **在本机开一个本地代理入口，然后把不同应用的流量接进来，再按规则转发到不同节点** 

---

VMess、VLESS、Trojan 这类协议则更多出现在 V2Ray / Xray 生态中

可以非常粗暴地理解：

```
VMess：早期 V2Ray 生态中常见的代理协议，有自己的认证和传输设计
VLESS：更轻量的协议设计，本身不负责加密，通常依赖 TLS、Reality 等外层安全机制
Trojan：设计思路上更接近“跑在 TLS 里的代理协议”，经常和 HTTPS/TLS 场景一起出现
```

所以它们看起来更复杂，但也更适合现在这种复杂网络环境

---

Hysteria 和 TUIC 这类协议，经常会和 QUIC、UDP 联系在一起

传统代理很多是基于 TCP 的，而 TCP 在高延迟、丢包、跨境链路、移动网络切换等场景下，体验可能会比较差。QUIC 基于 UDP，在连接迁移、拥塞控制、弱网恢复等方面有自己的优势

所以 Hysteria / TUIC 这类协议的目标，往往不是单纯“能不能代理”，而是更关注：

```
高延迟环境下的体验丢包环境下的速度
UDP应用支持移动网络切换连接恢复能力
```

这也是为什么有些人会觉得：

```
同一个节点，某些协议看网页差不多
但看视频、打游戏、跑大文件、移动网络下体验差很多
```

因为协议本身、传输方式、拥塞控制、服务端线路、落地 IP、运营商路由，都会影响最终体验

不要把所有问题都归结为“节点好不好”，也不要归类于某机场好不好，补药迷信单一节点口牙！

实际影响因素很多：

```
本地网络质量
本地运营商
中转线路
远端入口
落地出口
目标网站
代理协议
传输层协议
客户端实现
规则匹配
DNS
策略
```

其中任何一层拉胯，最后表现出来都可能是笼统的：

```
慢卡打不开能打开但加载不全网页可以，APP不行
白天可以，晚上不行
手机可以，电脑不行
```

网络排障永远是分层看，不要一上来就玄学

题外话：如果佬想测以本地网络出发，看代理质量的方式，可以看我这个帖子： [[开源][图一乐] 代理拔线？以本地网络环境给代理订阅做个体检 - LINUX DO](https://linux.do/t/topic/2046076)

---

不过也不要把“现代协议”神化。

不是说协议越新就一定越快，也不是名字越花就一定越稳。

很多时候，真正决定体验的不是协议名字，而是后面的线路质量和落地质量。

比如：

```
一个普通协议 + 优质线路 + 干净落地IP
可能体验很好
一个很新的协议 + 烂线路 + 风险落地IP
照样打不开、很慢、被风控
```

这也是为什么很多机场会强调：

```textile
入口线路
中转线路
IEPL / IPLC
BGP
CN2
CMI
落地地区
原生 IP
流媒体解锁
ChatGPT 解锁
倍率
```

---

还有一个常见误区： **代理协议不等于匿名协议** 

很多人会觉得用了代理之后，自己就“隐身”了，甚至跑去X和reddit键政，更有甚者在国内实名制平台挂个代理就开始大扯特扯，这是我不理解的

代理最多改变的是访问路径和出口地址：

```textile
目标网站看到的是代理节点IP
不一定直接看到你的家庭宽带IP
```

但这不代表你完全匿名

因为中间仍然有很多角色可能掌握不同信息：

```textile
本地网络：
可能知道你连接了某个代理节点

运营商\云服务商：
可以对流量进行长期监测、解包解封装、监控流量去向

代理服务商：
可能知道你的账号、连接时间、流量大小、目标连接信息

目标网站：
知道代理出口 IP、浏览器指纹、登录账号、行为特征

客户端软件：
如果来路不明，本身也可能成为风险点
现在很多机场趁机推私有协议闭源客户端
不排除打算跑路前收集一波用户信息卖了的可能
```

- ## [国外30T数据传输到国内，有什么好的办法？ - LINUX DO _202605](https://linux.do/t/topic/2131246)
  - 国外买的业务数据，需要传输到国内本地，30T左右的数据，实际情况是直连下载只有几K的速度，用VPN会快但这个流量费肯定很夸张，是否有免费或低成本的解决方案呢？

- 物理传输啊，直接使用最本质的传输方式，发个国际快递
- 最快的就是物理硬盘， 走DHL很快的
- 30T除了物理传输我想不到任何其他快速传输的方式，建议买机械硬盘，然后飞机飞过去然后再飞回来
- 联系对方硬盘打包数据，然后联系物流给运过来吧，让物流顺便解决海关问题。只靠网络传输不止流量，高带宽专线也够贵的，况且30T得传到什么时候去了
- 当地买硬盘，快递寄回来，然后再卖掉，说不定还能挣一笔 
  - 关税警告
- 买个30T以上的磁带， 然后存在磁带里面打包寄回来。
- 可以直接硬盤郵寄，或者上大內存vps做中轉分批 transfer

- 买个阿里云国际的服务器，高带宽，通过服务器中转回国内。也可以通过谷歌网盘啥的，或者看看国内大厂提供的国际网盘服务。

- 👀 网盘长时间大流量也容易被运营商ban
  - 最合适的只有买四张16T的hc550，二手价格大概1-2k
  - 数据存两份，分两个快递发回来。
  - 回国以后再把四张hc550折一点价出掉，这个型号nas佬很乐意收

- 不着急的话可以用OneDrive分批次传输呀
- 买个onedrive？ 搭配世纪互联？ 他们应该有内网 我记得内网传输很快
  - 就算是会员，他家一个账号，流量也限制200g还是500g来着，超过一定流量之后，速度就限制死了，还有可能直接封号

- 之前通过aws 进行数据传输3t差不多花了1天

- 30T的vpn也没多少钱吧, 机场或者10刀左右好像也有无限流量的机子甚至cloudflare搭建一个还能免费.200兆的话10来天就行吧, 快一点500兆的话甚至几天就行

- 有个方法 开google的那个30t，然后webdav绑定到koofr，下载速度不算太慢，可以不用梯直接下载。
- 上传谷歌盘, 买个会员2T, 分卷压缩, 1G一个包, 弄程序自动上传下载

- 两边安装tailscale/zerotier 等局域网组网工具，然后传输试试，运气好能直连的的话速度会快很多，不能直连走中继的话也可以试试搞个云服务器做中继，然后限速跑(防止超过服务器月流量限制)

- 30T其实不多啊，刷PT的谁不是几百T起步，30T可能半个月就能拉回来了

- 节点的话其实用DO也不是很贵，找个10水滴的号直接就能跑60T了

- 我记得曾经有天才上传到 npm 服务器上
- npm不好搞了，我之前传了几十t全给我删了

- 30TB真不算多，大概不到100Mbps全速跑一个月的数据量。找一个活多个速度还可以的服务器做中转，完全可以的。

- 
- 
- 
- 

- ## [自己搞定了动态家宽，只有垃圾VPS成本，想赚钱却没这个胆 - LINUX DO _202605](https://linux.do/t/topic/2126280)
  - 最近这段时间一直在研究家宽，现在弄好了，成本只有垃圾vps的成本（有一定内存要求），支持多个国家节点，我看家宽都卖的挺贵的，想用来做副业赚点，但看了一下有法律风险，奈何胆子太小，不敢弄了，还是自用算了
- ping0 不准的，也就给小白看看，可以用 ipinfo 看看，出口是不是被标记成 VPN 了
  - https://ipinfo.io/47.149.27.10

# discuss-vpn-crawler/pooling
- ## 

- ## 

- ## 

- ## 

- ## [请问用来爬虫的免费或者便宜的代理IP都是哪里搞的？ - LINUX DO _202606](https://linux.do/t/topic/2493822)
- 网上搜一下动态IP代理池应该都是吧，一般用隧道代理比较多，安全

- 免费的很早之前都没了，现在国内代理都得实名才行
# discuss-vpn-checking
- https://github.com/xykt/IPQuality
  - bash <(curl -Ls https://IP.Check.Place)
    - 直接检测默认项目
  - bash <(curl -Ls https://Check.Place) -I
    - 交互式检测， 先选择项目， 再检测
  - 支持OS/Platform：Ubuntu | Debian | Linux Mint | Fedora | Red Hat Enterprise Linux (RHEL) | CentOS | Arch Linux | Manjaro | Alpine Linux | AlmaLinux | Rocky Linux | macOS | Anolis OS | Alibaba Cloud Linux | SUSE Linux | openSUSE | Void Linux | Windows (via Docker)

- https://github.com/lmc999/RegionRestrictionCheck
  - bash <(curl -L -s check.unlock.media)
  - 纯 bash shell 实现的流媒体检测功能，可免 ROOT 执行，支持多个平台。可用于批量测试多个地区的流媒体网站解锁情况。
  - 带有 bash 环境的任意 Unix 或类 Unix 操作系统。 例如：Ubuntu 16+, Debian 10+, RHEL 7+, Arch Linux, Alpine Linux, FreeBSD, MacOS 10.13+, Android (Termux), iOS (iSH), Windows (MinGW/Cygwin), OpenWRT 23+ 等等。

- ## 

- ## 

- ## 

- ## 

- ## [youtube和google被送中有哪些问题和解决办法 _202502](https://www.nodeseek.com/post-272343-1)
- 鉴别IP是否被送中方法：
（1）直接打开www.youtobe.com/red，若提示 有图比 Premium在您所在的国家/地区尚未推出, 则IP被送中。
（2）在vps上使用流媒体检测脚本:bash <(curl -L -s check.unlock.media) 选择 跨国媒体检测 如检测结果为：有图比 Premium: No(Region: CN)则IP被送中。

- 
- 

# discuss-vpn-ip
- ## 

- ## 

- ## 

- ## 

- ## [目前最客观准确的查询【IP质量】的网站是哪个？ _202610](https://www.nodeseek.com/post-988616-1)
- 我写过一些测试和介绍
ippure.com 最强大准确，功能全面，如果只推荐一个，用这个
ipsuper.com 最近越来越喜欢用，最好用的多个数据库并行查询
iplark.com 想看下c段有没有丧心病狂的邻居时查一下
其他的套壳网站、ai水货等牛鬼蛇神不看了，浪费时间

- 分数意义不大，重点看使用体验上
ipinfo.io
ip2location.com
ip.net.coffee 检测cloudflare自动验证

- ## [瓦工的IP，这个月被block了2个了 - LINUX DO _202606](https://linux.do/t/topic/2491055)
- 考虑一下是不是协议出什么问题了，被防火墙探测了之类的
  - trojan go utls 之前用了4年都没有问题。
- 现在都是vless+reality或者hy2，应该是协议问题，老协议容易被识别

- 大概率是协议问题，5月份的时候我的瓦工也被封了，关机2星期，神奇放出来了，立马换协议，一直活到现在

- 我一直都是reality，半年多被噶了四五次。跟啥协议没关系，跟流量特征有关系，大流量，长连接，啥协议都不好使

- 如果有备用，建议放置一段时间，我的月初被墙，月中放出来了。和dmit一起放了

- 我的瓦工block了1-2周就自动放出来了，没必要花钱换ip，找个备用的顶着就行了，比如坛里的宝可梦

- 你找那些支持OpenStack的API的自管理的服务商，直接通过API换IP地址，反正是按量收费的，更换不收钱，不用发工单。甚至可以一台便宜的VPS机器带几十个IP地址冲浪。

- 建议不要使用通用协议 另外 合适的话 不要用瓦工 实在是太热门了

- 我就用的hy2，昨天下午刚被ban
# discuss-bandwidth-telecom
- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## [短租拉宽带不划算，如何解决租房上网问题 - LINUX DO _202607](https://linux.do/t/topic/2660485/13)
- 我想过以下几个：
  - 随身 wifi，即物联网卡，但是楼主在 11 楼住着，而且以前在其他城市也用过一次（信号很不好，所以对随身 Wi-Fi 的印象很差）
  - 拉宽带，安装费 100 元，套餐，几十，感觉是最稳定的，但是不到 3 个月我觉得太不划算，以及还要新办理当地的手机卡
  - 问邻居要 wifi，总感觉不太好，因为毕竟是隐私。如果有人问我我自己可能也不愿意给。
  - 试过用密码本破最近的信号较强的 wifi，可惜技术有限，没破开

- 坐标广州番禺，用蜂窝数据两年多了，说下我自己用过的设备和成本：
4G 随身 WiFi：华为随行 WiFi 5，配套天际通联通 4G。设备 100 多，性价比低，而且广州很多地方 4G 网速上不去，体验一般
5G RedCap 随身 WiFi：飞猫 M7 PRO，设备 60 多。设备有限速，表现不如 4G
5G 随身 WiFi：影腾 5G 设备、中兴 U30Air、中兴 F50、飞猫 U20 旧版（F50 换壳）。设备价格从 100 多到 400 多，上面提到的设备都不支持载波聚合，网速表现和延迟与不支持载波聚合的手机类似。不过这类设备发热比较大
热点机：魅族 21 PRO，支持载波聚合和 5GA。设备 2899。信号好的情况下可以跑满卡的上限，只开热点发热很小，续航也足够，目前出门主力用
5G CPE：鲲鹏无限 NBCPE，设备 1700。表现和魅族 21 PRO 差不多，家里网络基本由这个 CPE 提供
总结：如果预算充足直接上 CPE 或者中兴华为支持载波聚合的随身 WiFi，钱到位了体验不会很差。如果预算不足最低限度也要中兴 U30Air/F50 这类设备，不然还不如直接拿手机开热点。另外广州这边体验下来比较适合移动卡，联通电信表现差一些。看佬后面要去西安，我去年刚好去过西安出差，那时候用的联通卡体验也可以

- 租有宽带的房子或者买流量卡

- 万能钥匙试过了，不太行。十一楼连不到餐馆

- 闲鱼或者小红书，租一个当地人的。我在南宁就是这么搞的（找装宽带的那些人，他们手上就有）。

- 流量卡速度快还便宜，就能一直用了，直接淘汰本机的流量套餐了 ，当然你觉得每天手机热点不方便也没辙了

- 网络好的话可以考虑使用 CPE，方便携带的话就买随身轻巧的如中兴 U30，只在租房用的话就买烽火那种电源式的（海鲜市场很多），但是现在的物联卡资费都比较贵了，也不好获得，很多都是卖设备附赠卡的

- 我试试用我的大流量广电卡测测，最近使用下来，感觉是每秒 4MB，还是可以用的。

- cpe 设备吧，最近用了一下，延迟和手机差不多，但是比手机热点更稳定，波动小。不要买那种内置卡的（他们的套餐用到一定流量都限速），买插自己卡的

- 5g 壳应该是最便宜的能用 5G 的设备了，可以买改好的加电容的，还需要一个带 usb 口的路由器才能发射 wifi，几十块钱的 7621 或者 7981 或者 ipq6000 都可以，要不然只能有线用，速度最多能跑 300 兆左右
  - 华为以前做的一个手机壳，闲鱼搜:“5g 通信壳”

- 咸鱼不好退货

- 可以闲鱼找那种进别人无限流量卡的共享群，短期应急使用也是可以的

- 目前我在用的是，烽火 5G CPE pro2, 外加一个双不限电话卡，不限量不限速，

- 我是有流量卡的，但是设备比较多，2 个人用。所以信号放大是个必需品

- WPS，本意为了保护 WiFi 网络安全，省去输入加密秘钥（现在俗称的 WiFi 密码，实际是通信秘钥）。所以，搞了一个两套简易的 WiFi 秘钥握手配对方式。一个是按路由器的 WPS 按钮，一个是使用 8 位的 WPS PIN 码。 但是，八位的 WPS PIN 码是固定的，而且是 4+3+1 的设计，前 4 位一校验，中间 3 位一校验，最后一位作为通信校验码，由前七位算出。所以，完全可以暴力破解 WPS PIN 的那 4 位和 3 位，和路由器握手，路由器给你发秘钥。 一般，手机搜索 WiFi 时，支持 WPS PIN 的会独立标准。十年前我大学搬宿舍后，下楼吃个饭的功夫，破解了隔壁密码。熬到第二天装宽带。（近十年基本看不到开启 WPS PIN 的路由器了。）

- 其实能刷 OP 的路由器不便宜的。这样整下来不如直接上个随身 wifi 或者 cpe（1700 太贵了）

- 随身 wifi 都是使用的内置的物联网卡，虽然套餐说的是一个月 xxxG 的流量，但是基本上都会出现使用一定量 / 一段时间之后开始限流的情况。所以现在大家基本上都转用 cpe / 手机热点 / 通信壳 + 大流量电话卡了

- 树莓派有 wifi 模块。我一直拿来在用。

- ## [在深圳城中村被宽带垄断的3个月经历 - LINUX DO _202607](https://linux.do/t/topic/2541119)
- 深圳没有经过房东直接拉网线的直接被剪也是正常的
  - 对带宽要求高的实在不行换地方租房. 不想被限制可能只能选择买随身wifi 或者 cpe这些.
  - 你这算啥 我同事在龙华村里, 房东提供网络一个月几十块钱, 这种其实就是房东拉了一根 整栋楼一起用, 人一多卡的要命.

- 看的力竭了，我还是推荐烽火CPE，深圳的城中村大部分都是垄断的，没有办法。
  - cpe 需要自己买卡。 很保值，甚至有时候都成了理财产品，不需要了可以直接卖出去。 第二个优点是 你出租屋搬家不受限，直接带走就是了。
- 我也了解了相关的cpe，发现设备钱很贵，每个月套餐也贵，每日还限速50GB，综合看下来性价比不是很高，我想着搞个大流量套餐，到时候搬家得了，就没有办理，还是感谢佬的推荐

- 我也买了烽火CPE， 稳的一批，用的电信流量卡，29块一个月，205G流量。平常上上网，看看综艺，足够了。

- 用了好几年5g cpe了，当初1600买的华为智选的H155-381，搞了个年付799每月2000g的物联卡，稳定用了两年多了，之前在上海租房的时候测速跑到过110mb/s，现在在北京这边测速在20mb/s到60mb/s之间，玩游戏延迟30ms到50ms之间最高跑到过100ms出头，主要还是看附近基站。
  - 前段时间同事租房拉不了网线找我咨询，看了一眼那个物联卡现在已经绝版了，现在新卡799降到每月1000g了，最近好像加强物联卡管控了，能办宽带最好还是拉网线。
  - 如果真要上cpe一定要买散热好的，有些体积小的机器发热很恐怖，点名F50夏天直接烫手，很多玩F50的佬都自己加风扇diy散热模块。

- 现在物联卡真不行了，比较大的比如中兴也只能每日50g。临时下载个东西都不够用。

- 拉不了线可以走无线宽带嘛，就是比较费心理性价比不高，运营商农村有承包合作社我是知道的，没想到城中村也有
  - 这个我也问过电信客服，客服说必须房东同意才可以，我说房东同意，客服又变口说，需要整栋楼的房东同意，因为无线宽带实际上是电信排线到楼内的一个设备，这个设备当Wi-Fi我们接入来使用，这个方案在我这的城中村是行不通的，没那么多房东同意

- 深圳政府在2023年推出过急先锋破除城中村宽带乱象的行动，只能说城中村情况太复杂了，执行起来阻碍太多

- 是的，我在宝安的城中村也一样。网络卡死，整栋楼用一条线，每月还要 80块。城中村楼密集，联通和电信的信号也卡死，难以相信在深圳城中村开5G刷视频都经常卡。感觉随身WiFi在城中村信号也不会好，cpe就不了解

- 我这里城中村想办什么办什么，虽说2楼确实有个贴纸写不准私自拉宽带，只能打电话xxxxx, 但我问了管理员（楼长）说不管，想办什么都行，剪宽带是违法的他们不干

- 以前广州也是这样，只能接二手网，不过便宜是真的便宜，就是经常掉。后面直接整改了。没想到深圳还这么离谱。

- 外地人才知道有大习宽带这种 真黑心啊
# discuss-gfw-clash
- ## 

- ## 

- ## 

- ## 

- ## default clashx port should be 7890, why does it change to 7893?  in clashx meta settings ui, the proxy port 7890 input box is gray, api port input box 9090 is also gray. is there any problem with clashx meta on my mac?
- Why the port boxes are gray? That's by design
  - In ClashX Meta these fields are display-only — the ports come from your active profile's YAML config, not the UI. Your current state confirms it
- Where 7893 actually came from 
  - You have multiple proxy apps installed
  - Earlier, /Applications/ClashX.app (the original, non-Meta one) was running, picked up that profile's port, and set the macOS system proxy to 7893 (which scutil --proxy confirmed)
- Since then, the original ClashX quit and ClashX Meta restarted (its logs show restarts at 03:55–03:57); it's now listening on 7890/9090 as root (my earlier lsof checks missed it because non-root lsof can't see root-owned sockets), and system proxy is back to 7890.
  - Quit and ideally remove the old original ClashX app (and consider cleaning up the leftover ClashX Pro / Clash Verge Rev services too — I saw a verge service daemon still registered with ports 7897-7899/9097). Running several proxy apps means whichever launches last rewrites the system proxy port, and anything hardcoded to another port (like git was) breaks silently.

# discuss-cdn-cn
- ## 

- ## 

- ## 

- ## 

- ## [好像 EdgeOne 的国际链接也很差，回源 DediRock 洛杉矶的 IP 网页都打不开 _202610](https://www.nodeseek.com/post-975539-1)
  - 好像 EdgeOne 的国际链接也很差，回源 DediRock 洛杉矶的 IP 网页都打不开, 网页访问速度甚至不如 Cloudflare
- EdgeOne走Tier-1的，CF有国内运营商私有Peering，比不了
DediRock到EdgeOne回程也是Tier-1

- 只能亚太用用

- 国际 CDN 只认准 Cloudflare
# discuss
- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## 一个游戏: 搭服务器扛流量，有点像塔防。你要摆 Firewall、CDN、数据库、缓存这些，把各种请求接到正确的地方。
- https://x.com/7qD1aFUQaw41485/status/2078004343933190408
  - 流量会越来越多，还会有 DDoS，接错了或者容量不够就会挂。声誉没了或者钱烧光了就结束。
  - https://github.com/pshenok/server-survival
  - https://pshenok.github.io/server-survival/

- ## [记录第一次感受到了“树大招风”的含义 ](https://linux.do/t/topic/1180587)
  - 2025.11.12 我们刚刚上线我的 DMIT 机器 4 小时内给恶意刷流（1T 瞬间蒸发）
  - 要知道，风佬把我机器都接入了家宽（限速 50mbps），根本不可能跑出这种速度！（5201 端口是机场后端开的测速端口）借由此我把我所有的机器开启了 ufw，fail2ban，禁用 root，密钥登录…
  - 2025.11.17 一个下午 3 台机器给墙，1 台机器 7.5T 流量给刷空。

- 要是不设置超量警报，估计都要被寄账单了，啥人干的离谱

- 那肯定是二次分发了

- 没有反薅能力，不要尝试做公益

- 公益机场动了机场主蛋糕，肯定会被往死里打

- 那些人干啥能刷这么多流量的
  - 恶意测速，就针对某台机器。
- 什么也没有干，就是恶意测速，拿的国外肉鸡
- 还是的加 cdn 或者代理，隐藏真实 ip 才行，测速太耗流量了

- 这是怎么做到的，每个人都是限制流量总数的，总不会有人开了几百个号一起去刷流量吧，太离谱了

- ## 对比不同平台 serverless 的结论出来了，有点出乎意料。同样 hono 写后端，开发部署速度、性能、成本最优都是 AWS Lambda。
- https://x.com/zhdsuperman/status/1904070505583563070
  - AWS 的方案是一开始最不愿意用的，结果用 CDK 编排技术栈上线速度超快，控制台都不用打开域名、证书、DNS 解析都自动配完了。
  - 使用 CDK 前提要熟悉 AWS 各种服务。

- lambda 性价比这么高吗？
  - vercel 的函数计算背后就是 aws lambda。

- 也应该是对比AWS GCP Azure. 过来人经验，不要被cdk拴死，直接上terraform
