# Swarm Engineering · 蜂群工程协作

[English](README_EN.md) · [阅读 Skill](skills/swarm-engineering/SKILL.md) · [MITNC-1.0](LICENSE)

让 Codex 根据任务依赖分配工作，让每个子 Agent 知道自己能改哪些文件、需要交付什么，最后由主 Agent 合并结果并验证。

比如，登录页重复提交了两次请求，但整个页面只有一个文件。让三个 Agent 同时改这个文件，很容易互相覆盖。这个 Skill 会引导主 Agent 安排一人复现、一人检查接口约定，只有一人负责修改。最后再用同样的操作验证修复。

## 安装

将下面这句话发给 Codex。安装前可以先查看 [Skill 全文](skills/swarm-engineering/SKILL.md)。

```text
使用 $skill-installer 从 https://github.com/wwxxzz666/swarm-engineering/tree/main/skills/swarm-engineering 安装 swarm-engineering。
```

也可以手动将仓库里的 `skills/swarm-engineering` 文件夹复制到 `$CODEX_HOME/skills/`，未设置该变量时使用 `~/.codex/skills/`。重启 Codex 后，在新对话中输入 `$swarm-engineering`。

## 第一次试用

先用一次只读任务观察分工，再决定是否实施修改。

```text
$swarm-engineering 请并行检查当前项目的启动流程和测试覆盖。
只读调查，不修改文件。按影响列出前三个问题，附文件位置和验证方法。
```

| 场景 | 可以直接发给 Codex 的提示词 |
| --- | --- |
| 前端改版 | `$swarm-engineering 优化登录页和工作台。只改前端，核对后端鉴权契约，提供前后截图和回退方法。` |
| 故障排查 | `$swarm-engineering 排查重复提交。分别检查事件绑定和请求重试，复现后做最小修复，验证失败后能重试。` |
| 跨端开发 | `$swarm-engineering 给订单列表增加分页。先确定 API 契约，再并行实现前后端，验证空页和边界条件。` |
| 重构 | `$swarm-engineering 拆分导出模块，保持对外接口和输出格式，安排独立审查并跑现有测试。` |

## 如何判断协作是否有效

- **分工有边界。** 同一文件同时只交给一人写。共享接口先定下来，独立任务再并行。
- **已有工作能保留。** 修改前检查暂存、未暂存和未跟踪的目标文件。交付时说明如何只撤销本次改动。
- **结论有证据。** 主 Agent 核对实际差异，报告已运行的检查、结果和无法验证的部分。关键改动交给未参与实现的 Agent 复审。

实际并行需要当前环境支持 [Codex 子 Agent](https://developers.openai.com/codex/subagents/)。本仓库提供中文指令和界面配置，无需额外服务。简单任务可能由单 Agent 完成。并行通常消耗更多 Token，速度取决于任务依赖和整合成本。

## 许可

采用 [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)。使用或分发前请阅读完整条款，尤其是第 2 节。参见作者的[许可说明](https://github.com/wwxxzz666/open-knowledge-mitnc)。
