# JobsProds · 产品总览

![Catalog Products](https://img.shields.io/badge/catalog-Products-0369a1)

![Jobs出品，必属精品](https://picsum.photos/1500/400)

<!-- jobs-toc:start -->
<!-- jobs-toc:source {"v":2,"token":"[toc]"} -->
<details>
<summary>📚 目录（点击展开 / 收起）</summary>

- [🔥 前言](#%E5%89%8D%E8%A8%80)
- [一、产品一览](#projects)
  - [1.1、子模块与版本](#submodules)
- [二、产品功能与验证进度](#capabilities)
- [三、源码目录与组件接入](#integration)
- [四、管理工作台与服务监控](#workbenches)
- [五、部署与发布](#delivery)
- [六、文档目录与 Git 过滤器](#markdown)

</details>
<!-- jobs-toc:end -->

---

## 🔥 <span id="前言">前言</span>

> 当前总行数：102（有效行，不计空行、以 # 开头的行和代码围栏行，代码正文计入）

JobsProds 汇集 **13 个一级产品工程**。其中 12 个产品通过 [**Git**](https://git-scm.com/) [子模块](#submodules)管理，[JobsEmailVerification](https://github.com/JobsKits/JobsEmailVerification) 已独立建仓，尚未登记为父仓子模块。同一产品的各端放在一起，独立中间件与宿主平级。

## 一、<span id="projects">产品一览</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

> 在线阅读请点「仓库」进入 [**GitHub**](https://github.com/) 项目首页。本地检出子模块后，点工程名可查看支持平台、接入方式与验证范围。

| 工程 | 交付范围 | 入口 |
| --- | --- | --- |
| [语言学习（单机版）](./语言学习（单机版）/README.md) | iOS／iPadOS 原生版、Flutter 应用与桌面工具 | [仓库](https://github.com/JobsKits/JobsLanguageLearning) · [项目代码](./语言学习（单机版）/代码/项目代码/) · [接入示例](./语言学习（单机版）/代码/接入示例/README.md) · [待办](./语言学习（单机版）/TODO/TODO.md) · [构建与发布](./语言学习（单机版）/.github/Distribution/README.md) |
| [JobsDeviceInfo](./JobsDeviceInfo/README.md) | 电脑与手机浏览器配对，使用 [Cloudflare 采集站](https://jobs-device-info-pages.pages.dev/) | [仓库](https://github.com/JobsKits/JobsDeviceInfo) · [项目代码](./JobsDeviceInfo/代码/项目代码/) · [接入示例](./JobsDeviceInfo/代码/接入示例/README.md) · [待办](./JobsDeviceInfo/TODO/TODO.md) · [构建与发布](./JobsDeviceInfo/.github/Distribution/README.md) |
| [JobsEmailVerification](./JobsEmailVerification/README.md) | 多业务邮箱验证，数字码、邮件确认链接与通道总控 | [快速开始](./JobsEmailVerification/README.md#quick-start) · [架构与流程图](./JobsEmailVerification/README.md#architecture) · [需求](./JobsEmailVerification/需求/README.md) · [接口](./JobsEmailVerification/代码/接口契约/README.md) · [示例](./JobsEmailVerification/代码/接入示例/README.md) · [部署](./JobsEmailVerification/部署/README.md) · [验收](./JobsEmailVerification/测试/README.md) |
| [JobsInlineAsk](./JobsInlineAsk/README.md) | MacOS、Windows 桌面版 VS Code 扩展 | [仓库](https://github.com/JobsKits/JobsInlineAsk) · [项目代码](./JobsInlineAsk/代码/项目代码/) · [接入示例](./JobsInlineAsk/代码/接入示例/README.md) · [待办](./JobsInlineAsk/TODO/TODO.md) · [官网](https://jobskits.github.io/JobsInlineAsk/) · [自动发布](./JobsInlineAsk/官网/README.md#pages) · [构建与发布](./JobsInlineAsk/.github/Distribution/README.md) |
| [学术服务平台](./学术服务平台/README.md) | 陈泉羽项目，商城、管理端与后端服务 | [仓库](https://github.com/JobsKits/AcademicServices) · [项目代码](./学术服务平台/代码/项目代码/) · [接入示例](./学术服务平台/代码/接入示例/README.md) · [待办](./学术服务平台/TODO/TODO.md) · [构建与发布](./学术服务平台/.github/Distribution/README.md) · [本地备份说明](./学术服务平台/work/README.md) |
| [啄木鸟维修平台](./啄木鸟维修平台/README.md) | 李林哲项目，工单服务、维修工作台与移动端 | [仓库](https://github.com/JobsKits/fixBird2) · [项目代码](./啄木鸟维修平台/代码/项目代码/) · [接入示例](./啄木鸟维修平台/代码/接入示例/README.md) · [待办](./啄木鸟维修平台/TODO/TODO.md) · [官网](./啄木鸟维修平台/官网/) · [离线首页](./啄木鸟维修平台/官网/index.html) · [构建与发布](./啄木鸟维修平台/.github/Distribution/README.md) |
| [JobsIM](./JobsIM/JobsIM@1/README.md) | 自托管通讯服务与七种客户端，基础版和标准版支持[注册图形验证码、注册后身份绑定](./JobsIM/JobsIM@1/部署/README.md#contact-verification)与应用内客服找回，iOS 注册图形码到期自动刷新。普通用户注册、登录、找回和修改密码共用[实例密码下限](./JobsIM/JobsIM@1/官网/README.md#deployment-modes)，本地调试至少 4 个字符，线上至少 15 个字符。官网与 Web 提供十语和三种主题，[演示手机](./JobsIM/JobsIM@1/官网/index.html#demo)可独立切换语言与明暗。标准版开发中 | [仓库](https://github.com/JobsKits/JobsIM) · [基础版](./JobsIM/JobsIM@1/README.md) · [标准版](./JobsIM/JobsIM@2/README.md) · [项目代码](./JobsIM/JobsIM@1/代码/项目代码/) · [接入示例](./JobsIM/JobsIM@1/代码/接入示例/README.md) · [待办](./JobsIM/JobsIM@1/TODO/TODO.md) · [项目依赖](./JobsIM/JobsIM@1/代码/项目依赖/README.md) · [官网](./JobsIM/JobsIM@1/官网/index.html) · [构建与发布](./JobsIM/JobsIM@1/.github/Distribution/README.md) |
| [JobsIMKits](./JobsIMKits/README.md) | 聊天组件 SDK | [仓库](https://github.com/JobsKits/JobsIMKits) · [项目代码](./JobsIMKits/代码/项目代码/) · [接入示例](./JobsIMKits/代码/接入示例/README.md) · [待办](./JobsIMKits/TODO/TODO.md) · [官网](./JobsIMKits/官网/index.html) · [构建与发布](./JobsIMKits/.github/Distribution/README.md) |
| [JobsMobileDB](./JobsMobileDB/README.md) | 跨端本地数据库 SDK · [第三方声明](./JobsMobileDB/代码/项目代码/ThirdPartyNotices.txt) | [仓库](https://github.com/JobsKits/JobsMobileDB) · [项目代码](./JobsMobileDB/代码/项目代码/) · [接入示例](./JobsMobileDB/代码/接入示例/README.md) · [待办](./JobsMobileDB/TODO/TODO.md) · [官网](./JobsMobileDB/官网/) · [离线首页](./JobsMobileDB/官网/index.html) · [构建与发布](./JobsMobileDB/.github/Distribution/README.md) |
| [JobsRelayKits](./JobsRelayKits/README.md) | 网络中继与组网服务 | [仓库](https://github.com/JobsKits/JobsRelayKits) · [项目代码](./JobsRelayKits/代码/项目代码/) · [接入示例](./JobsRelayKits/代码/接入示例/README.md) · [待办](./JobsRelayKits/TODO/TODO.md) · [官网](./JobsRelayKits/官网/) · [离线首页](./JobsRelayKits/官网/index.html) · [构建与发布](./JobsRelayKits/.github/Distribution/README.md) |
| [JobsRemote](./JobsRemote/README.md) | 远程协助浏览器端、移动端与桌面端 | [仓库](https://github.com/JobsKits/JobsRemote) · [项目代码](./JobsRemote/代码/项目代码/) · [接入示例](./JobsRemote/代码/接入示例/README.md) · [待办](./JobsRemote/TODO/TODO.md) · [项目依赖](./JobsRemote/代码/项目依赖/README.md) · [官网](./JobsRemote/官网/) · [离线首页](./JobsRemote/官网/index.html) · [构建与发布](./JobsRemote/.github/Distribution/README.md) |
| [JobsRemoteKits](./JobsRemoteKits/README.md) | 原生与浏览器 SDK | [仓库](https://github.com/JobsKits/JobsRemoteKits) · [项目代码](./JobsRemoteKits/代码/项目代码/) · [接入示例](./JobsRemoteKits/代码/接入示例/README.md) · [待办](./JobsRemoteKits/TODO/TODO.md) · [官网](./JobsRemoteKits/官网/) · [离线首页](./JobsRemoteKits/官网/index.html) · [构建与发布](./JobsRemoteKits/.github/Distribution/README.md) |
| [JobsOCR](./JobsOCR/README.md) | 离线文字识别核心与命令行工具 | [仓库](https://github.com/JobsKits/JobsOCR) · [项目代码](./JobsOCR/代码/项目代码/) · [接入示例](./JobsOCR/代码/接入示例/README.md) · [待办](./JobsOCR/TODO/TODO.md) · [官网](./JobsOCR/官网/index.html) · [iOS Bazel 构建](./JobsOCR/README.md#bazel-ios) · [共享源码核对](./JobsOCR/Bazel/check_consumers.rb) · [构建与发布](./JobsOCR/.github/Distribution/README.md) · [技术来源与第三方署名](./JobsOCR/NOTICE) |

### 1.1、<span id="submodules">子模块与版本</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

父仓用 [`.gitmodules`](./.gitmodules) 登记目录、克隆地址和跟踪分支，用 gitlink 锁定每份代码。其中 12 个产品对应 13 个由父仓直接管理的子模块。两个 JobsIM 工作区放在同一个 [JobsIM 目录](./JobsIM/)下，该目录只做分组。[JobsIM/JobsIM@1](./JobsIM/JobsIM@1/README.md) 跟踪 `main`，[JobsIM/JobsIM@2](./JobsIM/JobsIM@2/README.md) 跟踪 `standard`。两期都从 `../JobsIM.git` 克隆，[共用官网](./JobsIM/JobsIM@1/官网/index.html#editions)展示产品最前一期的进度，由 `main` 统一发布。其余项目跟踪 `main`。下表演示两期相对地址如何解析。

| 父仓来源 | 子模块克隆地址 |
| --- | --- |
| `https://github.com/JobsKits/JobsProds.git` | `https://github.com/JobsKits/JobsIM.git` |
| `git@github.com:JobsKits/JobsProds.git` | `git@github.com:JobsKits/JobsIM.git` |
| `ssh://git@example.org:2222/team/JobsProds.git` | `ssh://git@example.org:2222/team/JobsIM.git` |

- 除两期 JobsIM 外，还有三个目录与远端仓名不同。语言学习（单机版）对应 `JobsLanguageLearning`，学术服务平台对应 `AcademicServices`，啄木鸟维修平台对应 `fixBird2`。其余八项同名。
- [语言学习（单机版）](./语言学习（单机版）/.gitmodules)继续管理 [分级英语词典](https://github.com/JobsKits/JobsEnglishWordBook)、[日语汉字点读](https://github.com/JobsKits/JobsKanjiByJap)和[多语种拼读表](https://github.com/JobsKits/JobsRussianTrainer)。递归检出时，这三项的相对地址按语言学习仓库的远端解析。
- 在父仓运行 `git submodule status --recursive` 查看各层提交。父仓发布后，在新克隆且工作区干净的副本中运行 `git submodule update --init --recursive`，按锁定版本检出。各子仓须能访问且保有对应提交。
- 子仓中尚未提交的工作不会随父仓分发。更新版本时，先在对应子仓提交，再锁定父仓指针。发布时依次推送 JobsIM 的 `main`、`standard`，确认子仓提交在远端可用后再推送父仓。已归集元数据的工程通过 `.git` 文件指向父仓 `.git/modules/`，迁移时请保留完整父目录。

## 二、<span id="capabilities">产品功能与验证进度</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

<span id="engineering-scores">**七个项目的官网评分**</span>　点击总分可查看分项满分、验证依据和失分原因。黄底红色粗体标出不足和待验内容。各项目按自己的验收范围计分，分数不代表需求完成率，跨产品不作排名。

| 项目 | 总分 | 评分依据 | 分项得分 |
| --- | ---: | --- | --- |
| JobsIM | [75/100](./JobsIM/JobsIM@1/官网/index.html#engineering-score) | 2026-12-22 · 消息、账号、服务及客户端抽查 | 20 + 15 + 15 + 15 + 10 |
| JobsIMKits | [96/100](./JobsIMKits/官网/index.html#engineering-score) | 2026-12-20 · 聊天组件可靠性复测 | 30 + 24 + 19 + 13 + 10 |
| JobsMobileDB | [96.5/100](./JobsMobileDB/官网/index.html#engineering-score) | 2026-12-20 · 数据库普通消息与磁盘提交复测 | 30 + 25 + 18 + 13.5 + 10 |
| JobsRelayKits | [79/100](./JobsRelayKits/官网/index.html#engineering-score) | 2026-12-22 · 生产成熟度，三方功能评测单列 | 22 + 15 + 13 + 8 + 13 + 8 |
| JobsRemote | [65/100](./JobsRemote/官网/index.html#engineering-score) | 2026-12-22 · 屏幕共享开发预览版 | 20 + 15 + 15 + 10 + 5 |
| JobsRemoteKits | [80/100](./JobsRemoteKits/官网/index.html#engineering-score) | 2026-12-22 · 授权、输入与宿主接入 | 20 + 20 + 15 + 15 + 10 |
| JobsOCR | [75/100](./JobsOCR/官网/index.html#engineering-score) | 2026-12-22 · Windows 11 ARM64 虚拟机两组共 16 次识别通过。iPhone 13 通过系统文件选择器选图并识别，三行文字与官网一致。[平台验证范围](./JobsOCR/README.md#verification) | 15 + 15 + 20 + 10 + 15 |

- <strong id="jobsim">[JobsIM](./JobsIM/JobsIM@1/README.md)</strong><br>
  个人和团队的自托管即时通讯。[官网](./JobsIM/JobsIM@1/官网/index.html)首页轮播跨端介绍和[数据库与版本](./JobsIM/JobsIM@1/官网/index.html#databases)，按平台逐行展示实际导入的系统框架与模块，省略空行。「产品线」汇集七端概览、互动体验和版本与功能，悬停设备插画可看三维通信动效。[中间件](./JobsIM/JobsIM@1/官网/index.html#middleware)介绍 JobsMobileDB 与 JobsIMKits。[三期互动体验](./JobsIM/JobsIM@1/官网/index.html#demo)按移动端、PC 端、Web 端展示。移动端可切换直板、折叠和展开。iOS 的 [iPhone Duo 适配](./JobsIM/JobsIM@1/需求/IM功能验收表.md/IM功能验收表.md#ios-duo-layout)覆盖导航留白、聊天换行与悬浮会话，已做模拟器回归，真机待验。移动端和原生 PC 端各自预填虚拟账密，点登录后可手动收发文字、表情、图片与文件。可体验登录前设置、登录与注册动效、找回密码、个人中心和断网重连。从联系人或消息页向右拖动可[挂起聊天](./JobsIM/JobsIM@1/需求/IM需求明细表.md/IM需求明细表.md#park-chat)，悬浮球支持拖动吸边、多条切换、左滑移除和摇动清空。iOS「全部已读」同步清除本机三处角标，删除群会话也会从联系人群聊隐藏。头像右上角用红字标明群主和管理员。切换收藏时保留阅读位置。PC 端包含 MacOS、WindowsOS 和 CLI。标准版增加通话设备切换与收藏分页，进阶版仅预览私密消息到期。[各期维护入口](./JobsIM/AGENTS.md)。新增 [MacOS](./JobsIM/JobsIM@1/代码/项目代码/项目代码/MacOS/README.md) 与 [WindowsOS](./JobsIM/JobsIM@1/代码/项目代码/项目代码/WindowsOS/README.md) 两款独立原生桌面试用版，可[添加和切换账号](./JobsIM/JobsIM@1/.项目相关报告/资产盘点/原生桌面/iOS功能对照.md#account-switch)、添加好友、私聊、群聊和传文件。调试连接默认收起，自动带入当前部署地址和公开证书。支持忘记密码、记住密码、本机登录历史和[登录后设置](./JobsIM/JobsIM@1/.项目相关报告/资产盘点/原生桌面/iOS功能对照.md#desktop-status)。登录页的[纸飞机](./JobsIM/JobsIM@1/.项目相关报告/资产盘点/原生桌面/JobsIM-Flight.mp4)绕行后落回图标。两端已做连接校验，Windows 窗口仍待实机验证。[桌面版适用范围](./JobsIM/JobsIM@1/.项目相关报告/资产盘点/README.md#native-desktop)。[JobsIMKits 网页单聊语音](./JobsIMKits/README.md#host-voice)由宿主按会话授权，支持倒计时、结束前三声提示和自动挂断。受信宿主可[代注册老师账号](./JobsIM/JobsIM@1/代码/项目代码/后端/Go/接口契约/README.md#host-teacher)，老师首次登录须改密。[官网](./JobsIM/JobsIM@1/官网/README.md)沿用 `/website/`，可拖动地球、点击放飞纸飞机，查看[各端数据库与版本](./JobsIM/JobsIM@1/官网/README.md#databases)、[JobsMobileDB 跨端架构图](./JobsIM/JobsIM@1/README.md#jobs-mobile-db-architecture)和 [JobsIMKits 按业务限时的示例](./JobsIM/JobsIM@1/官网/README.md#jobsim-kits)。蓝色气泡与白色纸飞机作为 JobsIM 品牌图标。官网右下角和接入 JobsIMKits 的 Web、Flutter 客服入口统一用蓝底白色耳麦。支持私聊、群聊、附件、一对一视频通话和弱网下的多端接续。iOS 业务请求使用 JobsNetworking 和 Alamofire，聊天播放前显示语音时长，展开工具面板时消息列表跟随输入栏调整。iOS 联系人按待处理发起人显示角标，星标可在主列表折叠，建群成功后直接进入新群。联系人导航搜索出现时完整标题左移。位置确认后即时显示，弱网可重发同一条消息，视频显示首帧。桌面浏览器采用双栏设置，手机网页按 iOS 设置分组。官网页头右侧可切换主题和语言，Banner 右下角提供可悬停放大的部署入口二维码。基础版和标准版的自托管首页标出当前模式，点击可[对比本地调试和线上模式](./JobsIM/JobsIM@1/官网/index.html#deployment)。临时分享调试网页仍按本地调试显示。部署与架构图的 README 链接靠右对齐。访客可通过 JobsIMKits 发起文字及附件咨询，管理员在后台查看和回复，并可核对功能开关的当前状态。调试后台在浏览器会话内保持登录，支持失效旧会话的重新登录。[**MacOS**](https://www.apple.com/macos/) 部署会[复用已核验的工具](./JobsIM/JobsIM@1/部署/MacOS/README.md#tool-cache)，同版重复启动无需重新下载。调试穿透成功后，可在部署终端直接扫三个入口码。从[运行菜单](./JobsIM/JobsIM@1/README.md#deployment)打开命令行用户端时，原窗口保留部署结果。独立窗口默认中文，输入 `help` 打开 [**fzf**](https://formulae.brew.sh/formula/fzf) [操作菜单](./JobsIM/JobsIM@1/代码/项目代码/项目代码/CLI/README.md#cli-help)，可直接注册或找回密码，登录后显示用户名并保持在线，上下键可回看命令。可管理好友和个人资料。输入 `chat` 选择好友发起单聊，或直接进入已有会话。单聊和群聊自动显示来信。发送成功不打印回执，失败可用 `/error` 查看详情。缺少凭据助手时，选择「注册」后直接设置密码。账号保留，退出客户端后重新登录。[调试实例归零](./JobsIM/JobsIM@1/部署/README.md#database-reset)同步清理本机该实例的 CLI 登录记录和消息库。部署机交互终端显示调试管理员，部署机直连已信任的局域网后台可预填调试登录表单。业务与独立恢复日志使用 PostgreSQL 19.x。Windows 在确认数据库与工具后才交接旧实例，Linux 补齐 fzf 先确认。六个系统各有一对按系统命名的脚本包，包内分别提供部署和反部署流程图。 [部署说明](./JobsIM/JobsIM@1/部署/README.md) · [通信和弱网常见问题](./JobsIM/JobsIM@1/需求/FAQ.md/FAQ.md) · [JobsIMKits 接入](./JobsIMKits/README.md) · [JobsMobileDB 已接入 13 个演示工程，未切换聊天库](./JobsMobileDB/README.md) · [iOS 依赖管理与下载重试](./JobsIM/JobsIM@1/代码/项目代码/项目代码/iOS/README.md#native-project-support)。移动目录后需[逐期刷新并核对 Pods 配置](./JobsIM/JobsIM@1/代码/项目代码/项目代码/iOS/README.md#relocate-pods)。两期已通过 iOS 模拟器和 iPhone 目标编译，标准版使用隔离测试收据，未在真机运行。

  **中间件验证**　[JobsIMKits 回归](./JobsIMKits/官网/index.html#test-report)与[JobsMobileDB 真机与本机压测](./JobsMobileDB/官网/index.html#test-report)分别展示测试范围和限制。逐宿主构建结果见[升级记录](./JobsIM/JobsIM@1/.项目相关报告/测试/回归/20261220-普通消息与提交/README.md#hosts)。<br>
  **断线恢复**　基础版和标准版的 iOS、Android、HarmonyOS、Web、CLI 已接入连续补页和统一历史顺序。iOS 支持待发与普通附件恢复、聊天窗口和按需预览。[回归记录](./JobsIM/JobsIM@1/.项目相关报告/测试/回归/20261225-消息可靠性/README.md)列出本地验证和 iPhone 13 读取对照，端到端弱网与长期负载待验。<br>
  **iOS 来电**　[基础版](./JobsIM/JobsIM@1/代码/项目代码/项目代码/iOS/README.md#system-calls)和[标准版](./JobsIM/JobsIM@2/代码/项目代码/项目代码/iOS/README.md#system-calls)通过 JobsCallKit 接入系统来电。当前个人团队签名自动关闭远程推送，保留前台来电和本地通知。后台唤醒需支持 APNs 的签名和服务端配置。官网提供本地演示，真实推送、锁屏接听及双向媒体待签名真机验收。<br>
  **移动端调试**　[基础版](./JobsIM/JobsIM@1/部署/README.md#mobile-build-handoff)和[标准版](./JobsIM/JobsIM@2/部署/README.md#mobile-build-handoff)各自为 iOS、Android、鸿蒙准备同一份部署地址与公开证书。看到就绪提示后，由用户手动运行任一端。

  **三期递进**　[基础版](./JobsIM/JobsIM@1/README.md)继续修正界面、交互与数据问题。[标准版](./JobsIM/JobsIM@2/代码/项目代码/项目代码/Web/README.md#standard-edition)继承基础版，首批已接入 Web 通话设备切换和弱网提示、免费会员等级及搜索与收藏分页。浏览器模拟与隔离数据库[分项验证](./JobsIM/JobsIM@2/需求/IM功能验收表.md/IM功能验收表.md#standard-first-tests)已过，真实音频设备和跨端回归待验。[屏幕共享与远程控制](./JobsIM/JobsIM@2/TODO/02-远程控制/README.md)仍在规划。进阶版待启动时从标准版切出。低期修复逐级向上同步，两期[官网功能对照](./JobsIM/JobsIM@1/官网/index.html#editions)保持一致。
- <strong id="jobsimkits">[JobsIMKits](./JobsIMKits/README.md)</strong>  
  [六端聊天组件](./JobsIMKits/代码/项目代码/README.md)为宿主提供单聊和聊天室。[六端接入示例](./JobsIMKits/代码/接入示例/README.md)包括 [React Native](./JobsIMKits/代码/接入示例/RN/App.tsx)，三维会话与试发入口见[组件官网](./JobsIMKits/官网/index.html)。顶部导航直达下方五个分组，右下角箭头可跳至页首和页尾。

- <strong id="jobsmobiledb">[JobsMobileDB](./JobsMobileDB/README.md)</strong>
  面向离线应用开发者的跨端本地数据库。[官网三维演示](./JobsMobileDB/官网/index.html)用三条连线展示一次提交写入的笔记、待同步任务和回执。打开[各端示例](./JobsMobileDB/代码/接入示例/README.md)查看安装、写入、重开和回执去重。[React Native 应用](./JobsMobileDB/代码/接入示例/ReactNative/README.md)使用 Expo 运行。[C++ 示例](./JobsMobileDB/代码/接入示例/Cpp/README.md)演示离线消息和账号隔离。[MacOS 命令行](./JobsMobileDB/代码/接入示例/Apple/MacOS/README.md)验证读写，[本地组件示例](./JobsMobileDB/代码/接入示例/Apple/CocoaPods/README.md)验证离线回执。开发版只用明文样例。普通消息根据并发量合并写入，保留逐笔回执。日志写回繁忙时优先让后台完成，积压过高时由写连接协助。[iPhone 13 的普通消息与 1 MB 正文实测](./JobsMobileDB/.项目相关报告/压测/0.1.0-dev/MacOS/20261220-08/README.md#device)分别列出按时、晚到和超时。<u>[**Swift**](https://www.swift.org/)</u> 工程通过 [**CocoaPods**](https://cocoapods.org/) 引入 [JobsByPods 本地组件](./JobsMobileDB/代码/项目代码/Packages/Apple/README.md)。[同步工具](./JobsMobileDB/代码/项目代码/Tools/README.md)从各示例工程的 `.项目相关报告/JobsMobileDB/` 读取校验清单，Swift UIKit 和独立 OC 工程使用同一路径。

- <strong id="jobsrelaykits">[JobsRelayKits](./JobsRelayKits/README.md)</strong>
  独立的标准中继与设备组网中间件。0.1.0 开发版已提供 Rust/C++ 中继、用户态设备代理、[设备签名授权与自动同步](./JobsRelayKits/代码/项目代码/mesh/README.md#sync)、[双节点接管和进程恢复](./JobsRelayKits/测试/双节点验收/README.md)、[两端验收工具](./JobsRelayKits/测试/异地验收/README.md)、[八平台部署与反部署](./JobsRelayKits/部署/README.md)、[浏览器实测](./JobsRelayKits/测试/浏览器/README.md)与 [Three.js 官网评测](./JobsRelayKits/官网/README.md)。[MacOS 多节点回归](./JobsRelayKits/.项目相关报告/多节点回归/README.md)和[负载与权限复验](./JobsRelayKits/.项目相关报告/负载与权限回归/README.md)覆盖突发、连续接管、跨节点计量、租户授权和设备续租。[平台验收](./JobsRelayKits/测试/平台验收/README.md#devices)中 MacOS 通过 11 项，iPhone 13 真机通过两轮中继和组网回环。Windows ARM64 已构建，客户机执行待验。生产成熟度目标 95 分以上，公网、真实换网和其余平台原生环境待验。后续按[接入顺序](./JobsRelayKits/TODO/TODO.md#downstream)及[成功记录规则](./JobsRelayKits/部署/模块路径与成功记录/README.md)先接 JobsRemote，再进入 JobsIM 标准版。

- <strong id="jobsremote">[JobsRemote](./JobsRemote/README.md)</strong>
  [三维协助体验](./JobsRemote/官网/index.html#demo)可模拟邀请、核对、仅观看、限时 30 秒的练习授权及收回。点选观看端可见双端光标同步，全程不采集真实屏幕。[维护规约](./JobsRemote/AGENTS.md#demo-sync)。[各平台入口](./JobsRemote/代码/项目代码/README.md)分为 iOS、Android、HarmonyOS、WindowsOS、MacOS、AlibabaCloudLinux、Debian、RockyLinux、Ubuntu 和 Web。各端实际验证范围以项目记录为准。浏览器开发预览提供一次性邀请、确认后共享指定屏幕，以及可撤销授权的练习桌面。普通选屏只看，另有 [MacOS 演示助手](./JobsRemoteKits/代码/项目代码/Packages/MacOS/README.md)授权后为指定 PDF 翻页和滚动。本机已验证直连与 TURN 选路，[iPhone 13 Safari](./JobsRemote/测试/iOS真机/README.md) 通过 20 项同机双端与离线检查，独立探针两轮各通过 24 项，临时签名版应用已启动。VMware 已运行 Windows 11 Pro（ARM）。[原生 iOS 会话与 Windows Qt 启动](./JobsRemote/测试/README.md#clients)待验。运行[本机服务](./JobsRemote/部署/README.md)可查看[产品官网](./JobsRemote/官网/README.md)、[组件官网](./JobsRemoteKits/官网/README.md)与[双端演练](./JobsRemoteKits/代码/接入示例/Web/README.md)。[JobsRemoteKits](./JobsRemoteKits/README.md) 已跑通核心回归与压测，13 个宿主加入离线入口。各端构建和运行结论见[验证记录](./JobsRemote/测试/README.md)，原生产品与跨网验收见[排期](./JobsRemote/TODO/TODO.md)。

- <strong id="jobsremotekits">[JobsRemoteKits](./JobsRemoteKits/README.md)</strong>  
  双击[组件官网](./JobsRemoteKits/官网/index.html)后，「运行独立 Demo」打开[离线授权练习](./JobsRemoteKits/代码/接入示例/Web/Embedded/index.html)。通过本机服务访问时，进入[双端演练](./JobsRemoteKits/代码/接入示例/Web/README.md)。[各端示例](./JobsRemoteKits/代码/接入示例/README.md)按平台和语言分组，C 与 C++ 示例分别放在 `C/` 和 `Cpp/`。苹果端可从[本地组件](./JobsRemoteKits/代码/接入示例/Apple/CocoaPods/README.md)接入。原生操作与跨网验证范围见[测试说明](./JobsRemoteKits/测试/README.md)。

- <strong id="ocr">[JobsOCR](./JobsOCR/README.md)</strong>  
  [三维识别体验](./JobsOCR/官网/index.html#demo)可逐行定位样图、核对坐标与置信度，复制文字、Markdown 或 JSON。使用 0.1.0 原生回执，不上传图片或在线推理。[维护规约](./JobsOCR/AGENTS.md#demo-sync)。[JobsOCR](./JobsOCR/官网/README.md) 的 [Rust 核心](./JobsOCR/代码/项目代码/Core/)在本地识别文本，CLI、C、C++、Apple、Android、HarmonyOS、Dart 与 Python 接入层按目录分开。[苹果端组件](./JobsOCR/代码/接入示例/Apple/CocoaPods/README.md)说明如何调用识别桥。[Rust 调用示例](./JobsOCR/代码/接入示例/Rust/)与内核分开。模型许可、运行时与程序分开管理，详见[平台接入](./JobsOCR/README.md#layout)和[测试入口](./JobsOCR/测试/README.md)。

- <strong id="academic">[学术服务平台](./学术服务平台/README.md)</strong>  
  自营课程和学术服务的商城。仅调试模式在商城页脚提供[数据库与版本](./学术服务平台/README.md#databases)，说明 PostgreSQL 19.x 及各端本地存储。九项服务提供流程说明。客服核款后从老师通讯录发送联系方式，支持限时语音试讲、一次换师、课时报价、授课回访与结算登记。[本机双服务验证](./学术服务平台/.项目相关报告/桌面与Web资产盘点.md#mentoring-evidence)覆盖四类订单视图、师生通话和两阶段核款，真实资金仍由线下处理。普通用户注册须验证并绑定邮箱。后台按客户和老师分组接待消息，订单表逐行展开详情，通讯录按已核收 9.90 元的试讲用户派单。管理员在「设置 → 首页轮播」增删和调整轮播顺序，点击头像切换账户或退出。PC 与手机共用页面，表单、商品及订单按宽度重排。MacOS／Windows [联合调试](./学术服务平台/部署/README.md#manual-payment-deployment)只需选择一次组件目录，部署自动启动并验证本轮 JobsIM 服务。同网调试时，电脑使用本机 HTTPS 链接，手机扫码访问局域网。八个平台的[部署结果](./学术服务平台/部署/README.md#deployment-browser-access)按用户端、管理端归组。测试时在部署机打开管理页会填好本轮账号和密码，由操作者点击登录。可另加临时公网入口，倒计时 60 秒后自动复检，未通过可续等或重新穿透。只有明确选择回退才改用局域网入口。两项目各用独立数据库，学术调试自动连接本项目已登记的本机实例。业务存储使用 [**PostgreSQL**](https://www.postgresql.org/) 19.x。再次部署会核验并私密备份已登记的配置修改。独立数据库归零在回车确认后停止本项目受管后端，再进入数据选择。MacOS 由操作者决定是否升级可选依赖，后端候选在独立环境通过回归后才写入两份 Go 依赖锁。部署结论集中显示访问地址、可直接打开的本地二维码页及私有调试凭据，可返回日志后重开运行菜单。POSIX 重部署可复用已核验的外置选择器，Windows 已有会话会在模式和公开范围确认后才交接。八个系统的脚本包分别提供部署或反部署流程图，Linux 包名标明具体发行版。 [部署说明](./学术服务平台/部署/README.md) · [JobsIMKits 组件目录](./JobsIMKits/README.md#structure)
- <strong id="repair">[啄木鸟维修平台](./啄木鸟维修平台/README.md)</strong>  
  从报修到派工、维修、配件、质检和结算的工作台。业务存储使用 [**PostgreSQL**](https://www.postgresql.org/) 19.x。[官网](./啄木鸟维修平台/官网/README.md)可旋转楼宇剖面，点选屋顶风机、管线和维修车了解报修、维修与验收，并提供[数据库与版本](./啄木鸟维修平台/官网/README.md#databases)。MacOS 的常规与独立调试实例分别对应各自的反部署及归零入口。部署与反部署使用中文包装目录，六个系统的入口说明与脚本包分别提供概览图和执行流程图。MacOS 部署允许按需升级，结果提供已验证入口二维码和可再次打开的运行菜单。PostgreSQL 归零会核对已登记的连接配置。 [部署说明](./啄木鸟维修平台/部署/README.md)
- <strong id="email-verification">[JobsEmailVerification](./JobsEmailVerification/README.md)</strong><br>
  各业务独立管理账户，共享 v1 发信、验证、查询与一次性领取。Workers 和 D1 通过 Google Apps Script 调用 Gmail。自托管提供三端双击部署向导。[Actions](./JobsEmailVerification/部署/README.md#actions) 分开发布测试与正式服务，[官网](https://jobskits.github.io/JobsEmailVerification/)和[产品说明](./JobsEmailVerification/README.md)展示部署结果。[API 参考](https://jobskits.github.io/JobsEmailVerification/#api)含 15 种平台示例。联调环境模拟投递，正式环境提供[就绪检查](https://jobs-email-verification.295060456.workers.dev/readyz)和[总控后台](https://jobs-email-verification.295060456.workers.dev/admin)。总控可用[预绑定邮箱重置密码](./JobsEmailVerification/部署/README.md#recovery)。收件与目标机器另行[验收](./JobsEmailVerification/测试/README.md#evidence)。
- <strong id="device-info">[JobsDeviceInfo](./JobsDeviceInfo/README.md)</strong>  
  手机扫码并确认后，在电脑查看设备和浏览器信息。支持复制字段、补录与清除会话。Web 端使用 [**Three.js**](https://threejs.org/) 展示可拖动的手机和回传状态。[打开线上采集站](https://jobs-device-info-pages.pages.dev/) · [部署与平台说明](./JobsDeviceInfo/部署/README.md) · [采集页构建](./JobsDeviceInfo/代码/项目代码/前端/Web/JavaScript/构建/README.md)。预览和发布脚本集中在 `部署/MacOS/`。[验证范围](./JobsDeviceInfo/.项目相关报告/资产盘点/README.md)
- <strong id="jobs-inline-ask">[Jobs Inline Ask](./JobsInlineAsk/README.md)</strong>  
  在 VS Code 行尾提问，查看请求进度和中文注释预览。[GitHub Pages 官网](https://jobskits.github.io/JobsInlineAsk/)配置为推送 `main` 并通过验收后自动发布，首次上线待核。打开[本地预览](./JobsInlineAsk/官网/index.html)可点按三维键盘试问、下载双端安装包，也可查看[数据范围](./JobsInlineAsk/官网/index.html#databases)。1.0.1 提供 [MacOS 和 WindowsOS 双击安装](./JobsInlineAsk/部署/README.md)。MacOS 已实测安装、升级和模型解释，WindowsOS 已做脚本隔离回归，原生双击待核。
- <strong id="language-learning">[语言学习（单机版）](./语言学习（单机版）/README.md)</strong>  
  离线词典和拼读工具。支持英语分级、日语汉字点读与多语种练习，提供 iOS、Flutter 和 Python 工具。

## 三、<span id="integration">源码目录与组件接入</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

<span id="component-sites"></span>**组件官网与接入**　同一工作区可查 [Swift](../JobsBaseConfig/JobsBaseConfig@JobsSwiftBaseConfigDemo/JobsModules/README.md)、[OC](../JobsOCBaseConfigDemo@ByPods/JobsByPods/README.md) 和 [Flutter](../JobsBaseConfig/JobsBaseConfig@JobsFlutterBaseConfigDemo/JobsByPubs/README.md) 的维护源。各产品按实际接入方式查阅下列入口。官网按包名展示交互演示与环境卡片，正文直接阅读，代码可单独折叠复制。评分区区分源码检查、自动化测试与应用验证。啄木鸟和语言学习的 39 个副本独立解析了 711 份 Swift 源码，未沿用基座的测试分。两个 JobsByUIKit 副本各有 10 处参数名重复警告。

| 使用方 | 组件来源和实际范围 |
| --- | --- |
| [JobsIM 基础版](./JobsIM/JobsIM@1/代码/项目代码/项目代码/iOS/JobsByPods/README.md) · [标准版](./JobsIM/JobsIM@2/代码/项目代码/项目代码/iOS/JobsByPods/README.md) | 每期 34 个 Swift 共享路径、1 个本地数据库包。气泡视图保留各期定制 |
| [啄木鸟维修平台](./啄木鸟维修平台/代码/项目代码/前端/移动端/iOS/JobsByPods/README.md) · [语言学习](./语言学习（单机版）/代码/项目代码/原生iOS版本/JobsByPods/README.md) | 分别维护 20、19 个基础组件副本，示例按各自接口编写 |
| [JobsMobileDB](./JobsMobileDB/代码/项目代码/Packages/README.md#component-sites) | Apple、CocoaPods 和 Flutter 分发包及其接入示例，校验与 JobsIM 两期内嵌依赖一致 |
| [JobsRemote](./JobsRemote/代码/项目依赖/README.md#component-sites) | 只编入 JobsSwiftDSL 中的 WKPreferences 扩展 |

项目实现与接入示例分别放在 `代码/项目代码/` 和 `代码/接入示例/`。各工程的示例索引按实际平台和语言绑定列出调用方式、依赖及验证范围。

**iOS 源码维护**　主工程、示例和测试中的多元素 `Set`、`Array` 按首项对齐，每行一个元素。维护本地组件时，从 `Podfile.deps` 或 `Podfile` 的 `:path` 找到自有源码。共享路径改一次，独立副本分别核对。安装生成的 `Pods/` 和外部依赖保持原样。

AI 使用的本地代码地图由 CodeGraph 维护在受支持单元的 `.codegraph/`，纯脚本入口见各部署说明。有内嵌模块时另设 `代码/项目依赖/`。各项目的 `TODO/TODO.md` 和已有的官网直接从项目根进入。

各级报告目录使用点前缀。MacOS 访达中还隐藏了需求、TODO、发布包和测试目录，按 `⌘ ⇧ .` 可查看。各级 `.项目相关报告/` 均由 Git 忽略，包括示例与内嵌依赖中的报告。本页的报告链接仅在保留相应本地资料时可用。

**Apple 接入**　JobsMobileDB、JobsOCR、JobsRemoteKits 的示例统一放在 `代码/接入示例/Apple/`。按运行端选择 `iOS/` 或 `MacOS/`。使用 [**CocoaPods**](https://cocoapods.org/) 时进入同级 `CocoaPods/` 查看 `*.podspec`、`Podfile` 和接入步骤。

[JobsIM 基础版](./JobsIM/JobsIM@1/代码/项目依赖/README.md)和[标准版](./JobsIM/JobsIM@2/代码/项目依赖/README.md)各保存四份组件源码，[JobsRemote](./JobsRemote/代码/项目依赖/README.md) 保存 JobsRemoteKits。修改独立工程或任一内嵌副本后，要同步核对全部使用方。

各工程和子目录的 `.gitignore` 按用途说明本机文件及需要保留的例外。隐藏目录取决于构建与部署工具。[JobsIM](./JobsIM/JobsIM@1/README.md#local-directories) 区分鸿蒙构建、界面设计与实例引用，[JobsDeviceInfo](./JobsDeviceInfo/部署/README.md#local-directories) 区分网页产物、Cloudflare 部署记录与本地 D1 数据。

## 四、<span id="workbenches">管理工作台与服务监控</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

以下三套管理后台都从「工作台」进入，支持搜索、快捷入口和 JobsIM 服务监控。[JobsIM](./JobsIM/JobsIM@1/代码/项目代码/项目代码/Web/README.md#admin-workbench)展示注册及在线人数和十个角色的探针状态，从注册人数可查找用户名和用户 ID。[学术服务平台](./学术服务平台/.项目相关报告/桌面与Web资产盘点.md#workbench-monitor-evidence)可点击环图按状态查看订单。[啄木鸟维修平台](./啄木鸟维修平台/代码/项目代码/前端/后台管理端/Web/README.md#admin-workbench)可跟进待办、项目进度和临期工单。宿主服务端须先完成[监控接入](./JobsIM/JobsIM@1/代码/项目代码/后端/Go/接口契约/README.md#service-monitor)。

[JobsEmailVerification 总控](./JobsEmailVerification/README.md#admin)单独展示各业务发信请求、最近投递和通道可用性，支持手动选路、启停、每日上限和超额自动切换。

## 五、<span id="delivery">部署与发布</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

部署、构建和安装脚本在支持颜色的终端用绿色简述操作范围，用红色加粗提示确认。退出码 `0` 显示为绿色，非零码显示为红色，数字后恢复原样式。MacOS 的「终端」保留当前主题，重定向和文件日志使用纯文本。按回车继续，误输入文字或空格时会重新等待。`Ctrl+C` 或输入结束可停止。公网开放、数据库归零等操作保留各自的确认步骤。

同一产品同一版本的多环境部署共用运行代码，按[跨平台同步规则](./AGENTS.md#deployment-parity)逐端验证。JobsIM 的[基础版](./JobsIM/JobsIM@1/部署/README.md#edition-state)和[标准版](./JobsIM/JobsIM@2/部署/README.md#edition-state)各有独立实例。原目录改为分组后，基础版在核验父仓登记、原部署身份及锁后接续数据。两期均已通过 MacOS 回环集成和六系统脚本隔离检查，Windows 与四个 Linux 发行版的原生部署仍待验证。

JobsIM、学术服务平台和啄木鸟维修平台的前台部署每轮只提示一次关窗影响。耗时阶段在原行更新秒数和进度，行尾旋转表示仍在运行。JobsIM 的 MacOS 部署与反部署在[交互终端](./JobsIM/JobsIM@1/部署/MacOS/README.md#terminal-colors)按阶段和结果着色，日志保留纯文本。JobsIM 的 [MacOS 后端实例](./JobsIM/JobsIM@1/部署/MacOS/README.md#instance-location)与桌面应用分开存放。若原调试实例缺失，可选择从零部署，旧引用与[备份](./JobsIM/JobsIM@1/部署/MacOS/README.md#backup)单独保留。

自维护的部署与测试脚本在需要补齐公开开发工具时按出口选源。仅确认中国大陆出口时优先使用可信大陆镜像。境外和地区未知时仅测官方来源，慢速、断网、失败重试和缓存复用均不自动访问大陆镜像。保留项目锁定、私有仓库和用户配置。支持颜色的终端用绿色显示退出码 `0`，用红色显示非零码，日志保留纯文本。

**编译与发布**　已独立建仓项目的 `CI.yml` 验证分支和拉取请求。`Release.yml` 在版本标签推送或手动指定已有标签后重新验收，按清单生成带 SHA-256 的 GitHub Release 草稿。各工程根 `发布包/` 只存本地安装、调试或离线部署产物，项目技能和本地包均由 Git 忽略。工作流在对应的产品仓库运行，父仓更新子模块指针不会触发子仓发布。 JobsEmailVerification 的 [Deploy Cloudflare](https://github.com/JobsKits/JobsEmailVerification/actions/workflows/Deploy.yml) 在 main 推送后复用 CI，按两个独立开关部署 Worker 与 D1，并发布 GitHub Pages。其 [Release](./JobsEmailVerification/.github/Distribution/README.md) 仅供手动生成源码制品。

**官网自动发布**　各仓推送到 `main` 后单独构建官网。以下链接指向各自的工作流文件。[JobsIM](./JobsIM/JobsIM@1/.github/workflows/jobsim-pages.yml)、[JobsIMKits](./JobsIMKits/.github/workflows/website-pages.yml)、[JobsMobileDB](./JobsMobileDB/.github/workflows/website-pages.yml)、[JobsInlineAsk](./JobsInlineAsk/.github/workflows/Pages.yml)、[JobsOCR](./JobsOCR/.github/workflows/website-pages.yml)、[JobsRelayKits](./JobsRelayKits/.github/workflows/website-pages.yml)、[JobsRemote](./JobsRemote/.github/workflows/website-pages.yml)、[JobsRemoteKits](./JobsRemoteKits/.github/workflows/website-pages.yml)、[啄木鸟维修平台](./啄木鸟维修平台/.github/workflows/website-pages.yml)。线上状态以对应提交的部署记录和实际页面为准。自托管服务、管理后台及远控会话仍需独立部署。

**官网主题**　[JobsIM 一期](./JobsIM/JobsIM@1/官网/index.html)、[二期](./JobsIM/JobsIM@2/官网/index.html)和两个组件官网（[JobsIMKits](./JobsIMKits/官网/index.html)、[JobsMobileDB](./JobsMobileDB/官网/index.html)）的顶栏均可选白天、黑夜或跟随系统。JobsIM 初次打开为黑夜，两个组件默认跟随系统。浏览器保留有效选择，旧主题值失效时恢复为跟随系统。主站和随站发布的组件页面已在本机浏览器验证，线上版本待验。

**官网导航**　九个产品官网的顶栏都按正文顺序列出各组，滚动时始终可见。组名到达顶栏下方后吸顶，读完本组再移出。右下角箭头立即跳到页首或页尾。页首只显示向下，页尾只显示向上，页中双向可用，整页可见时隐藏两键。[JobsIM](./JobsIM/JobsIM@1/官网/README.md) 显示右下角客服时，箭头移到顶栏下方的左上角。已用本机浏览器核对桌面和手机宽度，线上新版待验。

可从 [JobsIM 顶栏](./JobsIM/JobsIM@1/官网/index.html#communication)直达工程自评、通信协议、后端微服务、数据库与版本、内部架构等章节，展开「项目特色」可查看四个子标题。各项目的官网源码和资源直接放在 `官网/`，只从 `官网/index.html` 进入，发布包在官网目录外生成。官网中的远程仓库、站外文档和其他独立项目官网在新标签页打开，原页保留阅读位置。站内章节和业务路由沿用原有跳转方式。[官网产品线](./JobsIM/JobsIM@1/官网/README.md#products)分四类列出七种客户端。[JobsIM官网](https://jobskits.github.io/JobsIM/)、[JobsIMKits](https://jobskits.github.io/JobsIM/JobsIMKits/) 和 [JobsMobileDB](https://jobskits.github.io/JobsIM/JobsMobileDB/) 在 JobsIM 的 `main` 收到推送后[一起发布](./JobsIM/JobsIM@1/官网/README.md#github-pages)。[自托管部署](./JobsIM/JobsIM@1/官网/README.md#self-hosted-sites)也包含这三个官网。

## 六、<span id="markdown">文档目录与 Git 过滤器</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

[父仓清单](./.jobs-markdown-toc/manifest.json)只管理本总览、[维护规约](./AGENTS.md)和[过滤器说明](./.jobs-markdown-toc/README.md#usage)三份文档。在父仓根目录运行 `node .jobs-markdown-toc/MarkdownToc.mjs verify` 核对本地标签和行数。若磁盘上仍显示生成的目录，可按[恢复说明](./.jobs-markdown-toc/README.md#restore)处理当前正文。

各产品仓库分别管理文档目录和前言中的有效行数。整文件暂存时按本地正文重算，保存监听可按需开启。以[学术服务平台](./学术服务平台/.jobs-markdown-toc/README.md)为例，本地用 `[toc]` 编辑，整文件暂存时自动生成可折叠目录。[JobsMobileDB](./JobsMobileDB/.jobs-markdown-toc/manifest.json)、[JobsIM](./JobsIM/JobsIM@1/.jobs-markdown-toc/manifest.json) 和 [Jobs Inline Ask](./JobsInlineAsk/.jobs-markdown-toc/manifest.json) 各有独立清单。

[JobsIM](./JobsIM/JobsIM@1/.jobs-markdown-toc/README.md#usage) 和 [JobsIMKits](./JobsIMKits/.jobs-markdown-toc/README.md#usage) 已启用本仓过滤器。整文件暂存时，Git 把独占行 `[toc]` 转为可折叠目录，检出或拉取写入文件时还原标签。两步均按本地形态更新前言已有的「当前总行数」。右键单个项目文件夹，选择「🧰 配置 Git 过滤器」即可单独配置。新增工程在建仓前只预置文件。使用「新建Git本地仓并同步」或「创建GitHub仓库并同步」时，右键脚本会在首次暂存前启用过滤器。手动建仓时，在项目根目录执行 `git init` 后、首次 `git add` 前运行 `node .jobs-markdown-toc/MarkdownToc.mjs install`。

<a id="🔚" href="#前言" style="font-size:17px; color:green; font-weight:bold;">我是有底线的➤点我回到首页</a>
