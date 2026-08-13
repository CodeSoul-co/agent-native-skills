# CodeSoul Agent Native Skills

[English](README.md)

两个面向真实项目交付的 Agent Skill：把一个尚不完整的产品想法，推进为经过验证，并且每个模块
都有明确实现路线的完整 Agent 产品。

> **官方入口：**请在 [CodeSoul Skill Garden](https://skills.code-soul.com)
> 登录、完成资格核验并下载当前版本。

这个公开仓库只用于介绍、使用说明和版本入口导航。它不会存放私有 Skill 包、镜像其源码，也不会
提供绕过网站的直接下载方式。

## 两阶段交付链路

| 阶段 | Skill | 输入 | 可验证的产出 |
| --- | --- | --- | --- |
| 1. 把项目问清楚 | `agent-native-requirements` | 想法、PRD、现有系统或项目背景 | 决策完整的工程交接包，让开发 Agent 无需再联系用户即可实现 |
| 2. 把项目做出来 | `hypha-domain-builder` | 已确认的工程交接包，或信息量相同的完整契约 | 按照已确认的模块路线完成 Agent 产品，包含真实测试、修复证据、环境配置和启动运维文档 |

两个 Skill 的职责刻意隔离：需求 Skill 只准备文档；Builder 读取已批准文档并实现产品。只需要
规格说明时使用第一阶段；需要把完整产品做出来时，依次使用两个阶段。Hypha 是推荐基础，但不是
强制要求。

## 从这里开始

1. 打开 [CodeSoul Skill Garden](https://skills.code-soul.com)。
2. 使用 GitHub 登录，完成页面显示的访问核验。
3. 下载一个或两个 ZIP 包。
4. 在本地解压；不要直接在 ZIP 压缩包内运行 Skill。
5. 让正在处理你真实代码仓库的 Coding Agent 安装解压后的 Skill。
6. 复制下面对应指令，并替换方括号中的项目内容。

网站是唯一官方下载安装入口。需要新版本时请重新访问网站，不要长期保存一个固定的压缩包地址。

## 最快的真实项目用法

### 1. 把项目问清楚

```text
帮我安装刚刚下载的 agent-native-requirements Skill，并用它梳理我的真实项目
「[项目名称 / 要解决的问题]」。请用直接、场景化的问题持续追问，直到输出足够完整、
开发 Agent 无需再找我确认的需求文档。
```

适用于想法、PRD、操作流程、数据契约、风险、质量目标或交付边界还不完整的项目。

### 2. 把 Agent 产品做出来

```text
帮我安装刚刚下载的 hypha-domain-builder Skill，读取「[项目名称]」已经确认的需求文档，
以及模块采用计划，完成整个 Agent 产品的开发、测试、修复与使用说明。仅在文档选定且确认
可用时采用固定版本的 Hypha 官方包、源码或混合方案；其他部分按照已经确认的其他框架或
项目自建路线实现。
```

只有当工程交接包已经就绪，或你已经提供同等完整并经过确认的 PRD、架构、接口、数据、运维、
安全和测试契约时，才进入这一阶段。

## 校验并安装已解压的 Skill 包

在解压后的包根目录执行：

```bash
./scripts/validate.sh
./scripts/install.sh universal --scope user
```

只希望安装到某个项目时：

```bash
./scripts/install.sh universal --scope project --project-dir /项目的绝对路径
```

安装后重启 Agent 或新建会话，让它重新加载 Skill 列表。包内 README 还提供 Codex、Claude
Code、Kimi Code、OpenCode、Reasonix、OpenClaw、Hermes、Grok Build、Gemini CLI、
GitHub Copilot CLI、Trae、WorkBuddy、Qoder、Cursor、Devin 及其他兼容 Agent 的原生安装
目标和路径。

如果你的 Agent 不支持原生 Skill 目录，可以要求它先完整阅读解压包内的 `SKILL.md` 及其引用
文件，再开始工作。必须保留完整目录；只复制 `SKILL.md` 可能遗漏模板、参考资料和校验脚本。

## 需求 Skill 会补齐什么

访谈会尽量使用直接、贴近场景的问题，补齐工程团队最容易被迫重新确认的内容：

- 真实用户、使用情境、端到端流程和成功证据；
- 产品展现形式：API、CLI、Web、移动端、桌面端、Chatbot、定时任务或执行流；
- 用户和系统准确输入什么、输出什么、使用何种格式、交给谁、失败时怎样处理；
- 数据来源、数据库、数据资产、美术资产、权限、时效与负责人；
- 原型、受控试点、生产或商用等级，以及后续升级路径；
- 并发、延迟、可用性、容量、成本和稳定性目标；
- Agent 的 Tool、Memory、Context、Execution、Prompt、Cache、人工审批和 Evaluation；
- 覆盖每个模块的采用计划：经过验证的官方包、固定源码、其他框架或明确由项目自建，并写清
  升级与回退负责人；
- 安全、隐私、合规、可观测性、运维、迁移、回滚与验收；
- 开发前必须关闭的未知项和假设。

选择较低交付等级只会改变目标严谨度，不会跳过后续开发必需的信息。

## Agent 系统 Builder 会交付什么

`hypha-domain-builder` 是 Agent 系统 Builder，不是框架生成器或测试脚手架。
[Hypha](https://github.com/CodeSoul-co/Hypha) 是推荐基础，但已经批准的工程交接包可以为整个
产品或单独模块选择固定版本的 Hypha 官方包、Hypha 源码、受控混合方案、其他框架，或不使用
框架并由项目自行实现。

官方包是否存在会在开发时真实核验，计划中的包名不能当作已经发布。只有选择源码路线，或需要
对照源码审查包版本时，Coding Agent 才拉取或更新 Hypha。每条路线都必须记录版本或 Commit、
职责边界、测试、升级方式、Fallback 和 Rollback。

依照已经确认的需求，它会实现并验证：

- 业务工作流、Runtime/State、Event、Replay 和故障恢复；
- 受治理的 Tool、MCP、Execution、Memory/Context、Prompt/Model、Cache 和 Policy；
- 项目专属的 API、CLI、Web、App、Chatbot 或执行型交互界面；
- 数据和资产适配、环境变量契约、密钥管理与迁移；
- 模块归属、依赖来源、兼容性、升级、Fallback 与 Rollback 证据；
- 真实 Provider、集成与端到端测试，以及修复和回归循环；
- 干净环境启动验证、发布证据、启动说明、用户说明、运维说明和故障排查文档。

Mock 可以用于单元测试，但不能用来证明真实集成或完整用户流程已经可用。

## 怎样选择

- **只需要完整开发文档：**使用 `agent-native-requirements`。
- **需要完整 Agent 产品：**按顺序使用两个 Skill；由模块采用计划决定使用 Hypha 官方包、
  Hypha 源码、混合方案、其他框架或无框架实现。
- **已经有同等完整的批准文档：**直接使用 `hypha-domain-builder`；遇到关键契约缺失时，
  它会明确阻塞，而不是擅自补造需求。
- **产品不使用 Hypha：**仍然可以使用同一个 Builder，并严格遵循已经批准的其他框架或项目
  自建路线。

## 官方链接

- [下载两个 Skill](https://skills.code-soul.com)
- [Hypha — Agent-Native Runtime 与框架](https://github.com/CodeSoul-co/Hypha)
- [Plasmod — Agent-Native 数据与证据底座](https://github.com/CodeSoul-co/Plasmod)
- [CodeSoul Hugging Face](https://huggingface.co/CodeSoulco)
- [CodeSoul GitHub](https://github.com/CodeSoul-co)

## 反馈、联系与参与贡献

如果你发现说明不够清楚、安装遇到问题、拥有值得支持的真实场景，或有能让两个 Skill
更好用的建议，欢迎告诉我们。

- 发送邮件至 [openex@code-soul.com](mailto:openex@code-soul.com) 联系 CodeSoul。
- 可以使用本公开仓库的 Issues 提交公开的文档反馈和可复现的使用问题。
- 提交文档修改前，请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

请勿在 Issue、Pull Request 或邮件中提供密码、API Key、私有项目数据、客户信息或私有 Skill
包的内容。

## 开发团队与许可

由 **[CodeSoul](https://github.com/CodeSoul-co)** 开发与维护。

本仓库只包含公开说明文档。网站下载的 Skill 包属于源码可见软件，采用 PolyForm Strict
License 1.0.0，只允许许可证规定范围内的非商业使用。每个下载包内附带的许可证文本具有最终
约束力。说明仓库公开不代表允许复制、再分发、修改或商业使用私有 Skill 包。
