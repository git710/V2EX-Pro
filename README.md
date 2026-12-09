<div align="center">

# V2EX Pro

**给 V2EX 的 PC 端 + 手机端，双端增强套件**

无自建后端 · 双端四主题 · 原生级画廊看图 · 阅读、回复与个性化全面增强

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)
[![Tampermonkey](https://img.shields.io/badge/Tampermonkey-supported-2ea44f.svg)](https://www.tampermonkey.net/)
[![PC 端 + 手机端](https://img.shields.io/badge/platform-PC%20%7C%20H5-6f42c1.svg)](#功能)
[![No Backend](https://img.shields.io/badge/backend-none-success.svg)](#隐私与权限)

[**安装 PC 端**](#PC-端安装) · [**安装手机端**](#手机端安装) · [**功能**](#功能) · [**常见问题**](#常见问题)

</div>

> **每个套件必须成对安装。** 主脚本负责功能，样式脚本负责主题与布局；只装其中一个会出现「无样式」或「无功能」。

V2EX Pro 是一套运行在 Tampermonkey（或兼容管理器）里的用户脚本。它不改动 V2EX 服务端，也不接管你的账号，只在浏览器里补齐日常阅读、回复和个性化体验。PC 端与手机端两套实现按设备自动分流，可以同时安装、互不干扰。

## 功能

### 读帖与回复

- **PC 端弹框读帖**：列表点击标题就地展开完整主题，`Esc` 或点击遮罩关闭，列表状态与浏览位置不丢。
- **原生级图片查看器（双端）**：
  - **画廊联动**：点击正文或评论插图呼出深色毛玻璃查看器，自动聚合本帖所有图片并显示页码进度，支持 90° 旋转与防盗链穿透。
  - **PC 端沉浸体验**：弹窗看帖与独立页面无缝兼容；支持鼠标滚轮缩放、拖拽平移、双击智能变焦（1x ↔ 2x）与全套快捷键（`←`/`→`/`A`/`D` 翻页、`R` 旋转、`ESC` 安全退出）。
  - **手机端手势交互**：支持双指捏合缩放（Pinch-to-zoom）、双击变焦、左右滑动切图与主流的**向下滑动退出**（Pull-down Close），完美适配刘海屏安全区域。
- **外链新标签页打开**：第三方外链默认新标签打开，不丢失当前阅读上下文；智能识别站内资源，兼容官方站与镜像站，双端均提供独立开关。
- **楼中楼交给站方**：V2EX 已在站内 `/settings` 提供多种回复展示方式（含楼中楼）。脚本已**彻底移除自建楼中楼**（不再构建嵌套树、不再递归渲染子楼层）：打开主题独立页 `/t/` 时直接交还站方，站方的楼中楼 / 树形缩进 / 连线原样生效；浮层预览则按站方返回的 `data-depth` 真实层级做轻量树形缩进（子回复缩小头像 + 拐角连线），并保留「最新 / 最热 / 只看楼主」等站方没有的能力。
- **点击 @ 直达**：同页平滑滚动高亮，跨页自动跳转并定位楼层。
- **YOU 徽章**：自己的回复一眼可辨。
- **回复视图切换**（PC）：默认 / 最新 / 最热 / 只看楼主 / V2 原版。楼中楼的展示方式请用站方 `/settings`。
- **异步操作**：感谢、收藏、回复、隐藏均走异步请求，无需刷新整页。

### 大主题不卡不丢

- **高赞回复**：智能筛选高赞回复；跨页抓取带并发上限与均匀取样，避免只看到前几页。
- **短期缓存**：同一主题 10 分钟内复用高赞结果；感谢 / 取消感谢后自动失效重算。
- **长内容折叠**：长回复与长正文自动折叠；PC 端折叠阈值支持自由调节。

### 双端四主题

- **四套主题**：浅色 / 晨光 / 水色 / 深色，支持跟随系统；双端共享主题偏好。
- **PC 端专属**：卡片 / 简洁阅读模式、右侧栏折叠与拖拽排序、顶部导航显隐 / 排序 / 图标美化。
- **手机端专属**：小屏高密度排版、底部快捷工具菜单、节点导航排序与图标自定义。
- **统一设计 Token**：双端共用 `--v2p-*` CSS 变量体系，视觉风格高度一致。

### 社区工具

- **隐私模式（工作防窥，PC 端）**：自动对右侧栏个人卡片（头像、用户名、资产余额）与顶部敏感信息施加毛玻璃遮蔽，鼠标悬停时自动清晰，移开恢复模糊，从容应对背后路过。
- **用户标签**：本机优先、未登录可用；登录后同步至 V2EX 记事本，双端互通共用。
- **成员悬浮卡**：悬停头像或用户名查看编号、注册时间与简介（PC 端）。
- **Base64 工具箱**：划词解码、整页解析、文本转 Base64。
- **回复增强**：表情回复（Emoji + 贴吧表情）、Imgur 图片上传、楼层直达。
- **日常自动化**：每日首次打开静默签到；PC 端支持通知推送至钉钉 Webhook。

## 安装

前置条件：安装 [Tampermonkey](https://www.tampermonkey.net/)（或兼容管理器）。Chrome / Edge 用户需在扩展详情页开启「允许用户脚本」，参见 [官方说明](https://www.tampermonkey.net/faq.php?locale=zh&q=Q209)。

### PC 端安装

依次点击，**先样式、后主脚本**：

1. [安装 PC 端样式脚本](https://raw.githubusercontent.com/git710/V2EX-Pro/main/v2ex-PC/V2EX-Pro-PC-style.user.js)
2. [安装 PC 端主脚本](https://raw.githubusercontent.com/git710/V2EX-Pro/main/v2ex-PC/V2EX-Pro-PC.user.js)

### 手机端安装

同样**先样式、后主脚本**：

1. [安装手机端样式脚本](https://raw.githubusercontent.com/git710/V2EX-Pro/main/v2ex-H5/V2EX-Pro-H5-style.user.js)
2. [安装手机端主脚本](https://raw.githubusercontent.com/git710/V2EX-Pro/main/v2ex-H5/V2EX-Pro-H5.user.js)

> 安装后打开或刷新 [V2EX](https://www.v2ex.com/)。若点击链接只显示源码文本，请在脚本管理器里「新建脚本」粘贴保存。

### 镜像站支持

双端脚本均原生支持官方站与镜像站 [global.v2ex.co](https://global.v2ex.co/)：
- 登录态、接口请求、签到一律沿用**当前所在站点**，绝不跨站打到官网。
- **智能外链识别**：在镜像站点击他人分享的 `v2ex.com/t/...` 链接仍视为站内，不会跳出当前站点。
- 本地配置按站点（origin）独立存储，互不干扰。

### 常用入口

| 需求 | PC 端入口 | 手机端入口 |
| :--- | :--- | :--- |
| **打开设置** | 顶部「脚本设置」或油猴菜单 →「脚本设置」 | 右下角「V2EX Pro 工具」→ 脚本设置（或 `/settings#v2p`） |
| **切换主题** | 顶部主题按钮 | 顶部主题按钮 |
| **图片查看** | 点击正文 / 回复中任意图片 | 点击正文 / 回复中任意图片 |
| **楼层直达** | 右侧悬浮坞的楼层输入框 | 工具菜单 → 楼层直达 |
| **Base64** | 详情右上角或悬浮坞 B64 按钮 | 工具菜单 → 解析本页 Base64 / 文本转 Base64 |
| **隐私模式** | 脚本设置 → 开启「隐私模式（防窥）」 | — |
| **回复定位** | 回复工具栏「上下文」 | 点击 @ 链接定位 / 楼层直达 |

## PC 端亮点功能

- **沉浸阅读**：弹框就地看帖、内置多图画廊查看器（滚轮缩放 / 拖拽 / 旋转 / 全套快捷键）、智能外链新标签页打开、回复上下文溯源。
- **排版定制**：四套主题（浅色/晨光/水色/深色）、卡片 / 简洁阅读模式、右侧栏拖拽排序、顶部导航自定义。
- **高阶效率**：工作防窥隐私模式（敏感信息自动毛玻璃+悬停显现）、高赞回复均匀采样与短期缓存、长文自动折叠、Base64 划词解析、用户标签（同步记事本）、通知推送钉钉 Webhook、每日静默签到。

## 手机端亮点功能

- **触屏手势**：小屏高密度排版重构、全手势图片查看器（双指捏合缩放 / 左右滑动切图 / 下滑手势退出 / 双击变焦）。
- **移动交互**：右下角快捷工具菜单、楼层直达、外链新标签页安全打开、回复编辑实时预览。
- **云端同步**：支持 WebDAV 同步主题与导航配置、用户标签双端互通、每日静默签到。

## 从上游版本迁移

PC 端衍生自 [zyronon/V2Next](https://github.com/zyronon/V2Next-script)。手机端的情况是两层：官方 [coolpace/V2EX Polish](https://github.com/coolpace/V2EX_Polish) 本身不支持手机端，本项目的手机端实现是在 [thinktip/V2ex-Polish-Plus](https://github.com/thinktip/V2ex-Polish-Plus) 这个手机端改造版基础上继续开发的。

若此前装过上述任一上游脚本或 Greasy Fork 版本：

1. **脚本名与命名空间已变更**，不会自动覆盖。先在脚本管理器中删除或停用旧的 V2Next / V2EX Polish / V2EX Plus 条目，再安装本仓库脚本，避免同一功能被加载两次。
2. **配置能否沿用取决于键名**：PC 端配置在 `localStorage.v2ex-config`，手机端主题偏好在 `localStorage.user_preferred_theme_mode`。键名相同则配置保留，否则需重新设置。
3. **用户标签**：登录后从当前站点的 V2EX 记事本读取；未登录时仅保存在本机。
4. **文件命名已统一**为主脚本 `*.user.js` / 样式脚本 `*-style.user.js`，从旧版本升级请删除旧条目后重装。
5. **楼中楼已交还站方**：脚本自建的嵌套回复（数据构建、递归渲染与相关样式）已完全删除。主题独立页 `/t/` 直接呈现站方原样；浮层预览按站方 `data-depth` 层级做轻量树形缩进，PC「回复视图」保留最新 / 最热 / 只看楼主 / V2 原版；手机端不再重排楼层。旧配置里若存着楼中楼类型会自动迁移到「V2 原版」，无需手动改。需要站方多种楼中楼样式时请用站内 `/settings`。

## 常见问题

**Q：只装一个脚本可以吗？**

A：不可以。主脚本负责功能，样式脚本负责主题与布局。

**Q：PC 端和手机端可以同时安装吗？**

A：可以。两套脚本通过视口宽度 / UA 判断运行环境，互不干扰；同一浏览器装四份脚本是正常用法。

**Q：需要登录 V2EX 吗？**

A：浏览、回复阅读等基础增强不需要登录。自动签到、用户标签同步记事本、通知推送等需要登录；未登录时用户标签仅保存在本机。

**Q：配置和数据存在哪里？**

A：主题、布局和大部分选项保存在浏览器 `localStorage`；PC 端用户标签登录后同步到 V2EX 记事本；手机端主题与导航配置可选同步到你自己的 WebDAV。没有本项目自己的服务器。

**Q：支持镜像站吗？**

A：支持官方站与 `global.v2ex.co`。配置按站点分别保存，登录态与请求都留在当前站点。

**Q：和 V2Next / V2EX Polish 冲突吗？**

A：脚本名与命名空间不同，不会自动覆盖。请先删除或停用旧脚本，避免同一功能被加载两次。

**Q：脚本没有生效，怎么排查？**

A：依次确认：脚本管理器已启用；同一套件的主脚本 + 样式脚本都已安装；当前站点在 `@match` 范围内；浏览器允许用户脚本；控制台没有 `[V2EX Pro]` 前缀报错。仍无法解决时，带上脚本版本、浏览器版本和复现步骤提 Issue。

## 隐私与权限

- 脚本仅在 `https://v2ex.com/*`、`https://*.v2ex.com/*` 与 `https://global.v2ex.co/*` 下运行。
- 没有自建后端，不收集、不上传统计数据。
- 主题与布局偏好保存在浏览器 `localStorage`；用户标签未登录时保存在本机（`GM` / `localStorage`），登录后同步到当前站点的 V2EX 记事本。
- 手机端主脚本声明了 `@connect *`：WebDAV 同步允许填写任意自建服务器地址，域名无法静态枚举。其余出网请求仅涉及下方列出的域名。
- WebDAV 的地址 / 账号 / 密码仅保存在本地 `GM` 存储中，**不会提交到本仓库**。
- 自动签到使用你自己的 V2EX 登录态；图片上传只在你主动操作时发送到 Imgur。
- **请勿提交** `.env`、浏览器存储导出、Token、证书或本机配置（`.gitignore` 已覆盖常见项）。

## 第三方依赖

仓库自身不提供任何服务器，但脚本运行时会访问以下第三方资源。它们**不属于本仓库**，可用性不受本项目维护：

| 用途                                                      | 来源                                                               | 出现位置                                |
| --------------------------------------------------------- | ------------------------------------------------------------------ | --------------------------------------- |
| jQuery 3.7.1（双端）/ Vue 3.5.21、Day.js 1.11.18（PC 端） | jsDelivr CDN                                                       | `@require`（已附 `#sha256` 完整性校验） |
| 图标数据                                                  | `api.iconify.design`（回退 `api.simplesvg.com`、`api.unisvg.com`） | PC 端主逻辑 Iconify 运行时              |
| 热门主题跳转地址                                          | `v2hotlist.vercel.app`                                             | PC 端主逻辑 `DefaultVal.hotUrl`         |
| Imgur 图片代理                                            | `img.noobzone.ru`                                                  | PC 端主逻辑 `DefaultVal.imgurProxy`     |
| 图床 / 表情图片                                           | `i.imgur.com`、`api.imgur.com`                                     | 图片上传与表情回复                      |
| 钉钉通知                                                  | `oapi.dingtalk.com`                                                | PC 端通知接管（需自行配置 Webhook）     |

修改 PC 端主逻辑里 `DefaultVal` 的 `hotUrl` / `imgurProxy`，或自建服务后指向自己的地址即可。`hotUrl` 失效时会自动回退到仓库地址，不会阻断页面。

## 目录结构

```
.
├── v2ex-PC/
│   ├── V2EX-Pro-PC.user.js          # PC 端主逻辑（Vue 应用、油猴菜单、设置面板）
│   └── V2EX-Pro-PC-style.user.js    # PC 端样式（document-start 注入，防主题闪烁）
├── v2ex-H5/
│   ├── V2EX-Pro-H5.user.js          # 手机端主逻辑
│   └── V2EX-Pro-H5-style.user.js    # 手机端样式
├── bump-version.mjs                 # 批量递增四个脚本的 @version
├── LICENSE                          # GPL-3.0
└── README.md
```

### 本地开发

项目没有构建步骤，直接编辑 `.user.js` 后在脚本管理器中重新加载即可。提交前建议执行：

```bash
node --check v2ex-PC/V2EX-Pro-PC.user.js
node --check v2ex-PC/V2EX-Pro-PC-style.user.js
node --check v2ex-H5/V2EX-Pro-H5.user.js
node --check v2ex-H5/V2EX-Pro-H5-style.user.js
node bump-version.mjs --dry-run
```

## 发布渠道

| 渠道        | 地址                                                  | 说明                     |
| ----------- | ----------------------------------------------------- | ------------------------ |
| GitHub      | [git710/V2EX-Pro](https://github.com/git710/V2EX-Pro) | 源码、Issue 与更新主入口 |
| Greasy Fork | 准备中                                                | 上架后可搜索、一键安装   |

## 致谢

本项目是已有开源工作的衍生实现，感谢以下作者与项目：

- **[zyronon/V2Next](https://github.com/zyronon/V2Next-script)** —— PC 端实现基础。感谢原作者 [zyronon](https://github.com/zyronon)。
- **[coolpace/V2EX Polish](https://github.com/coolpace/V2EX_Polish)** —— 手机端的原始设计与实现来源。感谢原作者 [coolpace](https://github.com/coolpace)。
- **[thinktip/V2ex-Polish-Plus](https://github.com/thinktip/V2ex-Polish-Plus)** —— 把 V2EX Polish 改造成支持手机端的版本，本项目的手机端在其基础上继续开发。感谢作者 [thinktip](https://github.com/thinktip)。

也感谢所有上游贡献者与 V2EX 社区。

## 许可

本仓库以 **GPL-3.0** 发布，详见 [LICENSE](LICENSE)。二次分发需同样以 GPL-3.0 发布。

代码衍生自多个上游项目，它们的许可情况并不一致：V2Next 未声明许可证，V2EX Polish 为 MIT。本项目选择以 GPL-3.0 发布，无论上游采用何种许可，均保留原作者 zyronon（V2Next）、coolpace（V2EX Polish）与 thinktip（V2ex-Polish-Plus）的署名与来源说明。

## 反馈

遇到问题请提 [Issue](https://github.com/git710/V2EX-Pro/issues)。反馈时建议附上：

- 使用的脚本与版本号（油猴面板可见）
- 浏览器与操作系统
- 控制台（F12 → Console）中 `[V2EX Pro]` 前缀的报错信息
- 复现步骤

<div align="center">

如果 V2EX Pro 对你有帮助，欢迎点一个 Star。

</div>
