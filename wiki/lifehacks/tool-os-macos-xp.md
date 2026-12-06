---
title: tool-os-macos-xp
tags: [macos, usage-xp]
created: 2023-07-23T07:04:54.591Z
modified: 2023-07-23T07:05:19.441Z
---

# tool-os-macos-xp

# guide

- pros
  - app store资源多, 易盈利, 商业软件丰富

- cons
  - ulimit难修改
  - mac的蓝牙配对很难用，连不上iphone
  - 修改定位/模拟定位困难

- mac-shop
  - [MacRumors Buyer's Guide: Know When to Buy iPhone, Mac, iPad](https://buyersguide.macrumors.com/)
# usage
- clean-mac
  - 清理空间很有用的工具 onyx, 在没怎么清理 `~/Library/Caches` 文件夹的情况下都能释放大约6GB空间
  - ~/Library/Application Support/Google/Chrome/Default/Service Worker/CacheStorage

```sh
npm cache clean --force
# verify that the cache has been successfully cleared
npm cache verify

yarn cache clean --all

pnpm store prune

# removing all entries or those linked to specific packages
uv cache clean
uv cache size

# clean global cache(~/go/pkg/mod)
go clean -modcache
# clean Build Cache(~/Library/Caches/go-build)
go clean -cache

# automatic daily cleaning, 仅支持nightly版本
cargo clean gc

```

- https://github.com/vashpan/xcode-dev-cleaner
  - Xcode could store tens of gigabytes in ~/Developer folder. 
  - DevCleaner gives you an easy way to inspect auto-generated files and clean them if necessary. It could also remind you about scan after a while.

## macbook

- mac-apps-loved
  - pkg-manager: homebrew, cork
  - apps: localsend, 有时发现不了设备, 可能是网络问题而不是软件问题, 临时方案是使用其他wifi或手机热点网络作为wifi来传输数据

### hotkeys

- cmd + tab 切换程序时，松开tab然后按Q(cmd+q)，可退出程序
  - 此时可恢复隐藏窗口的app
- Command-H：隐藏最前方 App 的窗口。
  - 要查看最前方的 App 但隐藏所有其他 App，请按 Option-Command-H。
- Command-M：将最前方的窗口最小化至程序坞。
  - 要最小化最前方 App 的所有窗口，请按 Option-Command-M。
  - 此时 cmd+tab 无法恢复
- 最大化当前窗口没有快捷键
  - fn+f 可全屏当前窗口
  - Control-Command-F 全屏
  - [Keyboard Shortcut to maximize a window? - Ask Different](https://apple.stackexchange.com/questions/421443/keyboard-shortcut-to-maximize-a-window)
  - [How do you maximize windows in MacOS? : r/MacOS](https://www.reddit.com/r/MacOS/comments/15t7gdc/how_do_you_maximize_windows_in_macos/)

- open settings
  - alt + f2

- 截屏 cmd + shift + 3/4
  - 📷 截指定窗口 cmd +shift + 4 + space
- Option-Command-Esc：强制退出 App。

- 回到桌面 四指抓拢手势
  - cmd + f3
  - fn + f11

- Command-W：关闭最前方的窗口。 
  - 要关闭App 的所有窗口，请按下Option-Command-W

- 类似win的delete键向后删，fn + backspace

- 按住Command，可以选择并移动顶部菜单栏图标

- [Mac新手使用技巧——设置Finder(访达)快捷键](https://blog.51cto.com/u_15127651/4081089)
  - 系统偏好设置，点击键盘，快捷键选项卡，在左侧找到聚焦，看到右侧的显示访达 cmd+opt+space

- [Mac 键盘快捷键 - 官方 Apple 支持 (中国)](https://support.apple.com/zh-cn/102650)
- [Use Multi-Touch gestures on your Mac - Apple Support](https://support.apple.com/en-us/102482)

- a11y
  - 在zoom可打开按住 Control+向上scroll， 向下scroll可恢复

- [How to set a keyboard app shortcut on macOS (along with submenus)](https://woorkup.com/keyboard-app-shortcut/)
  - Edit->Paste From->Rich Text
  - You have to add `->` without any spaces in-between the menu title fields.

- [Have your Mac speak text that’s on the screen - Apple Support ](https://support.apple.com/guide/mac-help/have-your-mac-speak-text-thats-on-the-screen-mh27448/15.0/mac/15.0)
  - To have your Mac start speaking, press the specified keyboard shortcut (the default key combination is Option-Esc). mac内置的tts语音很差
  - 欧路词典内置的朗读更好用 cmd+shift+s

- [How to Toggle WiFi On and Off with a Keyboard Shortcut on Mac _202502](https://www.wikihow.com/Toggle-WiFi-On-and-Off-with-a-Keyboard-Shortcut-on-Mac)
  - 基于 automator-quick-action(run-shell) + 自定义快捷键实现

```sh
# get the number that shows the WiFi
networksetup -listnetworkserviceorder

# run shell
networksetup -getairportpower en0 | grep "On" && networksetup -setairportpower en0 off || networksetup -setairportpower en0 on
```

### finder/files-explorer

- 显示Finder/访达: cmd+option+space
  - Command-N：打开finder新窗口
  - Command-Shift-N：在“访达”中创建一个新文件夹
  - cmd+[/]是后退或前进上一个文件夹

- 唤起finder cmd + opt + space
  - 进入Download, cmd + opt  + L
  - 进入Documents, cmd + shift  + O
  - 进入Home, cmd + shift  + H
- 打开finder，输入路径 cmd + shift + g
  - 输入~，可直接打开 /Users/yaoo
- 打开文件夹 cmd + N
- 进入文件夹 cmd + arrow-down
- 返回上级文件夹 cmd + arrow-up
- 切换到列表视图 cmd + 2
- 重命名 回车
- 删除文件 cmd + delete
- 文件路径查看 cmd + i
- 文件路径复制 cmd + opt + c
- 移动文件 cmd + opt + v
- 跳到顶部/底部 opt + arrow-up/down

- tags
  - spotlight中设置排除文件夹fo11可能导致fo11下文件的tags都失效
  - [Mac点击Finder左边的「标签」，右侧无对应文件；关闭Spotlight聚焦之后的小麻烦。 - 知乎](https://zhuanlan.zhihu.com/p/138489878)

- 在finder显示文件路径
  - 在view中设置显示 path bar 比文本路径更友好
  - defaults write com.apple.finder _FXShowPosixPathInTitle -bool YES

- disable cmd+shift+I 默认会打开邮件
  - settings > Keyboard Shortcuts > messaging/text > New Email With Selection
  - To disable it: Simply uncheck the box next to "New Email With Selection".

- [Navigate a zip without extract it : r/MacOS](https://www.reddit.com/r/MacOS/comments/rhy7xr/navigate_a_zip_without_extract_it/)
  - I see many recommend BetterZip and it is an amazing fully featured app. But for me it is very expensive and I don't use any of the features. 
  - The dev is awesome though and has made the QuickLook part of it free for all: https://macitbetter.com/BetterZip-Quick-Look-Generator/

### safari

- command+L/option(alt)+command+F/fn＋control+F5：定位地址栏/聚焦搜索栏
- command+点按：新标签页后台打开链接
- shift+command+点按：新标签页前台打开链接
- control+tab/shift+command+]/shift+command+→：显示下一个标签页，其中箭头对空tab无效。
- 前后切换标签页导航
  - ctrl+shift+tab
  - shift+cmd+[
  - shift+cmd+←：显示上一个标签页，其中箭头对空tab无效。

- [Is there a way to prevent Safari from closing when I accidentally press command + Q? : r/mac _202411](https://www.reddit.com/r/mac/comments/1go99b4/is_there_a_way_to_prevent_safari_from_closing/)
  - 没有好的方案
  - [How to Get Confirmation Alert Before Quitting Safari on macOS | Tugulab Blog. _202010](https://blog.tugulab.org/posts/2020-10-17_How-to-Get-Confirmation-Alert-Before-Quitting-Safari-on-macOS-f76aef37477e)

### vscode

- 跳转到定义
  - cmd + 点击
  - cmd + f12 + fn
- 返回上一个位置
  - Windows: Alt + ← ; 或者 鼠标侧键
  - Linux: Ctrl + Alt + - ; 
  - Mac: Ctrl + -
- 左右括号之间跳转： ctrl/cmd + shift + \

- 自动换行(line wrapping): alt + z

### macos-config

- [Tip: Turn off “Shake mouse pointer to locate” to improve battery life [27 DB 4] : r/MacOSBeta _202607](https://www.reddit.com/r/MacOSBeta/comments/1vaw19m/tip_turn_off_shake_mouse_pointer_to_locate_to/)
  - Go to System Settings → Accessibility → Display → Pointer.
  - Turn off “Shake mouse pointer to locate.”

## devtools

- terminal
  - fn + shift + ArrowLeft/Right 让光标跳到行首/行尾
  - fn + ArrowLeft/Right 让光标跳到terminal的头部/尾部
  - cmd+D 会竖向显示2个terminal， cmd+shift+D可还原
- [Close Terminal Without Confirmation? : r/mac _202404](https://www.reddit.com/r/mac/comments/1c3oxnh/close_terminal_without_confirmation/)
  - In Settings, Profiles, Shell, Ask before closing, Only if there are processes other than the login shell and: Add ping to this list.

- gpg
  - [Generating a new GPG key - GitHub Docs](https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key)
  - [Generating a new SSH key and adding it to the ssh-agent - GitHub Docs](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
  - [生成新的 SSH 密钥并将其添加到 ssh-agent - GitHub 文档](https://docs.github.com/zh/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

```shell
# [Hard to discover tips and apps for macOS | Hacker News](https://news.ycombinator.com/item?id=24391899)
sudo spctl developer-mode enable-terminal

# GNU versions of head, ls, cat, and many others
brew install coreutils
gbase64 -w 0 /dev/urandom | ghead -c 2M > textfile.txt

# git/github
brew install gnupg
# passphrase 1123

redis-server /opt/homebrew/etc/redis.conf
redis-cli shutdown

```

- little snitch 查看network monitor面板的快捷键显示在设置界面

- 查看开放端口: 
  - 可查看进程名: (sudo) lsof -i -P | grep LISTEN
  - 无进程名: netstat -an | grep LISTEN
  - [Open Ports for macOS](https://openports.app/)
    - lsof -P -iTCP -sTCP:LISTEN +c0
    - kill -15 {PID}

- [How to write a Terminal command to unrar a file in specific location? ](https://superuser.com/questions/1803889/how-to-write-a-terminal-command-to-unrar-a-file-in-specific-location)
  - brew install unar
  - It's the CLI version of https://theunarchiver.com/command-line
  - unar my_archive.rar
  - [unrar from macOS commandline : r/commandline](https://www.reddit.com/r/commandline/comments/1go6muq/unrar_from_macos_commandline/)
  - tar -xzvf my_epub.rar
  - tar -xvf my_epub.rar
  - brew install rar
    - unrar x filename.rar

- https://github.com/Gary-zy/dev-env-installer /202601/ts/vue
  - 基于 Electron + Vue 3 + TypeScript 构建的 macOS 桌面应用，旨在帮助开发者一键配置开发环境。
  - [macOS 开发环境一键安装工具，新电脑配环境再也不头疼 ](https://linux.do/t/topic/1407819)

- https://github.com/jianyintang/find-disk-killer /MIT/202608/swift
  - https://finddiskkiller.com/
  - Native macOS disk activity monitor for app I/O, CPU, network, file access tracing, and SMART/NVMe drive health.

## image

- i am using macos. i have copied a image to clipboard, where can i paste it to view the image.
  - Open Preview: Press Command (⌘) + N (or go to the top menu: File > New from Clipboard). The image will instantly open in a window.
  - Apple Notes: Click to start a new note and press Command (⌘) + V. The image will paste directly onto the page.
# mac-ai 👾
- apple-foundation-model
  - [Foundation Models from Python: the fm CLI _202606](https://blakecrosley.com/blog/foundation-models-python-fm-cli)

- https://github.com/SkyBlue997/enableMacosAI /202606
  - 一个极简内核扩展(kext), 在 IORegistry 源头把设备区域码从 CH/A 改成 LL/A(美版), 让 MobileGestalt 对全系统每个进程都返回美版区域, 从而在国行机 (本机 Mac15, 9 / M3 Max / macOS 27 26A5353q)上启用完整的 Apple Intelligence—— 端侧 + Private Cloud Compute 云端全功能(写作工具含语气改写、图乐园、Genmoji、 Foundation Models、ChatGPT 扩展)。
# mac-apps
- appstore
  - [MacKed - 专注于Mac破解资源的分享与下载](https://macked.app/)
    - 很多站点会转发macked的工具包
  - [MacWk.com.cn - 精品mac软件下载](https://macwk.com.cn/)
  - [MacWk.cn - 精品mac软件下载](https://macwk.cn/)
  - [XMac. App - Download crack app for mac with full speed just one step](https://xmac.app/)
  - 还可在 twitter/zhihu 搜索 mac 软件

- tips
  - 很多热门软件会在固定几个站点间相互转发，碰到失效时可以多尝试几个站点
  - 某一软件难免费，可以尝试寻找其他热门软件 或 开源替代
    - 还可以在站点交流群里面寻求帮助

- cleaner
  - https://github.com/tw93/Mole /MIT/202603/go
    - Deep clean and optimize your Mac.
    - All-in-one toolkit: Combines CleanMyMac, AppCleaner, DaisyDisk, and iStat Menus in a single binary
  - https://github.com/alienator88/Pearcleaner /NonCommercial/202601/swift
    - free, source-available and fair-code licensed Mac app cleaner inspired by Freemacsoft's AppCleaner 
    - For now, I just legitimately don't have any spare time to work on my open-source apps.
  - https://github.com/jasonwong1991/WonderBox /MIT/202609/swift
    - [【开源推广】你的Mac空间不知道用到哪了？内存突然不足？来看看这个实用工具吧～ - 资源荟萃 - LINUX DO _202609](https://linux.do/t/topic/2941177)

- git
  - [UGit - 让每个人都可以轻松使用Git](https://ugit.qq.com/zh/) 从这个带/zh的url进去才能下载
    - 内置LFS模版，腾讯众多大型项目LFS管理经验沉淀，尤其是游戏项目
    - UGit的快速提交，可以实现只要用户提交的文件其他人没修改，可以在不更新情况下直接完成提交
    - 工蜂锁是针对游戏项目中存在大量二进制文件协作场景而设计的锁方案，解决了Git LFS Lock的稳定性和性能问题
    - 支持检出子目录
    - OAuth，支持工蜂、Github、Coding.net平台的OAuth认证
    - Gitflow，可视化的交互集成业界经典的Gitflow工作流实践
    - 加速服务，支持Git LFS缓存加速、UE4 DDC、Unity Cache
    - 多仓库管理，Git Submodule的替代方案，通过可视化操作，旨在解决大型项目多仓库依赖管理问题，支持批量克隆，一键更新、拉分支、切分支等等
    - 支持Excel Diff&Merge，支持单元格内容、公式，暂不支持表格样式
  - [Sourcetree | Free Git GUI for Mac and Windows](https://www.sourcetreeapp.com/)

- [Microsoft Office LTSC 2019/2021/2024/Office 365 系列全家桶破解激活教程/官方激活工具(安全无毒) | MacKed ](https://macked.app/microsoft-office-crack-activation-tutorial)

- 
- 
- 
- 

- https://github.com/mulaRahul/keyviz /GPL/cpp/dart/支持win/mac/linux
  - https://github.com/zetaloop/keyviz /汉化版
  - 一款免费开源的按键可视化软件，可以实时显示您的按键和鼠标操作
  - 在录屏、演讲还是团队协作中，您都能让观众一目了然地看到操作过程。

- monitor
  - network: sniffnet

- [coconutBattery Plus 4.1.0 破解版 - 电池信息查看工具 | MacKed ](https://macked.app/coconutbattery-plus-crack.html)

- https://github.com/X1a0He/Adobe-Downloader /2.5kStar/GPL/202511/swift
  - macOS Adobe apps download & installer
  - [Adobe Activation Tool - Macked](https://macked.app/adobe-activation-tool-crack.html)
    - Adobe激活工具离线版 使用上面的下载器

- https://github.com/yuanweize/LazyMount-Mac /MIT/202601/shell
  - 专为 NAS 游戏玩家打造的 macOS 自动化挂载神器。支持 SMB/Rclone 自动挂载与断网重连
  - [[开源自荐] LazyMount-Mac：让你的 Mac 拥有无限存储空间（支持 SMB/Rclone/Tailscale） ](https://linux.do/t/topic/1524150)
    - 折腾了一圈市面上的挂载工具，要么贵得离谱（比如 CloudMounter、Mountain Duck），要么不稳定（Finder 自带的 Cmd+K 动不动就掉线，卡死 Finder）。
    - 一个纯 Shell 写的自动化挂载工具，配合 macOS 原生 LaunchAgent 使用。 主打一个 “无感” 和 “死磕”。
    - LazyMount 会在后台一直监控，网络一通，立马重连
    - 整合 Rclone & SMB
    - Tailscale 完美联动

- https://github.com/buresdv/Cork /4.1kStar/CC/202602/swift
  - https://corkmac.app/
  - A fast GUI for Homebrew written in SwiftUI

- https://github.com/sunnyyoung/WeChatTweak /AGPL
  - https://www.tweaks.app/
  - 首款微信 macOS 客户端撤回拦截与多开
  - 阻止消息撤回
  - 客户端多开

- https://github.com/MR-TABATA/MrEditor /MIT/202607/swift
  - https://mr-tabata.github.io/MrEditor/
  - A Mac-native viewer — and editor — for 10 GB text files. 
  - Opens an 86-million-line log in ~210 ms at a 44 MB footprint, and edits and saves it in place with atomic writes. 
  - mmap + sparse line index + piece table. 
  - It started life as a fast read-only viewer (full-file search, filtered view / live grep, tail -f). v0.4 makes the name literal: it edits and saves too.
# arm-mac
- https://github.com/scriptingosx/utiluti /apache2/202507/swift
  - macOS command line utility to work with default apps.
  - utiluti app id '/Applications/Adobe Acrobat DC/Adobe Acrobat.app'
    - io.github.clash-verge-rev.clash-verge-rev
    - com.west2online.ClashXPro
  - utiluti url clash --bundle-id
    - Get the current default app for a given url scheme
  - utiluti url list clash --bundle-id
    - List all apps registered for a given url scheme
  - `utiluti url set clash com.west2online.ClashXPro` ; 
    - Set the default app for a given URL scheme
  - utiluti app schemes com.apple.safari
    - List the URL schemes for a given app with app
  - utiluti app types com.apple.safari
    - Some apps declare file extensions instead of UTIs
  - utiluti file list-apps ReadMe.md
    - List all apps that can open the file
# intel-mac
- [If you need to install Rosetta on Mac - Apple Support](https://support.apple.com/en-us/102527)
  - Open any app that needs Rosetta. If the app opens, Rosetta is already installed and working.
  - If Rosetta is not installed, you're automatically asked to install it.
  - Rosetta is not an app that you open or interact with. Rosetta works automatically in the background whenever you use an app that was built only for Mac computers with an Intel processor. It translates the app for use with Apple silicon.
# blogs-tips

## [Mac使用技巧大整合：基础篇+进阶篇 - 知乎](https://zhuanlan.zhihu.com/p/89987302)

- 按住Command，可以选择并移动顶部菜单栏图标
- 在“聚焦”中搜索文件，按住Command就可以显示文件路径，按住Command打开文件可以打开所在的文件夹
- 在访达界面，按住Command键，可以拖移程序、文件、文件夹到上方工具栏或者是左侧边栏，单击就能快速打开

- 不按Option，移动文件是剪切，按住Option，移动文件变粘贴
- 按住Option，点按小三角，自动展开访达文件夹内的所有子文件夹，所有文件一览无余
# examples-mac

## devtools

- https://github.com/productdevbook/port-killer /2kStar/MIT/202512/swift
  - A native macOS menu bar app for finding and killing processes on open ports.
  - `brew install --cask productdevbook/tap/portkiller`
  - https://x.com/productdevbook/status/2001594478524572124
    - With Cloudflare tunnels via PortKiller, you can open any port you want with a single click.

- https://github.com/SolitaryJune/TempBarApp /BSD/202604/swift
  - macOS 菜单栏温度监控工具，适用于 Apple Silicon Mac
  - Universal Binary（支持 arm64）
# discuss-news-mac
- ## 

- ## 

- ## 

- ## 

- ## 

- ## In macOS Golden Gate 27 you can now record your screen WITH system audio. 
- https://x.com/ClassicII_MrMac/status/2064877464443064718
- They added Core Audio taps in Sonoma 14.2, so it would’ve been trivial for them to add system audio to screen recording. It’s actually insane that it took this long!

# discuss-ios-apps/tools
- ## 

- ## 

- ## 

- ## 

- ## [ios多账号应用更新 - 小红书 _202610](https://www.xiaohongshu.com/explore/6ad0860e00000000130198ad?xsec_token=ABn14fYGkz77MBMC9S1wSiQiBD8zsfFZrQT9QmycQ6SgA=&xsec_source=pc_search&source=web_explore_feed)
- 再也不用每次更新输密码了
教程如下:
1. 打开设置，搜索邮件进去
2. 点击邮件账户
3. 点击添加账户
4. 选择蓝字“从列表中选取”
5. 选择icloud登录你的外区ID就行

- ## [大佬们在iOS上用的什么第三方Telegram客户端 _202502](https://www.nodeseek.com/post-260709-1)
- 注重于去广告就 turrir
注重于 ui 就 swiftgram

- swiftgram 免费自动翻译还不错
- 虽然我有会员，但我还是用swiftgram，为了回车发送消息

- 我怕封号，只敢用官方原版
# discuss-macos-apps/tools
- ## 

- ## 

- ## [docker 部署mac 用起来感觉还不错 - LINUX DO _202608](https://linux.do/t/topic/2770234)
  - apple pay买了土区GPT之后 都是一个月一冲 每次还需要找老婆手机兑换礼品卡 就想着搞个mac虚拟机，找了教程部署发现有问题，问ai找到了docker项目部署了一下 可以正常登录 apple store 和安装代理软件 还挺好用 
  - https://github.com/dockur/macos
- 这个不是巨卡无比吗

不过确实也能用

- 首次购买需要手机 我是后面续费 兑换礼品卡用的

- ## [What are some not well known, but powerful apps that you haven’t found anything like? : r/macapps _202606](https://www.reddit.com/r/macapps/comments/1u7ulwk/what_are_some_not_well_known_but_powerful_apps/)

- ## [[开源推广]macOS触控板增强工具Swooshy - LINUX DO _202606](https://linux.do/t/topic/2348413)
  - 一款开源的 macOS 触控板增强软件，旨在尽量不误触的前提下，减少使用触控板时需要打开右键菜单与精确点击的次数，让用户可以用直觉化的手势，从 Dock 和标题栏操控应用窗口。

- ## [佬们有没有Mac上比较好用的隐藏状态栏顶部图标的软件推荐啊？ - LINUX DO _202605](https://linux.do/t/topic/2273849)
- ice 二开的 thaw，这个我用起来挺好的

- ## [写了一个更好用的 macOS「打开方式」统一管理工具 _202604](https://linux.do/t/topic/1889505)
  - 传统的 macOS 上的方式非常繁琐：右键文件 → Get Info → 选择应用 → 再点 “Apply to all”，而且一次只能改一种文件类型，也完全没有全局管理面板。 你甚至很难知道，比如“.json 现在到底是哪个应用在打开”，或者为什么某些应用会“抢走”和"污染"大量文件的默认打开方式，卸载后还会留下混乱状态。
  - 花了一下午写了一个小工具 OpenWith，提供一个终端界面TUI，可以集中查看所有文件关联关系，并快速修改默认应用。 你可以一眼看到系统当前状态，不需要反复点击，也不用记复杂的 bundle ID。
- https://github.com/ColeMei/openwith /MIT/202604/rust
  - 可尝试开发ui

# discuss-macos-tips/tricks
- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## [macOS Ventura - Background Items 收集 - V2EX _202210](https://v2ex.com/t/889619)
- clashx pro 的进程是 west2online, 为什么是这家公司?
  - [我的 login item 有两项很奇怪的 item, 看起来是国内公司 app, 但是在进程和 find 里面都找不到 - V2EX _202211](https://v2ex.com/t/892522)
  - ClashX 就是 这个域名的

- ## [What is /System/Volumes/Data/private/var/db/diagnostics/Persist _202404](https://discussions.apple.com/thread/255586335)
- According to Apple developer information, the var folder refers to “per-user temporary files and caches.” This means that this is a temporary or cache file that is not in the Home folder. This way, cache data — which Apple is keen to store — is not transferring data over a network.

- https://apple.stackexchange.com/questions/176371
- /private/var/folders/ holds temporary files that macOS and apps create for various system functions. Deleting these files can help free up disk space, but macOS will regenerate necessary files as needed, so it’s generally safe to remove them.
- Anything withinin the hierarchy of /private/var/folders/* can be deleted. zz included.

- ## [Safari Tab Suspension?  _202410](https://talk.macpowerusers.com/t/safari-tab-suspension/38676)
  - I keep a lot of tabs open and tab suspension helps with memory/battery. I didn’t see this any explicit setting in safari. Does safari support tab suspension? Any extension that does it?
- I think the OS will suspend ‘automatically’… in Activity Monitor, you will see that Safari has “App Nap = yes” Under Energy tab., you could expand the toggle and see all the tabs and whether they have App Nap or not, but I don’t think you can individually turn it on or off.

- ## [艹！Chrome花了半年背着我给我电脑拉了足足250G的屎！ - LINUX DO _202605](https://linux.do/t/topic/1584944)
  - 路径通用结构：/private/var/folders/xx/随机字符/X/com.google. Chrome.code_sign_clone。

- [Detect and crash Chromium bots | Hacker News _202505](https://news.ycombinator.com/item?id=43916622)
  - Since a couple months ago, if you use Chrome via playwright etc. on macOS, it will deposit a copy of Chrome (more than 1GB) into `/private/var/folders/kd/<...>/X/com.google.Chrome.code_sign_clone/`, and if you exit without a clean browser.close(), the copy of Chrome will remain there. I noticed after it ate up ~50GB in two days. No idea what's the point of this code sign clone thing, but I had to add --disable-features=MacAppCodeSignClone to all my invocations to prevent it, which is super annoying.
- That's an open bug at the minute, but the one saving grace is that they're APFS clones so don't actually consume disk space.

- [Chrome instances created in code_sign_clone are not cleared on MacOS · Issue #2795 · teamcapybara/capybara _202502](https://github.com/teamcapybara/capybara/issues/2795)

- ## 👤🔒 [对于注册Apple ID也许你们都错了  _202603](https://linux.do/t/topic/1767331)
  - 如果你是在非苹果系的网页注册（苹果手机，平板 ，电脑），那么你的成功率降低百分之30以上 毕竟，现在注册机太多了，号商也太多了。不是苹果设备，你注册成功率，就是低（不服真的不行。你甚至可以用黑苹果系统，都比你用WINDS强！！！），人家也有风控的好吧。（在苹果设置里注册，就是比在谷歌浏览器里注册成功率高，三年以上的实践经验） 
  - 苹果手机=苹果平板=苹果电脑>黑苹果>谷歌浏览器>其它设备浏览器
  - 就是为了洗钱买的礼品卡卡，用黑钱买的礼品黑卡。在某宝等地方，再便宜那么几块钱卖给你。大卡商拿礼品卡的价，只有三折至四折！！！
  - 强烈建议：自己去支付宝，海淘在线购买，出了问题。你有保障!!!
  - 贵那么几块钱，真的不重要。真的不贵 。毕竟。号是你自己注册的，号永远都是你自己的，贵几块钱买个苹果。很赚的。自己的帐号安全和风控，比天大。

- ## macOS 中关于 App 的持久化存储的清理机制。
- https://x.com/Blankwonder/status/2031912092400566480
  1. 对于使用了 sandbox 和 App Group 机制的 app，在从系统里将应用程序包彻底删除后，系统会自动清理掉关于这个应用的几乎所有数据。所有从 Mac App Store 安装的 app 均属于这类。
  2. 对于自己从官网下载安装包安装的 app，绝大多数都没有使用 sandbox 机制，也就是说由 app 开发者自行决定将数据存储于何处。大多数 app 遵循的处理方式，是在 ~/Library/Application Support 目录建立一个与 app 同名的目录，将数据尽量都放在这里面。
  但是这并非强制要求，开发者可以存在任意位置，所以不太讲究的开发者可能把数据写的到处都是。而且由于大多数 Mac App 没有 uninstaller，所以即使删除了应用本身，这些数据也不会被清理，永久存在，除非用户手动进行删除。
- macOS允许侧载，在开发者看来就是默许了自己随地大小便，抹得哪儿哪儿都是，真服了。

- ## [macos - Adding timestamp to each line on Zsh - Stack Overflow](https://stackoverflow.com/questions/40076573/adding-timestamp-to-each-line-on-zsh)

```sh
PROMPT='%{$fg[yellow]%}[%D{%f/%m/%y} %D{%L:%M:%S}] '$PROMPT

# If you just want a 24 hour timestamp, you can use this 
PROMPT='%{$fg[yellow]%}[%D{%T}] '$PROMPT
```

- ## 📃 不要在 macOS 上乱改 git 仓库里文件名的大小写，会变得不幸
- https://x.com/Megabits_mzq/status/1982496477537800594
- 因为 macOS 的文件系统底层拿大小写当放屁，直接改文件名大小写不会触发更新。有个小技巧是先给文件名随便加个字，再改成正确的，这样一来一回文件就被保存成正确的大小写了。我已经养成习惯了，每次都这么改。

- 当然也可以独立分一个区出来设置成大小写敏感的 APFS(Case-sensitive) 放项目文件
  - 会带来一些其他的问题，不是所有的程序都考虑了这种情况

- git config --global core.ignorecase false
  - 没用。windows/osx默认环境下修改路径大小写不会触发变更通知，git根本就不知道文件名有变化。撞上了就老老实实用git mv处理

- ## [Change DNS Server From Terminal (or script) on Mac OS X - Super User](https://superuser.com/questions/86184/change-dns-server-from-terminal-or-script-on-mac-os-x)

```sh
sudo bash
mkdir /etc/resolver
cd /etc/resolver
echo "nameserver 119.29.29.29" > domain.tld
echo "nameserver 223.5.5.5" >> domain.tld
```

- ## [Difference between CleanMyMac and CleanMyMacX ? : r/MacOS _202501](https://www.reddit.com/r/MacOS/comments/1i5kqr4/difference_between_cleanmymac_and_cleanmymacx/)
- They are both overpriced garbage apps.

- Why would you use clean my Mac where there is another tool which is free and open like onyx. 
  - Also this tool do nothing to Mac, clearing cache you can do on the command line easily and no risk to expose your data to shady companies.

- ## [Should i Delete this massive cache storage? its taking up 41 gb : r/MacOS _202506](https://www.reddit.com/r/MacOS/comments/1l91l93/should_i_delete_this_massive_cache_storage_its/)
- Delete it! I have to do this for my clients from time to time. Chrome is horrible at wasting storage and memory. It's gotten better, but I still see this stuff. Check the seize of Chrome itself as well, I've found that it'll often store old versions of the app inside of itself.

- Use PearCleaner to uninstall chrome and delete all associated files.

- ## [macos - Is it safe to delete `~/Library/Caches` ? - Ask Different](https://apple.stackexchange.com/questions/118941/is-it-safe-to-delete-library-caches)
- It's generally safe, though a little dangerous depending, to do it but often not worth the effort.
  - The caches in `/System/Library/Caches` are generally small and useful, the ones in `/Library/Caches` are less system caches and much more readily cleared.

- Have no fear, delete caches but I prefer to do it either via Single-User mode or I use https://www.titanium-software.fr/en/onyx.html Check Onyx out as it does some good maintenance scripts as well.

- [macbook pro - Is it ok to delete all the folders inside the library caches folder on macOS? - Ask Different](https://apple.stackexchange.com/questions/479156/is-it-ok-to-delete-all-the-folders-inside-the-library-caches-folder-on-macos)
  - I contacted Apple direct and they told me to : 
    - Drag the entire content of the Caches folder into trash
    - Restart the machine
    - Delete the trash

- ## 🛢️ [How to do I clear system data on Mac OS? : r/MacOS _202307](https://www.reddit.com/r/MacOS/comments/154rp99/how_to_do_i_clear_system_data_on_mac_os/)
- there are several ways to clear system data on Mac OS.
  - 1: Clear system cache: Go to Finder > Go > Go to Folder, then type in `~/Library/Caches` and hit enter. Select all the folders inside the Caches folder and delete them.
  - 2: Clear system logs: Go to Finder > Go > Go to Folder, then type in `/var/log` and hit enter. Select all the files inside the Log folder and delete them.
  - 3: Remove unused language files: Go to Finder > Go > Go to Folder, then type in `/Library/Languages` and hit enter. Delete all the language folders you don't need.
  - 4: Uninstall unused apps: Go to the Applications folder and delete the apps you don't use.
  - 5: Clean up system files: Use a system cleaning tool like CleanMyMac X to scan and remove unnecessary system files.

- I cleared 190Gb of my system data by having a look at :
  ~/Library/Caches
  ~/Library/Logs
  ~/.cache
  ~/.gradle/caches
  XCode Derived Data
  XCode Simulators
  Docker containers (docker system prune -a)

- here's what my problem was: A 400GB Spotlight search index.
  - sudo du -hs /System/Volumes/Data/. Spotlight-V100/

- ## [Please help me stop mediaanalysisd process because I'm losing my sanity : r/MacOS _202505](https://www.reddit.com/r/MacOS/comments/u17hsa/please_help_me_stop_mediaanalysisd_process/)
- Try: killall -STOP mediaanalysisd mediaanalysisd-access
  - This is the only one that worked for me, without disabling SIP. Huge thanks!

- I recently had the same problem. Seems like it was fixed when I turned off siri.

- ## [system data taking up all my storage, how do i fix this? : r/mac _202211](https://www.reddit.com/r/mac/comments/ynv4d0/system_data_taking_up_all_my_storage_how_do_i_fix/)

```sh
# `du` (disk usage) and `df` (disk free) to work out dirs space consumption
df -h | grep Gi

# `/dev/disk3s5 - /System/Volumes/Data` is consuming large space
du -h /System/Volumes/Data | grep "G\t" | sort -rh
# Then you can manage sub directories similarly and remove files you no longer need.

```

- I followed this thread, and it worked great. Also can recommend using CleanAppsNow app to uninstall software without leftovers. Especially important for programs that like to cache a lot of stuff.

- [Using Terminal to Find Large Files and Folders](https://macmost.com/using-terminal-to-find-large-files-and-folders.html)
  - find . -size +20M -exec du -hs {} \; | sort -hr | head -n 10
# discuss-not-yet
- ## 

- ## 

- ## [Such a missed opportunity to show the custom folder icons on the sidebar : r/MacOS](https://www.reddit.com/r/MacOS/comments/1oeorox/such_a_missed_opportunity_to_show_the_custom/)

- ## [How to use keyboard shortcuts to navigate the OS X Finder sidebar? - Super User](https://superuser.com/questions/90378/how-to-use-keyboard-shortcuts-to-navigate-the-os-x-finder-sidebar)
- cmd+shift+G Then just fill in the filepath: ~/Desktop | /Backups | and so on.

- ## [Is it possible to change the menu bar's height? - Ask Different](https://apple.stackexchange.com/questions/429853/is-it-possible-to-change-the-menu-bars-height)
- No, it is not possible to change the menubar's height using any Apple-provided settings or configuration tools.

- the Top Notch app does a decent job hiding the bar by adding a black bar around it

- [Make notch bar height configurable - Feature Requests - BetterTouchTool Community](https://community.folivora.ai/t/make-notch-bar-height-configurable/25889/1)
  - unfortunately this height is set by Apple and can not be changed as far as I know (but if I ever find a way I’ll make it configurable)

- ## [node.js - Create directory "/dotenv" on MacOs, Read-only file system - Stack Overflow](https://stackoverflow.com/questions/60469031/create-directory-dotenv-on-macos-read-only-file-system)
- If you really want to, you can disable the read-only file system in Catalina 

# discuss-zsh/omzsh
- ## 

- ## 

- ## 

- ## 

- ## pr已合并_202303 [feat(init)!: allow turning off aliases for libs and plugins · Pull Request · ohmyzsh/ohmyzsh](https://github.com/ohmyzsh/ohmyzsh/pull/11550)
  - [RFC: Add option to disable ohmyzsh aliases · Issue · ohmyzsh/ohmyzsh _202202](https://github.com/ohmyzsh/ohmyzsh/issues/10644)

```shell
# turned off by the user via ztyle
zstyle ':omz:plugins:*' aliases no
zstyle ':omz:plugins:git' aliases no

# selectively enabled for specific components
zstyle ':omz:plugins:*' aliases no
zstyle ':omz:plugins:git' aliases yes
```

# discuss-macos-devtools
- ## 

- ## 

- ## 

- ## 💻 苹果平台的开源虚拟机UTM即将迎来几个重大的feature：
- https://x.com/riverleaf88/status/2013449976224072070
  1. 原生的苹果虚拟框架支持OpenGL
  2. QEMU支持OpenGL和Vulkan
  3. QEMU支持DXVK
- 在 Mac 虚拟机里流畅运行 Windows 游戏和 3D 软件的时代可能要来了。

- Type 2垃圾还有啥鼓捣的意义， 我觉得稍微高级点的系统/内核功能真的别用Mac，非要在Mac上搞虚拟机不是自己找不痛快吗，又是需要考虑ARM转译问题，又是没有好的无头集群管理方案，内核还不能折腾，图啥呢。
  - ARM不需要转译啊，一大堆ARM Linux发行版，还都是主流的

- 可以过腾讯的 ace 吗？我判断虚拟机的虚拟化能力就是看看能不能过腾讯的 ace，尤其是三角洲行动

- Windows客户机还是不支持dx加速啊，继续用fusion吧，也是免费的
  - dxvk不就是拿来干这个的（虽然qemu打游戏我觉得悬
- 真的想在Mac上打游戏，也不需要虚拟机啊。CrossOver更好

- ## 开发 macOS 应用时，为了给应用添加自动更新功能，集成 Sparkle 这类复杂框架，依赖多、配置繁琐，确实挺麻烦。
- https://x.com/GitHub_Daily/status/2000385354973815183
  - 在 GitHub 上找到了 AppUpdater 这个精简的开源库，专门利用 GitHub Releases 来为 macOS 应用提供静默更新能力。
  - https://github.com/s1ntoneli/AppUpdater
  - 重构自经典的同名项目，剔除了 PromiseKit 依赖，全面改用 async/await 语法，让代码更加现代化且易于维护。
  - 兼容支持 SwiftUI，只需几行代码就能集成检查、下载与自动安装流程，并且支持多语言更新日志显示。

- Sparkle配置不复杂，而且稳定

- ## [MinIO Object Storage for MacOS](https://min.io/docs/minio/macos/index.html)

```sh
brew install minio/stable/minio
brew install minio/stable/mc

minio server --console-address :9001 ./path

# append an ampersand (&) to your command to run it in the background.
MINIO_ROOT_USER=admin MINIO_ROOT_PASSWORD=password minio server ./data --console-address :9001 &

nohup minio server ./data --console-address :9001 &

```

- ## [Install Redis on macOS | Docs](https://redis.io/docs/latest/operate/oss_and_stack/install/archive/install-redis/install-redis-on-mac-os/)

```sh
brew install redis

brew services start redis

brew services info redis
```

- ## [How to Install MySQL on Mac _202305](https://medium.com/@rodolfovmartins/how-to-install-mysql-on-mac-959df86a5319)
- brew install mysql
- 

- ## [[PostgreSQL] Installing PostgreSQL through Homebrew on MacOS - DEV Community _202304](https://dev.to/uponthesky/postgresql-installing-postgresql-through-homebrew-on-macos-388h)
  - [How to Enable Remote Access to PostgreSQL 15 on macOS (Homebrew) _202501](https://medium.com/@jaatcodes/how-to-enable-remote-access-to-postgresql-15-on-macos-homebrew-95923e62166e)

- [PostgreSQL14安装并初始配置外部连接指南。 - 星小梦 - 博客园](https://www.cnblogs.com/XingXiaoMeng/p/18722581)
  - [PostgreSQL 初始化配置设置 - Amd794 - 博客园](https://www.cnblogs.com/Amd794/p/18634417)

- [Setting Up PostgreSQL for macOS Users: Step-by-Step Instructions _202410](https://dev.to/techprane/setting-up-postgresql-for-macos-users-step-by-step-instructions-2e30)

```sh
# 👇 需要手动加上版本号，发行版默认可能是旧版
brew install postgresql@15

brew services start postgresql@15

# -s, --superuser role will be superuser, to fix role postgres not exist
createuser -s postgres
psql -h localhost -U postgres

psql -h localhost -U testuser12 -d testdb12;

# /opt/homebrew/var/postgresql@17/postgresql.conf
listen_addresses = '*'

# /opt/homebrew/var/postgresql@17/pg_hba.conf
host    all             all             0.0.0.0/0               md5

```



```sql
-- set pass
CREATE USER postgres WITH PASSWORD '11111111';
ALTER USER postgres WITH PASSWORD '11111111';
ALTER USER some_user PASSWORD NULL;

CREATE ROLE username WITH LOGIN SUPERUSER CREATEDB CREATEROLE PASSWORD 'password';
GRANT ALL PRIVILEGES ON DATABASE products_db TO your_username;

ALTER USER myuser WITH SUPERUSER;

-- createdb testdb, createdb is a command line utility
CREATE DATABASE mydatabase;

```

# discuss-macos
- ## 

- ## 

- ## 

- ## 

- ## 

- ## [“kextload” in Login Items? What is it? Leads to “sbin” : r/MacOS](https://www.reddit.com/r/MacOS/comments/1ceieyy/kextload_in_login_items_what_is_it_leads_to_sbin/)
- It’s a Kernel Extension loader likely used for NTFS for Mac.

- ## [Finding/ getting rid of the source of a background task in the "Allow in the Background" list? : r/MacOS](https://www.reddit.com/r/MacOS/comments/1jz5qs8/finding_getting_rid_of_the_source_of_a_background/)
- Open Terminal and run `sfltool dumpbtm` . 
  - You can Cmd-F for "He X1a0" and it should show you its filepath.

- ## [Desktop wallpaper keeps changing back - Apple Community](https://discussions.apple.com/thread/254934033?sortBy=rank)
  - OnlySwitch存在相同的问题

- Any one who have installed an app called TopNotion, you may need to uninstall or disable the dynamic wallpaper option, this application changes the wallpaper automatically.

- [Sonoma Wallpaper resets to default??? : r/MacOS](https://www.reddit.com/r/MacOS/comments/16t3vcc/sonoma_wallpaper_resets_to_default/)
  - TopNotch is the issue. You can turn it off, set the wallpapers, and turn it back on.
  - I am currently using for the past 6 months the Bartender app. it has a feature where you can change the menu bar style. it has been flawless 

- ## [Option + Command + Spacebar opens Searching this mac window instead of Finder - Ask Different](https://apple.stackexchange.com/questions/360114/option-command-spacebar-opens-searching-this-mac-window-instead-of-finder)
- Command + Option + T makes the sidebar appear again 

- ## ScreenBrush: 录课的时候有非常多的同学都问我是什么软件，尤其是它的 Ghost Mode。
- https://x.com/vikingmute/status/1844275556797513785
  - 如果你做一些视频教程或者展示类的功能，这个软件非常好用，就一个功能，但是做的很丝滑。

- 这类软件如果再加上个快捷键显示就完美了

- 付费版 [Presentify - Screen Annotation and Cursor Highlight for Mac](https://presentifyapp.com/)

- ## [为什么会有MacWK这么良心的网站？ - 知乎](https://www.zhihu.com/question/531886608)
- 其实都是 http://mac-torrent-download.net 的搬运工（mac-torrent-download 已于2022年被FBI查封）

- 站长收了一波会员费之后，从今年初开始，就再也没回过消息。群友说站长把网站交给别人了。实际上你懂的，就是割韭菜跑路，换个网站继续

- ## [为什么macOS软件生态不敌Windows? - 知乎](https://www.zhihu.com/question/630055595)
- MacOSX: 每次升级都有老程序跑不了了
  - Windows: 每天都有人写程序，几十年前的程序还能继续跑。

- 其中一个原因是因为贵。macmini降价是最近几年的事情，十年以前往前数，苹果电脑是很贵的。

- ## 新购一台 Mac Pro M4（10+10C/32G/2T）作为办公机器，分享一下我第一时间安装的软件
- https://x.com/idoubicc/status/1899285222597984315
  - 办公必备
  - 开发工具
  - 沟通交流
  - 效率工具
  - 终端软件
  - 浏览器插件

- 推荐 Mihomo-party 替代 ClashX Pro，开源且在维护
  - mihomo内核仓库有个clash mate项目，好用
  - 不如clash verge
  - Clash Nyanpasu这个也类似

- 小火箭，其实是iPad版，但M芯片MacBook也可以安装，复制链接到剪贴板就可以添加节点。

- ## 新买了一台新的 Mac 电脑，配置新电脑是非常开心的一个过程，分享几个我认为工程师必装的软件
- https://x.com/vikingmute/status/1800341873179111456
- zed现在支持插件吗？有兼容vscode插件的计划吗
  - 目前没有兼容计划

- HomeBrew、Wezterm、fzf、Neovim...
- DBeaver、TablePlus、Medis，数据库管理
- VMware Fusion，虚拟机
- Microsoft Remote Desktop
- RapidAPI，接口调试

- Replit 桌面客户端，作为各种语言的  Playground； 
- Kap 录制视频和 gif 的轻量工具；
- SwitchKey  自动在各个应用之间切换中英输入法；
- Linear 项目管理的好工具。
# discuss-appstore
- ## 

- ## 

- ## 

- ## 

- ## [AppleStore 换区方法分享 - LINUX DO _202605](https://linux.do/t/topic/2120516)
  - 其实用你自己本来的Apple ID 打开手机的梯子->全局模式 然后打开Applestore->头像->地区 选择你想去的低价区 
  - 因为你选了全局，所以付款方式可以选择“无/None”而直接切换过去
  - 而且下方的地址/手机号完全可以随便填
- 是切换到哪个地区，就需要开哪里的节点吗
  - 跟节点没有关系，随便哪一个，我经常用台湾、美国的换到尼、土

# discuss-apple-payment
- ## 

- ## 

- ## 

- ## 

- ## 

- ## 

- ## for apple, i want to recharge some balance by redeeming with gift card, is the balance shared by iphone app store and mac app store? can i use the balance on both iphone and mac?
- Yes, the balance is shared across both your iPhone and Mac. When you redeem an Apple Gift Card, the funds are added to your central Apple Account balance (formerly Apple ID balance), rather than being tied to a specific device or store.
  - When you redeem a gift card, it’s added to your “Apple Account Balance” (tied to your Apple ID) and can be used across the App Store and iTunes Store, including iOS and Mac.
  - The balance also works for other Apple purchases, such as iCloud+, Apple Music, Apple TV+ and Apple Books. Purchases through the App Store, iTunes Store and subscriptions use your Apple Account Balance first, before charging the card on file.

- iPhone: Open the App Store, tap your profile picture, choose Redeem Gift Card or Code, then scan the code with the camera or type it in.
- Mac: Open the App Store, click your name or the sign-in button in the sidebar, then click Redeem Gift Card. 

- Apple balance generally doesn’t expire. It can’t be transferred to another Apple Account or withdrawn as cash.

- 
- 

# discuss-devops
- ## 

- ## 

- ## 

- ## [Anyone ever experience Bootstrap failed: 5: Input/output error when running sudo launchctl bootstrap system /System/Library/LaunchDaemons/com.apple.xsan.plist? : r/macsysadmin _202607](https://www.reddit.com/r/macsysadmin/comments/176jmx1/anyone_ever_experience_bootstrap_failed_5/)
- "Bootstrap failed: 5: Input/output error"  Just means the process is already running.

- ## 以前更换电脑，是吭哧吭哧用 dotfiles 管配置、写脚本，一点点把环境克隆出来。
- https://x.com/Barret_China/status/2051841823908487242
  - 现在的方式简单粗暴多了。打开新电脑的远程端口，让旧电脑直接 ssh 过去，然后丢给 AI，一路操作下去。吃个饭回来，七七八八了。
- nix-darwin + homebrew 几乎可以将所有配置代码化

- 都是mac为啥不用Time Machine？ Time Machine transfer过去一比一还原的
- 都是macbook 用time machine一会儿就直接转过去了 你还用ai消耗token 真是个大聪明
- 都是mac的情况下，即便平移最快的方式也应该是一根雷电线吧？

- 我发现直接Time Machine传的话，偶尔会出现把不必要的配置传过去导致续航有问题的情况。

- dotfiles 我用 stow 管了几年，新机第一次 zsh -l 还是会被某个漏掉的 export 卡住。SSH 反向迁移这思路确实简单粗暴，sudo 和磁盘权限那一段倒是省不掉。
# discuss-internals
- ## 

- ## 

- ## 

- ## 

- ## Confirmed: *OS 27 DSC headers grew new CPU type/subtype/reserved fields.
- https://x.com/blacktop__/status/2064523577882517847
- Possible SVE2 based armv9?

# discuss-hardware
- ## 

- ## 

- ## 

- ## 

- ## 

- ## [小米67w充电器（非氮化镓）可以用来给macbook air m1充电吗？拿来长期使用的话可以吗？ - 知乎](https://www.zhihu.com/question/609382105)
- 可以，其实只要充电头有20vPD挡位，不管是30w、65w、120w都能冲，无非是跑不满充电速度慢而已。但不建议长期使用，因为手机充电头散热不行，满功率输出对充电头的寿命影响很大。

- 只有12V甚至9V档位也能充，就是慢而已

- 可以用, 没什么大问题。我的m1pro16寸这么用很久了, 更多的时候用的显示器的65w或90w反向充电。

- 没有任何问题，充电器会量力而行的，笔记本电池只怕过放过冲（放电到20%以下，非常伤电池）和高温

- ## [2分钟看懂MacBook Air 13 M4充电 - 小红书](https://www.xiaohongshu.com/explore/67fa37d2000000001c032013?xsec_token=ABufSAS9QghohUw1fzyX0iVCtCVyatOV4oAVyqAGiEEzQ=&xsec_source=pc_search&source=web_search_result_notes)
  - 这款MacBook Air 13 M4在充电方面变化依然不大，可以兼容常见的C口充电器快充，最高功率可以到71W，实测26分钟可以充到50%，1小时58分钟完全充满，充电期间几乎感觉不到发热
- 结论是三方充电器也正常可以用哈

- [MacBook 新发现 - 小红书](https://www.xiaohongshu.com/explore/6814360b0000000022029d14?xsec_token=ABxl5JKVzVRtrdRLAFg3NctkZfBWcgYO1O8rrAd2AbM5Y=&xsec_source=pc_search&source=web_search_result_notes)
  - 我买的时候店员说c口可以，但是充电头要30w以上
- 一直是C口充，好几年了
- m1max c口充了4年 电池一点问题都没有 

- 充电宝建议用支持30瓦以上功率的，如果充电宝功率太低，不仅充不上电，还会掉电，甚至给充电宝反向充电

- 我的建议是，把那破原装头子扔了，自己买个大功率的氮化镓PD头，体积小，还能同时给多个设备充电

- 一直都这么用，家里的磁吸，外出就配一个安钛克的电源一根c口线，手机电脑都能用。

- 自从发现小米13充电器能给苹果67w快充后，就再也没用过苹果自带35w磁吸

- 如果是Air，本来充电器的功率就是三十瓦，所以充电宝充也没事，Win本一般都是65瓦，普通充电宝带不动

- 我都是这么干。小米65w 1A1C省事不累赘，冲啥都够用。

- 那么安卓的手机充电器也可以给mac充电喽？
  - 和什么机型没关系 只要不是特殊协议的手机充电线都可以通用 关键要看数据线（一般叫充电线）的规格 充电器是包含电源适配器和数据线 两个都相互牵制和影响 笔记本如果支持小功率充电的话 usb3.0 的数据线就能充 快慢的区别

- ## [Macbook M1 充电头不见了 但是原装好贵 其他的充电头能用吗？ 会影响电脑电池吗？#macbook配件 - 小红书](https://www.xiaohongshu.com/explore/6721c776000000001d03b23d?xsec_token=ABFkQO1Gl1-pWnjjLTpAWVDyLPOz9T9XFtoQloixAZNB8=&xsec_source=pc_search&source=web_search_result_notes)
- 买个65W的PD充电头就可以了，还能给手机充电

- 随便买个pd45w就行，原装那个才30w就是一个垃圾，我到手就扔了

- ## [求助用小米充电线充苹果15会坏吗？今天没带充电器，抱着试试看心态试了一下用小米可以充 - 小红书](https://www.xiaohongshu.com/explore/669dd5ea000000002701e02a?xsec_token=ABNHgVtAj61rOEMKna5VW9dgOseLpizS3wNz4tG_ctWks=&xsec_source=pc_search&source=web_search_result_notes)
- 不会坏 我天天用小米的

- 我的头坏了，为了省钱天天用的红米充电器，而且充电嘎嘎快

- 小米的通用性比较高，支持pd协议，可以冲苹果。华为的不能充苹果

- 别慌，我还特地买的小米头、线、充电宝来冲

- ## [用type C给macbook充电，应了个急～ - 小红书](https://www.xiaohongshu.com/explore/67b033390000000018011760?xsec_token=AB37FEjnwyYBwILr2RQtHgsUPJG_R7tHXshaF6wgKnQHo=&xsec_source=pc_search&source=web_search_result_notes)
- typec充电的非常慢
  - 那是你电源适配器功率太低，和c口半毛钱关系都没有，甚至magsafe接口之前还被砍掉了，只能插c口充，后面可能觉得还是蛮好用的又给加回来了

- 随便用，我16寸MBP常年用20瓦usbc供电...magsafe基本不用

- 以前去掉 MagSafe 的几年不都是用 usbc 充电的

- ## [好消息！小米不愧是苹果配件厂！ - 小红书](https://www.xiaohongshu.com/explore/6512bd92000000002101c2d5?xsec_token=AB7S78mwEXZaZh0gSyTUVw_q3ouqUlGKUpD3TeOZWbOmo=&xsec_source=pc_search&source=web_search_result_notes)
- 附上直营店店员原话
  - 任何c口线都可以插手机
  - 两端都是c口的线需要配有PD协议的充电头
  - macbook和iPhone的充电器和充电线可以互相用，是上下兼容的，不会出现功率不足或者过大的问题

- 苹果全系列都是PD协议，只要充电头是PD协议就行。功率的话按照水桶效应看，取决于设备/充电头/线各自支持的最大功率的最小值。
  - 比如你拿120W的头充手机，那就会自动协商到手机支持的最高功率，也就是20W。 给电脑的话建议查查电脑是否支持PD充电，以及支持的功率。上古时代小新不一定支持PD，就算支持PD也很可能是65W，没法满足电脑满功率运行的需求。
- 买的原装，不过现在用小米好像也没坏

- [Macbook 充电器好大 - 小红书](https://www.xiaohongshu.com/explore/666951e1000000000e0307c8?xsec_token=ABXyox8CPEs6q5AuOLEfiN3b4dYGZMf2o469B0lqMOBrU=&xsec_source=pc_search&source=web_search_result_notes)
  - 我的m3 pro从开盒之后就没用过原装充电器，被我送给同事了，一直在用小米65w、120w、努比亚80w充电头，还有办公桌上的5w USB充电头，和你们对比起来我是不是对它太坏了

- ## [小米手机充电器能给mac充电吗 - 小红书](https://www.xiaohongshu.com/explore/66d58a37000000001f016b32?xsec_token=AB36raZON7rhJOGKgOTp2CP19lw-O7OQ2_SZBPEkbc7rg=&xsec_source=pc_search&source=web_search_result_notes)
- 可以，小米这个充电器支持65w PD协议，兼容Mac

- [求问：苹果笔记本可以用90w的小米充电器吗 #不懂就问有问必答 #万能的小红书 出门不想带那么多充电器 - 小红书](https://www.xiaohongshu.com/explore/67a02f7c000000001800fdbe?xsec_token=ABe2aRwCPTUNI2eh71Dom8V9RUIjYcjLXJFQaYmjJD3kk=&xsec_source=pc_search&source=web_search_result_notes)
  - 我经常用65w氮化镓充。一点事都没有

- [小米充电器充Macbookpro - 小红书](https://www.xiaohongshu.com/explore/668107e4000000001d016265?xsec_token=ABnKza9r9cWVkWBcrFnQEixWaDHr-AD6HPAwyXjyghnnY=&xsec_source=pc_search&source=web_search_result_notes)
  - 用Mac充电器充手机，发现充的也挺快，而且没发现异常
  - 今天想试试手机充电器能不能充电脑，充了一会，电量有增加，系统信息显示27w

- MacBook对PD协议支持很全的，上至20V，下至9V，都可以充电，不像很多国产笔记本，只支持20V档位
- 我小米 14 的充电器拿来充 mac 还很快

- ## [自己总结手机和笔电充电器互充的注意事项 - 小红书](https://www.xiaohongshu.com/explore/67d2cb090000000006029e0b?xsec_token=ABG6d6mee-BXD05kT1s72Bc2B5lIldBwmav5XAb7e1JeA=&xsec_source=pc_search&source=web_search_result_notes)
- 移动设备充电器协议常见的有两种，一种普通dc充电器（无协议）；第二种是带协议的充电器，主要有qc、pd(pps)、ufcs等，还有各家手机商私有协议挺杂的，不妨统称pd充电器。

- ## [忘带💻电源结果发现手机充电线也能充… - 小红书](https://www.xiaohongshu.com/explore/6821ea190000000021019b91?xsec_token=AB7IcqjUbnYI73r3Laq2wuGuhtKqzA2XGPVKpwkd9DXB0=&xsec_source=pc_search&source=web_search_result_notes)
- 线不重要 头尽量用原装的

- 只要支持PD 充电就都能充啊
  - 苹果都是pd充电，是公版协议，除了华为的某些充电器，几乎所有手机品牌的充电器都可以充，不过功率多高就说不准了。不过苹果设备的充电，是可以长时间跑满功率的，你20w充电器充电脑，充电器要累瘫了

- 不能总用这种瓦数低的充电器充电脑 轻则损伤电池 严重的话就会跟我上一台电脑一样直接主板给烧了
  - 太扯犊子了这个发言，我的Air支持140w，原生充电线时候30w，就是说我一直这样用会把主板烧了？你这个怎么看怎么不对劲，真的服了在这里误导人
- Air苹果自己宣称140w，他的包装里面一直放的就是30w充电器，按照你的意思不就是不能用低瓦数的充电头，这不就是无解，或者Air包装盒里面的充电头给iPhone用？
  - 宣称140w是它最高支持140w的功率 原配的30w是它功率的最低标准 低于这个标准充电会造成损伤（转自Genius Bar工作人员）我所谓的低瓦数充电器是低于它自带的原装充电器瓦数
- 我去Genius Bar修电脑的时候工作人员跟我说的是主板烧了 因为我经常用小功率充电器边充电边使用 所有我就这么发出来 你杠就是你对喽

- ## [如果你有Mac那么你就不需要再买充电头了 - 小红书](https://www.xiaohongshu.com/explore/671b485e000000001b02e470?xsec_token=ABbW1fXGj4wn9zVrDpQ9rElRJTRkI14EqnX07TkY8QUls=&xsec_source=pc_search&source=web_search_result_notes)
- 其实Apple官方也说过Macbook 61W到140W的充电头可以为iphone充电。

- 我就用macbook充电器给ipad 和iphone充电。懒得买头头了

- 我是MacBook air ，手机电脑充了半年了通用

- ## 忽然想起来，Apple 主推自己的芯片之后，以后就没有for x86的macOS系统了吧？那么，以后也就没有黑苹果咧？
- https://twitter.com/choicky/status/1682953718004858882
- 对，而且win虚拟机其实也没了，虚拟出的arm的win并没有什么用
- 是的没错以后想要用hackintosh就不能用新硬件只能用老的

- 黑苹果也可以用arm芯片啊，而且成本更低

- ## [macos 如何实现 windows 的双击触摸板进行拖动 - V2EX](https://v2ex.com/t/846111)
- 触控板拖动有三种方式可以设置。
- 设置-辅助功能-指针控制-触控板选项-勾选启动拖移-不使用拖移锁定
  - 使用拖移锁定的意思是，拖移之后放开，重新移动手指还会继续拖移，直到你重新点击一下才会取消这个拖移的状态。
  - 不使用拖移锁定的意思是，单指轻轻双击之后（不用按下去）进行拖移，拖移之后放开一下立即移动还可以拖移，如果这个时间间隔稍长一点就不能在继续拖移了。
  - 三指拖移的意思是只要三个手指在触控板上移动就会触发拖移的状态。
