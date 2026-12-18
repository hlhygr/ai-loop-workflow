# Codex 接入

这里包含宿主参数和事件映射；核心规则位于仓库 skills。工作流使用宿主当前配置，不硬编码模型。

## 技能与发现

将仓库 `skills/` 中三个技能目录接入当前宿主的技能发现位置；本地使用可通过目录链接指向同一来源。无需安装或移动用户领域技能。更新/替换已有安装前核对其内容并备份，不覆盖未确认的本地改动。

在项目或会话指令中引用 `skills/dispatch-ai-loop-workflow/SKILL.md` 作为统一入口。已加载的入口不每轮重复读取；简单任务由入口直接处理，其他模块按需加载。具体发现机制需在当前宿主验证。

## 浏览器工具切换

优先使用用户指定的浏览器、标签页和会话。未指定浏览器时优先复用当前 Chrome 会话。用户提供 URL 时先查找并复用匹配的标签页，确认不存在后再打开原链接。

- 优先使用官方 Computer Use（`cua_repl`）。首次不可用时，重连原会话最多 3 次，任一次成功就继续使用。
- 对 Chrome 普通网页，若连续 3 次重连均失败，或官方工具已连接但缺少所需能力，自动切换到已配置且已授权的 CLI Chrome Use（原 CLI Computer Use，`codex-local-chrome`），无需再次询问。切换后在原 Chrome 会话中重新定位目标标签页，核对页面状态后继续，避免重复执行已生效的操作。
- 使用 CLI Chrome Use 时，优先用 `read_elements` 读取表格、下拉选项和弹窗，用 `inspect_element` 检查计算样式、真实悬停和匹配的 CSS 规则。按需启用扩展内置调试无需另行询问。
- 只有确认 CLI Chrome Use 无法满足当前任务，且必须使用独立 Chrome DevTools MCP（`chrome-devtools`）才能完成时，才询问用户是否切换。说明具体缺口、为什么需要 DevTools 及对当前会话的影响，获得明确同意后再调用。不要仅因一次读取失败或操作更方便就提议切换。
- 改用其他工具、更换浏览器或使用独立会话前，仍须说明对登录态、环境或复现条件的影响并取得用户明确同意。

## Reviewer

创建独立 Reviewer 时使用 `fork_turns="none"`，省略 `model` 和 `reasoning_effort` 以采用当前宿主配置；用户明确指定时仅按其要求设置对应字段。提供原始目标、对象、基线、约束和验证证据，并加 `[EVIDENCE_REVIEW_SUBAGENT=1]`。接到标记的 Reviewer 直接执行审查，不继续派生。

定向复核使用宿主 follow-up 能力，加 `[EVIDENCE_RECHECK=1]` 并提供原 findings 与修复范围；主 Agent 核实后继续已授权任务。超时、替换和容量遵循核心 Loop 策略及实际宿主能力。

## 可选 hook

现有事件 `SessionStart`、`UserPromptSubmit`、`PreCompact`、`Stop` 分别映射为 `start`、`prompt`、`compact`、`stop`。示例命令（替换为实际安装与工作区路径）：

```bash
python3 /path/to/AI-Loop-Workflow/adapters/codex/adapter.py --workspace /path/to/workspace
```

通过 stdin 接收原事件 JSON。适配器只处理所选工作区及子目录；会话绑定优先 `AI_LOOP_SESSION_ID`，其次 `CODEX_THREAD_ID`，最后 payload 的 `session_id`。输出保留已有 `hookSpecificOutput`/`systemMessage` 格式。信任、事件注册和重新加载由宿主控制；脚本测试不代表真实事件已触发。

## 旧安装兼容

旧 `scripts/planning.py` 入口委托给同仓库核心及本适配器，默认以工作流目录的父目录作为工作区，并映射宿主会话标识；适用于工作流直接放在工作区下的既有布局。旧 `hook` 命令继续支持。新绑定使用完整 ID 哈希；适配器只为原样符合 `[A-Za-z0-9._-]{1,120}` 的旧会话 ID 读取 `.active/thread-*`，不为需要替换或截断的标识猜测旧键。已有安全绑定无需批量迁移；不能无损匹配的旧标识需显式选计划，既有 hook 注册不变。其他布局的普通命令使用显式 `--workspace`；hook 使用上文的 adapter.py 命令，不使用旧 wrapper 的裸 hook 默认。

这是本地兼容入口，不是第二套实现。通用接入直接使用 `skills/planning/scripts/planning.py`；自定义计划根继续使用 `PLANNING_ROOT` 或 `--planning-root`。

经验候选脚本现在要求显式 `--plan-dir`；旧的仅 `--name` 调用会提示缺少参数，不再根据宿主或当前目录推断计划。
