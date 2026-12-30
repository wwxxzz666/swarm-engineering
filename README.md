# Swarm Engineering · 蜂群工程协作

[English](README_EN.md) · [阅读 Skill](skills/swarm-engineering/SKILL.md) · [MITNC-1.0](LICENSE)

一套面向 AI 编程助手的通用多智能体工程协作技能。主 Agent 按任务依赖分工，在宿主支持时为子智能体按复杂度和出错成本分配模型与推理强度，明确谁能修改哪些文件，最后整合变更、验证结果并说明如何回退。

比如，登录页重复提交了两次请求，但整个页面只有一个文件。让三个 Agent 同时改这个文件，很容易互相覆盖。这个 Skill 会引导主 Agent 安排一人复现、一人检查接口约定，只有一人负责修改。最后再用同样的操作验证修复。

## 兼容性

核心流程写在 [SKILL.md](skills/swarm-engineering/SKILL.md) 中，采用 [Agent Skills 格式](https://agentskills.io/specification)。`agents/openai.yaml` 提供可选的 Codex 界面配置。其他工具可以直接读取核心指令。

| 环境 | 项目级安装目录 | 模型 / 强度分配方式 | 验证情况 |
| --- | --- | --- | --- |
| [OpenCode](https://opencode.ai/docs/skills/) | `.opencode/skills/swarm-engineering/` | 在角色配置中指定 `model` / `variant`（或 `#variant`）；省略时继承主会话 | 已核对官方目录与配置规则，未实测 |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.gemini/skills/swarm-engineering/` | 在角色定义或 `settings.json` 中覆盖 `model` 与生成参数 | 已核对官方目录与配置规则，未实测 |
| [Codex](https://developers.openai.com/codex/subagents/) | 见下方用户级安装方式 | 在角色配置中设 `model` / `model_reasoning_effort`；部分客户端支持按次传参 | 已从 GitHub 试装并核对文件，未做跨项目端到端测试 |

**能加载 Skill 和能并行执行是两件事。** 并行需要宿主允许创建、调度子 Agent 并收集结果。只有单 Agent 时，仍可按顺序执行调查、修改、测试和自查。自查不能替代独立审查。

**能分档调度和宿主允许切换也是两件事。** Skill 本身不写死具体模型名，只约定按任务复杂度与出错成本分档（轻量/标准/高强）、先轻后高和及时升档的策略。若宿主不支持按次切换或未暴露实际生效值，主 Agent 会保持默认或选用现有预置角色，并在分工记录和交付中如实说明。

## 安装

将仓库中的 [skills/swarm-engineering](skills/swarm-engineering) 整个目录复制到宿主的技能目录，保留随附的 LICENSE。安装后检查目录层级，确保 `swarm-engineering/SKILL.md` 可以直接访问。以下方式任选其一。

### OpenCode 和 Gemini CLI

只在当前项目使用时，可选上表对应路径。两个工具也都能从项目中的 `.agents/skills/swarm-engineering/` 或用户目录 `~/.agents/skills/swarm-engineering/` 加载，使用共享路径只需复制一次。重新打开项目，或在 Gemini CLI 中运行 `/skills reload`。

### Codex

将下面这句话发给 Codex。

```text
使用 $skill-installer 从 https://github.com/wwxxzz666/swarm-engineering/tree/main/skills/swarm-engineering 安装 swarm-engineering。
```

也可以手动将仓库里的 `skills/swarm-engineering` 文件夹复制到 `$CODEX_HOME/skills/`，未设置该变量时使用 `~/.codex/skills/`。重启 Codex 后，在新对话中输入 `$swarm-engineering`。

### 其他工具与自研 Agent

支持 Agent Skills 的工具可按其文档注册技能目录。自研 Agent 可以读取 `SKILL.md` 的名称和描述，任务匹配时加载正文，并将分派、等待和汇总步骤映射到自己的工具。没有技能加载器时，也可以手动提供正文作为本次任务的协作指令。

## 第一次试用

按宿主的方式选中技能后，先试一次只读任务。下面的自然语言示例不依赖特定客户端的命令语法。

```text
请使用 swarm-engineering 并行检查当前项目的启动流程和测试覆盖。
只读调查，不修改文件。按影响列出前三个问题，附文件位置和验证方法。
```

| 场景 | 示例提示词 |
| --- | --- |
| 前端改版 | `优化登录页和工作台。只改前端，核对后端鉴权契约，提供前后截图和回退方法。` |
| 故障排查 | `排查重复提交。分别检查事件绑定和请求重试，复现后做最小修复，验证失败后能重试。` |
| 跨端开发 | `给订单列表增加分页。先确定 API 契约，再并行实现前后端，验证空页和边界条件。` |
| 重构 | `拆分导出模块，保持对外接口和输出格式，安排独立审查并跑现有测试。` |
| 分档协作 | `排查登录超时并补充回归测试。先用轻量档定位相关代码和现有测试，关键根因分析与最终审查使用高强配置，说明各子任务实际分配与原因。` |

## 如何判断协作是否有效

- **分工有边界。** 同一文件同时只交给一人写。共享接口先定下来，独立任务再并行。
- **调度有负责人。** 默认只有主 Agent 创建和调度子 Agent。任务完成或受阻时，主 Agent 按剩余依赖调整分工，交接前确认原负责人已停止写入。
- **分歧能验证。** 例如排查接口慢时，若有人怀疑数据库，有人怀疑模型推理，先对照同一请求的查询和推理耗时。缺少分段计时时，说明还需要采集哪些数据。
- **档位有依据。** 检索与机械任务避免无差别拉满最高配置；关键决策与独立审查保留充足能力，低档卡住及时升档而不是反复重试。分工记录和交付说明列出实际指定项或默认继承情况。
- **已有工作能保留。** 修改前检查暂存、未暂存和未跟踪的目标文件。交付时说明如何只撤销本次改动。
- **结论有证据。** 主 Agent 核对实际差异，报告已运行的检查、结果和无法验证的部分。关键改动交给未参与实现的 Agent 复审。

简单任务可能由单 Agent 完成。并行通常消耗更多 Token，速度取决于任务依赖和整合成本；宿主支持时，合理分档有助于减少不必要的浪费。

## 许可

采用 [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)。使用或分发前请阅读完整条款，尤其是第 2 节。参见作者的[许可说明](https://github.com/wwxxzz666/open-knowledge-mitnc)。
