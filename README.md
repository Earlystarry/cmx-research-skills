# cmx-research-skills

cmx 个人科研 Skill 收集。Codex 在可信项目中可以发现 `.agents/skills/` 下的三项工作流。

| 交付物 | Skill |
| --- | --- |
| 中文读论文报告、组会或答辩的可编辑 Word / PPT | `office-academic-skill` |
| 论文段落、LaTeX 正文、投稿回复和学术文字润色 | `research-writing-skill` |
| 科研代码、统计、仿真、绘图和可复现实验 | `scientific-toolkit-skill` |

打开 PDF、编辑 Word、制作幻灯片等通用文件操作由环境中可用的对应工具处理。科研 Skill 补充交付物的证据、术语和实验要求。

可选的本地 MCP 配置见 [配置示例](examples/research-local.config.toml)。需要领域工具时，把示例中的表合入相应的本机配置或具名配置文件，替换启动命令和参数，再启用该表。可用 `codex -p research-local mcp list` 检查具名配置的注册结果。需要回退时去掉该表的覆盖，或将其 `enabled` 设为 `false`。
