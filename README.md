# FDE Knowledge Base

我在学习成为 **FDE（Forward Deployed Engineer，前线部署工程师）** 的过程中积累的经验、规则和检查清单。

这里的每一条都来自真实的开发过程（主要是 [Project-Portfolio](https://github.com/hemu299808-code/Project-Portfolio) 里的项目），包括踩过的坑、做过的取舍，以及查证过的规范。

## 怎么用

| 什么时候 | 看哪里 |
|---|---|
| 开新项目、接新需求之前 | [checklists/project-kickoff.md](checklists/project-kickoff.md) |
| 要做技术决定的时候 | [principles/decision-making.md](principles/decision-making.md) |
| 把任务交给 AI 编码助手（Devin 等）的时候 | [principles/working-with-ai-agents.md](principles/working-with-ai-agents.md) |
| 审核 PR 的时候 | [checklists/pr-review.md](checklists/pr-review.md) |
| 上线部署之前 | [checklists/pre-deploy.md](checklists/pre-deploy.md) |
| 遇到具体技术问题 | 下面的「技术」目录 |

## 目录

**原则**
- [做决定的原则](principles/decision-making.md)
- [和 AI 编码助手协作](principles/working-with-ai-agents.md)

**技术**
- [大模型应用 / 智能体](engineering/llm-apps.md)
- [前端](engineering/frontend.md)
- [数据库与知识库](engineering/database.md)
- [Docker 与部署](engineering/docker-and-deployment.md)
- [Git 与 GitHub](engineering/git-and-github.md)
- [飞书接入](integrations/feishu.md)

**合规**
- [国内合规要点：数据出境、大模型登记、等保](compliance/china.md)

**检查清单**
- [项目启动](checklists/project-kickoff.md)
- [PR 审核](checklists/pr-review.md)
- [上线前](checklists/pre-deploy.md)

**其他**
- [更新日志](CHANGELOG.md)
- [新经验模板](templates/lesson.md)

## 每条经验的格式

```markdown
### 一句话规则
- **规则**：具体怎么做
- **为什么**：踩过什么坑，或者依据是什么
- **怎么用**：下次遇到时的操作
- 来源：项目名 · 日期
```

## 怎么更新

1. 每个开发阶段的 PR 里都有一节「值得记进知识库的经验」。PR 合并后，把这些经验整理进对应的文件。
2. 同一件事已经有记录的，**更新原来那条**，不要重复写。发现旧经验是错的，就改掉，并在更新日志里写明原因。
3. 每次更新都在 [CHANGELOG.md](CHANGELOG.md) 里记一笔。

> 法规相关的内容整理自官方文件和律所解读，**不构成法律意见**，以官方原文和法务意见为准。
