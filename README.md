# Agent Skills

面向软件开发的中文技能集，适用于支持 [Agent Skills](https://agentskills.io/) 标准的 AI 工具。

[快速安装](#快速安装) · [调用示例](#调用示例) · [本地维护](#本地维护) · [MIT 许可](LICENSE)

| 你遇到的问题 | 选用技能 | 你会得到 |
| --- | --- | --- |
| 有个需求，值得开发吗？ | [`solution-design`](solution-design/SKILL.md) | 推荐方向、行为变化、待决策项和验收场景 |
| 方案写好了，可以开工吗？ | [`review-proposal`](review-proposal/SKILL.md) | 放行判断、按优先级排列的问题和最小修正建议 |
| 这条结论依赖哪些未经确认的前提？ | [`surface-assumptions`](surface-assumptions/SKILL.md) | 事实来源、关键假设、推断依据和验证方法 |
| Git 冲突两边都改了逻辑，怎么合？ | [`merge-conflict-triage`](merge-conflict-triage/SKILL.md) | 双方意图、可能丢失的行为和合并建议 |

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

以「批量导出工单」为例。每个技能都可以独立使用，按你的工具支持的方式选中技能，再输入下面的请求。

### 设计方案 · `solution-design`

```text
客服主管每天要逐条下载已结案工单。现有系统支持按部门查询和单条下载。
请先判断能否复用现有能力，再给出最小方案和验收条件。
```

技能只做调研和设计。证据支持时，也会建议沿用现有流程、延后或取消开发。

### 审查方案 · `review-proposal`

```text
评审这个方案：主管提交导出请求，后台生成文件，通过站内通知发送下载链接。
请先判断能否开工，重点检查调岗后能否下载原部门数据，以及任务重试会不会重复发送通知。
```

默认只读。完整评审由三名 Agent 分别检查目标、流程和交付，另一名 Agent 独立寻找反例。如果工具不支持多 Agent 协作，技能会说明限制并提供单 Agent 预审。

- 想先看主要风险，可以说「快速审查」。
- 已修改方案，可以说「只复核上次的权限问题」。

### 检查隐藏假设 · `surface-assumptions`

```text
检查这条结论：“下载链接 24 小时后失效，所以员工调岗后无法下载原部门数据。”
哪些前提还没证实？怎样验证？
```

这个技能**仅在显式调用时运行**。在这个例子里，24 小时限定了链接的使用期限。要判断调岗后还能不能下载，还要确认系统是否在下载时重新检查权限。

### 分析 Git 冲突 · `merge-conflict-triage`

```text
当前 rebase 已暂停。一边增加了部门权限检查，另一边增加了链接过期检查。
请结合提交历史和调用方，说明两边各自保护了什么。只给建议，保留现场。
```

遇到文本或业务语义冲突时，技能会暂停写操作。确认解决方案不会自动授权额外提交或推送。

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
