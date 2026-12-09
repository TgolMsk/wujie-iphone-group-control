<p align="center">
  <img src="images/logo.png" width="96" alt="无界 iPhone 群控系统图标">
</p>

<h1 align="center">无界：iPhone 群控系统</h1>

<p align="center">免越狱的 iOS群控系统：在一个网页里同时查看和操作多台 iPhone，不需要 Mac。</p>

<p align="center">
  <a href="https://iosqk.mixduo.cn/?utm_source=github&utm_medium=readme&utm_campaign=wujie"><b>官网 iosqk.mixduo.cn</b></a> ·
  <a href="https://iosqk.mixduo.cn/signup?utm_source=github&utm_medium=readme&utm_campaign=wujie"><b>免费注册</b></a> ·
  <a href="docs/features.md">功能详解</a> ·
  <a href="docs/getting-started.md">上手步骤</a> ·
  <a href="docs/faq.md">常见问题</a> ·
  <a href="https://tgolmsk.github.io/wujie-iphone-group-control/">产品介绍页</a> ·
  <a href="README.en.md">English</a>
</p>

无界是给团队用的 iPhone 群控系统。每台手机配一个拇指大小的控制器、装一个「无界」App，扫码接入后，就能在电脑浏览器的中控台里看到每台手机的实时画面，直接点击、滑动和输入；也可以选一批手机同步操作，或者交给脚本、定时任务和 AI 按步骤完成。

适合测试机、客服机、自家账号的日常运营和展厅演示机这类由团队统一管理的手机。常见叫法有 iPhone 群控、iOS群控系统、iOS 群控、苹果手机群控、多台手机同屏控制，指的都是这类用法。

![无界中控台设备墙：8 台 iPhone 的实时缩略图、在线状态、电量和分组](images/console-device-wall.webp)

截图为演示数据。

## 主要功能

| 功能 | 说明 |
| --- | --- |
| 实时画面和单机控制 | 画面实时显示在浏览器里，默认 30 帧。点击、滑动、长按、打字和中文输入都能做，带主屏幕、多任务、锁屏、音量、截图、搜索等快捷键。只在打开某台手机时传画面，不占多余流量。 |
| 设备墙 | 所有手机的缩略图、在线状态、电量和控制器状态排在一页，按分组和在线状态筛选。 |
| 群控同步 | 选一台做主控，在它上面点、滑、输入，其他手机同时执行。坐标按屏幕比例换算，不同机型也能点到对应位置；每台可以加随机延迟，错开时间。 |
| 批量操作 | 在设备墙勾选一批手机，一次运行脚本、回主屏幕、改分组。 |
| 脚本 | 把操作录成脚本，或者在编辑器里一步一步写：点文字、点图片、等画面出现、条件、循环、变量。同一份脚本可以发给一批手机。 |
| 任务和定时 | 一批手机跑同一个脚本，每台的结果和每一步的记录都留着，可以导出。按时间表自动运行。 |
| 截图识别 | 截图、找图、文字识别。脚本可以等某个画面出现再往下走，或者按画面上的文字决定下一步。 |
| AI 操作 | 用一句话说明要做什么，AI 看着屏幕一步步操作手机，每一步的截图和说明都有记录。做成的操作可以一键生成脚本，之后不用再调用模型。 |
| 开放接口和 MCP | HTTP 接口和 Webhook 可以接进自己的系统。自带 MCP 服务，能让 Claude Code 这类 AI 工具直接操作手机。 |
| 团队和权限 | 成员账号分管理员、操作员、只读三种角色；所有操作记进操作日志。每个团队有单独的数据库。 |
| 控制器在线升级 | 控制器固件在中控台里在线升级，不用拆下来插电脑。 |
| 私有部署 | 可以装在自己的服务器上，数据留在自己那里。 |

每一项的细节见 [功能详解](docs/features.md)。

## 截图

**单台控制**：实时画面加快捷键和文字输入，右侧可以直接录制脚本。

![单台 iPhone 控制页：实时画面、快捷操作、文字输入和录制脚本](images/console-device-control.webp)

**批量操作**：勾选多台手机后，底部出现运行脚本、群控、回主屏幕等操作。

![设备墙勾选 4 台 iPhone 后出现的批量操作栏](images/console-batch-actions.webp)

