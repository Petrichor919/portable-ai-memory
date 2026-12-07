中文 · [English](../en/docs/setup.md)

# 接入与排查

其他 AI 工具也可以使用这套 Markdown。用工具支持的工作目录或自定义指令指向记忆库。下面以 Codex 和 WorkBuddy 为例。

## Codex

把实际的记忆文件夹作为本地项目打开，在该项目中新开聊天。根目录的 `AGENTS.md` 是入口。想从其他项目访问时，可在 Codex 用户级指令里留一条指向记忆库入口的路径，并确认当前会话能读取该目录。

[Codex 官方 AGENTS.md 说明](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

## WorkBuddy

新建本地任务时，显式选择存有 `AGENTS.md` 和 `CODEBUDDY.md` 的文件夹。模板提供两个文件名，`CODEBUDDY.md` 指向同一份规则。实测中，选择了空工作区时，WorkBuddy 只搜索它自己的工作区与记忆。把入口放到实际工作目录后，它能沿入口读取共用库。不同桌面版本的加载行为以新任务测试为准。

如果工作项目和记忆库位于不同目录，可以在工作目录的入口写上共用库的绝对路径，再检查该任务能否跨目录读取。

[WorkBuddy 桌面端工作目录](https://www.workbuddy.ai/docs/zh/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Task-Bar) · [WorkBuddy Code 记忆规则](https://www.workbuddy.ai/docs/zh/cli/memory)

## 网页 AI

在常用的网页项目中上传 `profile.md` 和需要的项目索引、详情页，再写一条项目指令，要求按问题读取对应资料。Markdown 链接只提供路径提示，相关文件需要一起上传。本地文件更新后，替换项目里的对应副本。

## 排查顺序

1. 直接用示例问法测试一次，追问实际读了哪些文件。
2. 如果没命中，让 AI 明确读取当前目录的 `AGENTS.md`。能读并找到详情，说明需要检查自动加载的入口和实际工作目录。
3. 如果入口读到了但详情打不开，核对工作目录、相对路径和跨目录权限。
4. 如果回答用了旧偏好，查看引用的是共用库、上传副本还是客户端自己的记忆。此时让它重新读取当前的 `profile.md`。
