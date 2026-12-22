# agent-skills

这里维护四个中文 Codex 技能。每个目录中的 `SKILL.md` 定义工作流程，`agents/openai.yaml` 保存显示信息与调用策略。

| 技能 | 适用场景 |
| --- | --- |
| [solution-design](solution-design/SKILL.md) | 判断是否值得开发，整理推荐方案和验收方式。 |
| [review-proposal](review-proposal/SKILL.md) | 对已有方案按风险选择聚焦复核或多 Agent 审查，给出决策和修正建议。 |
| [surface-assumptions](surface-assumptions/SKILL.md) | 显式调用 `$surface-assumptions`，检查结论依赖的事实和隐藏假设。 |
| [merge-conflict-triage](merge-conflict-triage/SKILL.md) | 分支整合遇到冲突时保留现场，说明影响，等待确认。 |

## 本地使用

将仓库放在技能扫描目录之外。在仓库根目录执行以下命令，把技能链接到 Codex 的用户技能目录。已有同名入口会跳过，请先核对版本并备份，避免同一技能在多个目录重复加载。

```sh
mkdir -p "$HOME/.agents/skills"
for name in solution-design review-proposal surface-assumptions merge-conflict-triage; do
  target="$HOME/.agents/skills/$name"
  if [ -e "$target" ] || [ -L "$target" ]; then
    printf '已存在，跳过 %s\n' "$target"
    continue
  fi
  ln -s "$PWD/$name" "$target"
done
```

直接在仓库中修改和提交技能。符号链接读取当前工作区的文件，包括未提交的修改。移动仓库后需更新链接。
