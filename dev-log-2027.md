---
title: dev-log-2027
tags: [dev-log]
created: 2027-01-01T13:44:38.378Z
modified: 2027-01-01T13:44:43.542Z
---

# dev-log-2027

# guide

# tools

```shell
# delete all node_modules folders recursively
find . -name 'node_modules' -type d -prune -exec rm -rf '{}' + && find . -name 'dist' -type d -prune -exec rm -rf '{}' + && find . -name '.vite' -type d -prune -exec rm -rf '{}' + && find . -name '.next' -type d -prune -exec rm -rf '{}' +
# maybe prefix sudo
find . -name 'node_modules' -type d -prune -exec rm -rf '{}' + 
rm package-lock.json node_modules/.package-lock.json

# 格式化当前包，注意在子文件夹执行命令也会从package.json目录开始格式化整个包
prettier --write ' **/* .{js,jsx,ts,tsx,json}' --ignore-unknown
eslint --ext .js,.ts,.tsx --quiet --fix . 
# 👀 npm i 有时很慢，原因可能是代理客户端的dns/缓存异常， 优先重启clash
  DEBUG=* npm i --no-audit --loglevel silly
DEBUG=* npm i --legacy-peer-deps --no-audit --loglevel=silly
DEBUG=* npm i --legacy-peer-deps --no-audit --loglevel=silly --registry=https://registry.npmmirror.com
npm --registry=https://registry.npmmirror.com install   axios
yarn add axios --registry=https://registry.npmjs.org/  
pnpm install --loglevel=debug --registry=https://registry.npmmirror.com  
export https_proxy=http://127.0.0.1:7890;export http_proxy=http://127.0.0.1:7890;export all_proxy=socks5://127.0.0.1:7890
$$('[contenteditable]')
# 先打开一次discord确保下载了更新
flatpak run com.discordapp.Discord --proxy-server="socks5://127.0.0.1:7897"
betterdiscordctl -i flatpak install
npx create-strapi@latest --ts --use-npm --git-init  --example --skip-cloud --skip-db    --quickstart ./emptyFolder
vite --host 0.0.0.0 --port 8080
serve -p 9000 --cors
HOST=0.0.0.0 PORT=8080 react-scripts start
next dev -H 0.0.0.0 -p 3000

npm i -g npm yarn pnpm corepack serve @dotenvx/dotenvx 
@ooxml-dev/cli
@kimuson/claude-code-viewer  @github/copilot
@openai/codex @opencode/cli command-code
npm up -g cf skills @getpaseo/cli @earendil-works/pi-coding-agent @deepseek-ai/dsh 
```

# dev-tips
- goal-to 增强特色
  - editor
  - crud
  - 业务系统与架构增强: lasuite-docs, knowledgebase, cms
  - 📌 pdf-editor
  - 📌 export-ppt
  - 📌 fix text/Chinese
  - translation: 一键翻译 pdf/ppt
  - reuse bg/graphics/fonts

- recheck
  - 注册微信号
  - 支付卡备用: bybit, krak
  - estk plus的EID更像苹果 ~ 116
  - voxi话费代充储备金
  - 100左右iphone用于支付

- card
  - 准备 iphone se2, 用于减少 voxi 激活或客服要求提供时的风控
  - azure: outlook client id
  - gate需要10u
  - [Roogoo虚拟卡：仅需身份证，零开卡费，跨境支付新选择 _202603](https://www.nodeseek.com/post-641888-1)
    - 首张卡片完全免收开卡费，但需要预存至少10USDT（约10美元）用于激活卡片, 激活后可直接用于消费
    - 删卡需要先充值
  - savo: 新加坡卡bin--注意费率坑点
  - gopay: 90+$5, 似乎拉闸了?
  - 打印机: 快递面单、商品面单

- dev-to
  - voxi stock
  - sim delivery
  - 0112 取消 google workspace 订阅， 保留域名
- dev-log
  - ?
# dev-01

## 0101
