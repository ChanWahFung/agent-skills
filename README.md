# Agent Skills

面向软件开发的中文技能集，适用于支持 [Agent Skills](https://agentskills.io/) 标准的 AI 工具。

[快速安装](#快速安装) · [调用示例](#调用示例) · [本地维护](#本地维护) · [MIT 许可](LICENSE)

| 你遇到的问题 | 选用技能 | 你会得到 |
| --- | --- | --- |
| 有了需求，具体要实现什么？ | [`solution-design`](solution-design/SKILL.md) | 供讨论的初步方案，包含建议方向、行为变化和待定事项 |
| 系统慢在哪里，哪个优化方向值得投入？ | [`performance-investigation`](performance-investigation/SKILL.md) | 性能瓶颈的证据、可验证的优化方案和实际能力边界 |
| 照着文档开发，哪里可能做错或无法验收？ | [`review-proposal`](review-proposal/SKILL.md) | 文档中的遗漏和矛盾、影响范围及修正建议 |
| AI 把哪些未经我确认的细节当成了定论？ | [`surface-assumptions`](surface-assumptions/SKILL.md) | 隐含的假设、判断错误的后果及核实方法 |
| 解决 Git 冲突时，怎样避免破坏已有功能？ | [`merge-conflict-triage`](merge-conflict-triage/SKILL.md) | 双方意图、不同取舍的风险和处理建议，供你决策 |

## 快速安装

在项目目录中使用 [Skills CLI](https://github.com/vercel-labs/skills) 安装，按提示选择技能和目标工具。

```sh
pnpm dlx skills add ChanWahFung/agent-skills
```

只需要方案设计时，用 `--skill` 指定技能名。

```sh
pnpm dlx skills add ChanWahFung/agent-skills --skill solution-design
```

也可以手动将所需技能的完整文件夹复制到工具的技能目录。需要直接修改源码时，参见[本地维护](#本地维护)。同一技能只选一种安装方式。

## 调用示例

各技能可以独立使用，无需按顺序调用。用你的工具选中所需技能，再输入对应的请求。

### 整理初步方案 · `solution-design`

可以用一句话描述想法，也可以沿用已有的讨论。对于复杂需求，先澄清目标和约束，再起草方案，能减少误解。

```text
请把刚才讨论的需求整理成一份初步方案，供我们继续讨论。
从用户的操作和结果说起，说明哪些地方会变、哪些要保持不变。
把已经达成的共识、你建议的做法和仍需讨论的问题分开写。
```

技能只做调研和设计，交付草案后不会自动进入开发。

### 诊断性能并验证方案 · `performance-investigation`

适合性能目标明确、原因不明，或多轮优化仍未达标的场景。已有压测记录可以直接接着用。

```text
用户反馈高峰期翻页很慢，我怀疑要加缓存。先检查我的判断是否成立。
复用已有压测记录，指出最值得验证的假设和能推翻它的反例。
可以在本机隔离环境中验证原型。每轮先说明预期收益、对照方法和停止条件。
最后给出实际改善、未达目标和建议，不进入正式开发。
```

只想讨论时，可以明确要求「仅分析已有证据，不运行原型」。参见[翻页案例](performance-investigation/examples/formal-answer-concurrency.md)。

### 评审开发文档 · `review-proposal`

检查开发文档能否指导实施和验收。可以评审单份文档，也可以交叉核对多份材料，无需特定模板。

```text
请评审我提供的开发文档，判断是否具备开工条件。
对照需求、实施安排和验收条件，找出相互矛盾的描述、遗漏的异常情况和验收缺口。
逐项标明文档依据、可能的后果和最小修正建议，指出哪些问题必须在开发前解决。
```

默认只读。可以要求「快速审查」或「只复核上次指出的问题」。完整评审需要多 Agent 协作，工具不支持时会说明限制并提供单 Agent 预审。

### 找出 AI 未明说的假设 · `surface-assumptions`

即使文档前后一致，你和 AI 对同一需求的理解也可能不同。初步方向明确时就可以核对这些差异，也可以在方案定稿后、开发前再次确认。

```text
回看刚才的讨论，列出你的方案中未明说、也未经我确认的关键假设。
如果某个假设不成立，实际结果会有什么不同？
请说明哪些可以查证，哪些需要我做决定。
```

这个技能**仅在显式调用时运行**。没有指定分析对象时，默认检查最近一段有实质内容的 AI 回答及相关上下文。

### 分析 Git 冲突并给出建议 · `merge-conflict-triage`

可以在合并前预判风险，也可以在冲突发生后分析现场。除了 Git 标记的冲突，还会检查两边的改动合在一起是否会破坏原有行为。

```text
请保留当前冲突现场，结合提交记录和调用方，说明双方分别想解决什么问题。
逐处说明冲突在哪里，只保留其中一方会丢失什么行为。
给出处理建议和理由，等我确认后再解决冲突。
```

发现冲突时，技能会暂停写操作，等你决定如何处理。确认解决方案不会自动授权额外提交或推送。

## 本地维护

每个技能都有独立目录，以 `SKILL.md` 为入口。如果工具支持符号链接，可以让它直接读取本地仓库中的技能，用 Git 管理版本。

<details>
<summary>在 macOS 或 Linux 上创建符号链接（以 ~/.agents/skills 为例）</summary>

在技能扫描目录之外克隆仓库。已有本地仓库时，直接进入仓库根目录，跳过克隆步骤。

```sh
git clone https://github.com/ChanWahFung/agent-skills.git
cd agent-skills
```

在仓库根目录执行以下命令。将 `skills_dir` 设为工具的技能目录。脚本会跳过该目录内已有的同名入口。如果工具还会扫描其他目录，请先检查是否有重复安装。

```sh
skills_dir="$HOME/.agents/skills"
mkdir -p "$skills_dir"
for dir in "$PWD"/*; do
  [ -f "$dir/SKILL.md" ] || continue
  name=${dir##*/}
  target="$skills_dir/$name"
  if [ -e "$target" ] || [ -L "$target" ]; then
    printf '已存在，跳过 %s\n' "$name"
    continue
  fi
  ln -s "$dir" "$target"
done
```

符号链接指向工作区文件，包括未提交的修改。运行 `git pull --ff-only` 更新仓库后，重新执行上面的脚本即可为新增技能创建链接。移动仓库后需更新原有链接。

</details>
