# AI Loop Workflow

AI Loop 根据用户目标自动分诊、发现当前环境的能力并按需加载，组织执行、验证、必要审查与交付。使用者直接描述目标，无需选择任务类型或执行链。工作流不绑定具体模型，不管理用户的领域技能。

## 开始使用

把工作流下载到 Agent 能读取的位置。使用 Git 时可以运行下面的命令，最后一行会显示仓库的绝对路径。

```bash
git clone https://github.com/hlhygr/ai-loop-workflow.git
cd ai-loop-workflow
pwd -P
```

### 在一次会话中使用

在你实际要处理的业务项目中打开 Agent，把下面这句话与任务一起发给它。将 `/path/to/ai-loop-workflow` 换成上一步显示的目录。

> 请读取 `/path/to/ai-loop-workflow/skills/dispatch-ai-loop-workflow/SKILL.md`，按其中的规则处理本次任务。

这个[入口](skills/dispatch-ai-loop-workflow/SKILL.md)会根据任务决定何时读取同仓库的 planning、审查技能和其他说明。若宿主只能对话，可以先提供入口文件的内容，再按任务需要提供它引用的文件。

### 在同一项目中长期使用

如果宿主支持项目级 `AGENTS.md`，将下面一行追加到**业务项目根目录**的 `AGENTS.md`，保留项目已有规则。文件不存在时可以新建。将示例路径换成 Agent 在该项目中能读取的实际路径。

```markdown
处理本项目任务时，使用 `/path/to/ai-loop-workflow/skills/dispatch-ai-loop-workflow/SKILL.md` 作为工作流入口，按任务需要加载其中引用的技能。
```

在业务项目中新开会话即可直接描述任务。首次接入时，可以问 Agent：“请按本项目的配置打开 AI Loop 入口，告诉我实际读取的文件路径，以及什么情况下会加载 planning。”核对返回的路径是否指向刚下载的仓库。团队共用项目指令时，可约定一致的目录布局，并在指令中写明从业务项目根目录到入口的相对路径。

使用其他宿主时，可把同一句指令放入该宿主的项目指令配置。需要通过 Codex 的技能目录发现三个核心技能，或配置生命周期 hook 时，参见 [Codex 接入说明](adapters/codex/README.md)。

## 结构与规范

| 位置 | 职责 |
|---|---|
| [dispatch-ai-loop-workflow](skills/dispatch-ai-loop-workflow/SKILL.md) | 核心入口：自动分诊、按需加载、权限与证据边界 |
| [evidence-based-review](skills/evidence-based-review/SKILL.md) | 独立证据审查和定向复核 |
| [planning](skills/planning/SKILL.md) | 任务状态、证据、显式选择和恢复 |
| [Loop 策略](skills/dispatch-ai-loop-workflow/references/loop-strategy.md) | 审查与修复的通过条件和收敛 |
| [adapters](adapters/README.md) | 连接宿主工具、独立上下文与生命周期事件 |
| [术语](terminology.md) | 概念解释，不复制执行规范 |

三个核心技能随同一份源码维护。用户的页面开发、文档、服务集成等技能由当前环境发现和调用，不复制进工作流，不作为工作流扩展注册。

## 工具与兼容性

核心规则以文本提供；文件和命令能力不是使用分诊原则的前提。可选 planning 工具仅依赖 Python 3.10+ 标准库，支持任意显式工作区和计划根目录，不依赖其他安装的技能。能力不足时保留验证缺口，不把自查称为独立审查或把对话摘要称为持久化。

```bash
python3 skills/planning/scripts/planning.py --workspace /path/to/project init task-name
python3 skills/planning/scripts/planning.py --workspace /path/to/project --plan-id <id> brief
python3 -m unittest discover -s tests -v
```

Codex 有 [参考适配](adapters/codex/README.md)；其他宿主按同一接入契约实现，不修改分诊规则。文件、脚本和隔离测试通过不等于所有宿主已实测。当前验证边界见 [进度](progress.md)。

## 许可证与维护来源

采用 [MIT License](LICENSE)，允许自由使用、修改和集成，分发时保留版权及许可声明。本地使用与 GitHub 分发共用这一份源码；不附带个人计划、业务历史或用户领域技能。