**AI 操作**：一句话目标，每一步的截图、动作和模型的说明都记录下来。

![AI 操作任务详情：目标、用时、用量，以及每一步的截图和说明](images/console-ai-task.webp)

**脚本编辑器**：点文字、等条件成立、快捷键，每一步都可以单独调整。

![脚本编辑器：点击文字、等到条件成立、快捷键等步骤](images/console-script-editor.webp)

**任务记录**：一批手机跑同一个脚本，按台数统计成功和失败。

![任务执行记录：脚本、来源、每批成功台数、开始时间和用时](images/console-tasks.webp)

**开放接口和 MCP**：用接口密钥调用，或者让 Claude Code、Claude 桌面版直接操作手机。

![开放接口页：接口密钥和 curl 调用示例](images/console-open-api.webp)

![MCP 设置：在 Claude Code 和 Claude 桌面版里接入无界](images/console-mcp.webp)

**手机端 App**：接入团队、连接控制器，也可以按住说话把一件事交给 AI，进展显示在灵动岛和锁屏上。

![无界 iPhone App：主界面、AI 任务记录、形象设置](images/app-screens.webp)

## 怎么接

三样东西：控制器、App、中控台。接一台手机大约两分钟。

| <img src="images/step-controller.webp" width="200" alt="控制器"> | <img src="images/step-scan.webp" width="200" alt="App 扫码接入"> | <img src="images/step-console.webp" width="200" alt="中控台"> |
| :---: | :---: | :---: |
| **控制器**<br>拇指大小，每台手机配一个。第一次在 App 的配对页里选中它，之后自动连接。 | **App**<br>手机上装「无界」，打开后扫中控台「接入设备」页上的二维码。扫不了码时可以填 8 位数字码。 | **中控台**<br>在电脑浏览器里打开一台手机，画面出来就能操作。选一批手机，一台上的操作会同时发给其他台。 |

完整步骤见 [上手步骤](docs/getting-started.md)。

## 指南

- [免越狱 iPhone 群控怎么做：需要准备什么、能做什么、做不到什么](guides/iphone-group-control-without-jailbreak.md)
- [多台 iPhone 批量操作：群控同步、批量脚本和定时任务怎么选](guides/batch-control-multiple-iphones.md)
- [iPhone 自动化脚本：录制、找图找字、条件和循环](guides/iphone-automation-scripts.md)
- [用 AI 操作 iPhone：AI 任务、付款保护和 MCP 接入](guides/ai-control-iphone-mcp.md)

## 使用须知

需要准备的：

- 每台 iPhone 配一个无界控制器，装一个「无界」App。
- 一台能上网的电脑，在浏览器里打开中控台。
- 不用越狱，不改系统，不需要 Mac，手机不用插在电脑上。
- 第一次使用要在手机上点一次「允许」，中控台才能看到画面。

目前做不到的：

- 只在 iOS 27 上实测过，更早的系统没有验证。
- 手机锁屏后画面会中断，解锁后要在手机上重新点一次「允许」。
- 一台手机要配一个控制器，不能一个控制器带多台。
- 读不到其他应用内部的数据，只能看到屏幕上显示的内容。

## 价格

在官网注册后使用免费版，可接 3 台手机、存 3 个脚本。更多台数和功能按套餐开通，登录中控台在「套餐」页查看。

## 使用范围

无界只用于你自己的手机，或者已获授权的手机：应用测试、自家账号的日常运营、客服、展厅演示机管理。

我们不提供绕过验证码、伪造设备信息、规避平台风控的功能，也不接受这类用途。发现这类使用会停用账号。

## 官网与联系

- 官网、注册和联系方式：<https://iosqk.mixduo.cn/?utm_source=github&utm_medium=readme&utm_campaign=wujie>
- 产品介绍页：<https://tgolmsk.github.io/wujie-iphone-group-control/>
- 联系我们：<https://iosqk.mixduo.cn/?utm_source=github&utm_medium=readme&utm_campaign=wujie#contact>
- 隐私政策：<https://iosqk.mixduo.cn/privacy>
- 源码未公开，本仓库只提供功能介绍和截图。

## 版权

© 2026 无界。保留所有权利。本仓库的文字和图片不授予复制、修改或再分发的许可。
