# 个人意义设计手册 · Personal Meaning Design

**创作者 / Creator: ztlai · v1.0.0**

通过生活故事、价值观探索和动态追问，帮助不同生活处境的人发现已有的意义，并生成属于自己的《个人意义设计手册》。每次只问一道题，允许跳过、暂停和提前生成。不包含创作者的个人背景或真实访谈答案。

## 一键安装

需要 Node.js 22.20 或更新版本及 npm，并允许终端访问 GitHub 和 npm。

```bash
npx --yes skills@latest add wujiz989-jpg/personal-meaning-design --skill personal-meaning-design -y
```

在当前项目运行，安装器会按受支持的 Agent 配置安装。如需手动选择目标 Agent，移除命令末尾的 -y。增加 -g 可安装到用户级目录。安装本身不会自动开始访谈。

指定 Codex、Claude Code、Cursor 的安装命令（已在 GitHub Actions 隔离环境实测）：

```bash
npx --yes skills@latest add wujiz989-jpg/personal-meaning-design --skill personal-meaning-design --agent codex claude-code cursor --copy -y
```

将下面这句话交给支持技能安装、终端及文件访问的 Agent，也可让它完成安装并启动：

> 请从 https://github.com/wujiz989-jpg/personal-meaning-design 安装 personal-meaning-design 技能，读取 SKILL.md 及其引用文件，然后用中文开始个人意义探索。每次只问一道题，根据我的回答动态追问，最后生成专属手册。不要读取无关文件或上传我的答案。

若使用 Codex 的技能安装器，提供仓库地址并指定技能路径为根目录（点号）。没有安装功能的聊天客户端可以手动提供全部源文件作为本轮参考；仅发送链接不能保证客户端会自动安装。

## 开始使用

安装后在新会话发送：

> 使用 personal-meaning-design，陪我进行完整的个人意义探索。每次只问一道题，优先采用选择题，最后生成我的《个人意义设计手册》。

也可以说“做简版”“继续上次探索”“根据我提供的旧手册更新”。支持交互控件时使用控件，否则使用字母选项。默认中文，可随用户语言调整。

## 内容与交付

- 四阶段八道核心题，六维度二十六道深度题，按实际回答跳过或追问。
- 以真实生活片段为依据，区分事实、偏好、假设和未确认内容。
- 完整手册涵盖人生季节、已有意义、价值观、角色、关系、资源及可尝试的生活原型。
- Word、HTML、PDF 等文件仅在用户请求且宿主具备生成能力时制作；否则交付聊天正文或 Markdown。不内置文档生成程序。

## 文件结构

| 文件 | 用途 |
| --- | --- |
| SKILL.md | 技能入口与执行协议 |
| references/core-interview.md | 八道核心题 |
| references/deep-questions.md | 二十六道深度题 |
| references/routing.md | 动态分支与证据记录 |
| references/handbook.md | 十二章手册生成规范 |
| references/safety-quality.md | 安全、隐私与质量检查 |
| references/export.md | 文件导出与验证规范 |
| references/test-cases.md | 十五种合成验收情境 |
| PRIVACY.md | 数据边界与隐私说明 |
| CHANGELOG.md | 版本记录 |
| .github/workflows/validate-install.yml | 公开安装与文件完整性验证 |

## 隐私与边界

技能正文仅含 Markdown 指令和通用题库，没有密钥、遥测或向创作者发送答案的接口。仓库另附 GitHub Actions 安装测试流程，仅在隔离环境验证公开安装，不处理私人答案。不要将自己的答案提交到公开 Issue、Pull Request 或仓库。

宿主 AI 平台仍可能按其政策保存和处理对话；本技能不能关闭平台记录或保证绝对保密。第三方安装器有自己的数据政策；可设置 DISABLE_TELEMETRY=1 或 DO_NOT_TRACK=1 关闭其遥测。详见 [PRIVACY.md](PRIVACY.md)。

这是自我探索工具，不是标准化心理量表、诊断、治疗或危机服务。没有标准答案，不评分、不贴人格标签，也不承诺职业或人生结果。

## Compatibility and English quick start

An instruction-only Agent Skill created by **ztlai**. It conducts an adaptive interview, one question at a time, and produces a personal meaning handbook grounded in the user's own experiences. Includes 8 core questions, 26 optional deep questions, routing rules, safety guidance and export specifications.

Install using the command above, then ask: “Use personal-meaning-design to guide my self-exploration, one question at a time, and create my personal meaning handbook.” The agent should use your preferred language. UI controls and document exports depend on the host. The skill itself requires no API key or runtime dependency; the installer requires Node.js 22.20+ and network access.

## 验证结果与范围

2026-11-29 已通过：

- 未登录公开仓库访问。
- 匿名克隆并使用 skills 安装器，为 Codex、Claude Code、Cursor 安装技能文件。
- 安装后的 SKILL.md 及七个参考文件与源文件逐字节比对。
- 技能相对引用检查及八道核心题、二十六道深度题数量检查。
- 全部源文件的人工隐私检查及明显个人背景关键词排查。

[查看首次成功的安装验证记录](https://github.com/wujiz989-jpg/personal-meaning-design/actions/runs/46232531740)。后续提交会自动重新验证安装。

上述结果验证文件安装与完整性，不等于已经在三个客户端完成全程对话或文档导出。十五种合成验收场景供后续行为测试使用。不同客户端、账户及版本的控件和导出能力可能不同。

## 来源与使用

采用通用人生设计与意义探索思路并作原创编排；不是原书逐字复刻、授权课程或临床验证工具。

格式规范：[Agent Skills](https://agentskills.io/specification)；安装工具：[vercel-labs/skills](https://github.com/vercel-labs/skills)。仓库公开便于阅读和安装；尚未单独授予开源许可证，转载、修改及再分发请先与创作者确认。
