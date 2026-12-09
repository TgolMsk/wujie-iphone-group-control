# 用 AI 操作 iPhone：AI 任务、付款保护和 MCP 接入

[返回首页](../README.md) · [功能详解](../docs/features.md) · [官网](https://iosqk.mixduo.cn/?utm_source=github&utm_medium=guide&utm_campaign=wujie)

无界有三种让 AI 操作 iPhone 的方式：在中控台发起 AI 任务、在手机 App 里按住说话交给 AI、用 MCP 让 Claude Code 这类工具直接操作手机。

## 中控台的 AI 任务

![AI 任务详情](../images/console-ai-task.webp)

1. 在「AI 操作 → 模型设置」里填模型的接口地址和密钥。预置了 Anthropic、OpenAI、DeepSeek、火山方舟、智谱、硅基流动、月之暗面 Kimi 和本机 Ollama，其他兼容 OpenAI 接口的服务也能填。
2. 选一台手机，写一句目标，比如「打开设置，看看系统版本是不是最新的」。
3. AI 看着屏幕一步步点击、滑动、输入，直到完成或者停下说明原因。每一步的截图、动作和说明都留有记录，可以随时取消。

默认最多 30 步、10 分钟，可以调整。一批手机可以派同一个目标，每台一个任务。做成的操作可以照着生成脚本，以后照脚本回放，省去重复调用模型。

## 付款保护

- 涉及付款的步骤默认关闭。
- 开启后默认每一笔都要人在中控台批准，团队也可以设一个自动放行的额度。
- 碰到验证码、人机验证、输密码，AI 会停下来交给人。

## 专职 Agent

可以给不同类型的任务建专职的 Agent（比如「下单」「客服」），各自有说明和权限。任务按内容自动派给合适的那个，也可以中途转交。

## 手机端 AI 助手

在「无界」App 里按住说话或者打字，把一件事交给 AI。执行时进展显示在灵动岛和锁屏上，做完给出结论。管理员可以在中控台设置每台手机能不能用、每天能用几次、能不能涉及付款（默认不能）。

## MCP：让 Claude Code 直接操作手机

![MCP 设置](../images/console-mcp.webp)

MCP 服务是跑在你自己电脑上的一个小程序，把无界的开放接口包成工具。接好后，Claude Code、Claude 桌面版这类支持 MCP 的工具可以：列设备、取截图、点击、滑动、输入文字、按快捷键、读屏幕文字、执行已保存的脚本。看图和决定下一步的是你那边的模型。

步骤：在中控台「开放接口」页新建一个接口密钥，按页面上的说明下载 MCP 程序并写进 Claude Code 或 Claude 桌面版的配置。

## 隐私

发起 AI 任务后，那台手机的截图会发给你配置的模型服务商，其他时候不会。只用于自有或已获授权的手机；碰到验证码、输密码、付款的界面，应当由人来处理。

## 相关

- [iPhone 自动化脚本：录制、找图找字、条件和循环](iphone-automation-scripts.md)
- [免费注册](https://iosqk.mixduo.cn/signup?utm_source=github&utm_medium=guide&utm_campaign=wujie)
