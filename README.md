# Agent Skills for Codex

四个中文 Codex 技能，帮你设计功能、评审方案、识别隐藏假设，以及在 Git 冲突时理清双方的改动意图。

[快速安装](#快速安装) · [调用示例](#调用示例) · [本地维护](#本地维护) · [MIT 许可](LICENSE)

| 你遇到的问题 | 选用技能 | 你会得到 |
| --- | --- | --- |
| 有个需求，值得开发吗？ | [`$solution-design`](solution-design/SKILL.md) | 推荐方向、行为变化、待决策项和验收场景 |
| 方案写好了，可以开工吗？ | [`$review-proposal`](review-proposal/SKILL.md) | 放行判断、按优先级排列的问题和最小修正建议 |
| 这条结论依赖哪些未经确认的前提？ | [`$surface-assumptions`](surface-assumptions/SKILL.md) | 事实来源、关键假设、推断依据和验证方法 |
| Git 冲突两边都改了逻辑，怎么合？ | [`$merge-conflict-triage`](merge-conflict-triage/SKILL.md) | 双方意图、可能丢失的行为和合并建议 |

## 快速安装

把下面这段话发给 Codex。只想装一个技能时，保留对应的目录名即可。需要直接编辑技能的用户可以跳到[本地维护](#本地维护)，两种安装方式任选其一。

```text
$skill-installer 请从 GitHub 仓库 ChanWahFung/agent-skills 的 master 分支安装以下技能：
solution-design、review-proposal、surface-assumptions、merge-conflict-triage
```

安装后，在下一轮对话输入 `$` 查看可用技能。如果列表没有更新，重启 Codex。

## 调用示例

四个技能可以独立使用。以「批量导出工单」为例，选择与你当前任务最接近的提示词，替换其中的业务细节即可。

### 设计方案

```text
$solution-design 客服主管每天要逐条下载已结案工单。现有系统支持按部门查询和单条下载。
请先判断能否复用现有能力，再给出最小方案和验收条件。
```

技能只做调研和设计。证据支持时，也会建议沿用现有流程、延后或取消开发。

### 审查方案

```text
$review-proposal 评审这个方案：主管提交导出请求，后台生成文件，通过站内通知发送下载链接。
请先判断能否开工，重点检查调岗后能否下载原部门数据，以及任务重试会不会重复发送通知。
```

默认只读。完整评审由三名 Agent 分别检查目标、流程和交付，第四名独立寻找反例，再对照初步结论复核。仅要求「简短汇报」会保留完整评审深度。

- 想先看主要风险，可以说「快速审查」。
- 已修改方案，可以说「只复核上次的权限问题」。

### 检查隐藏假设

```text
$surface-assumptions 检查这条结论：“下载链接 24 小时后失效，所以员工调岗后无法下载原部门数据。”
哪些前提还没证实？怎样验证？
```

这个技能**仅在显式调用时运行**。在这个例子里，24 小时限定了链接的使用期限。要判断调岗后还能不能下载，还要确认系统是否在下载时重新检查权限。

### 分析 Git 冲突

```text
$merge-conflict-triage 当前 rebase 已暂停。一边增加了部门权限检查，另一边增加了链接过期检查。
请结合提交历史和调用方，说明两边各自保护了什么。只给建议，保留现场。
```

遇到文本或业务语义冲突时，技能会暂停写操作。确认解决方案不会自动授权额外提交或推送。

## 本地维护

适合希望修改技能、跟踪上游更新或回退版本的用户。每个技能的 `SKILL.md` 定义工作方式，`agents/openai.yaml` 定义显示信息和调用策略。

<details>
<summary>在 macOS 或 Linux 上用符号链接安装</summary>

在技能扫描目录之外克隆仓库。已有本地仓库时，直接进入仓库根目录，跳过克隆步骤。

```sh
git clone https://github.com/ChanWahFung/agent-skills.git
cd agent-skills
```

在仓库根目录执行以下命令。脚本会跳过已有的同名目录或链接，包括 Codex 安装器管理的副本。切换安装方式前，请先核对来源并备份要保留的版本。

```sh
mkdir -p "$HOME/.agents/skills"
for name in solution-design review-proposal surface-assumptions merge-conflict-triage; do
  target="$HOME/.agents/skills/$name"
  installed="${CODEX_HOME:-$HOME/.codex}/skills/$name"
  if [ ! -f "$PWD/$name/SKILL.md" ]; then
    printf '找不到 %s/SKILL.md，请检查当前目录\n' "$name"
    break
  fi
  if [ -e "$target" ] || [ -L "$target" ] || [ -e "$installed" ] || [ -L "$installed" ]; then
    printf '已存在，跳过 %s\n' "$name"
    continue
  fi
  ln -s "$PWD/$name" "$target"
done
```

Codex 直接读取工作区文件，包括未提交的修改。在仓库根目录运行 `git pull --ff-only` 可快进更新。移动仓库后需重新设置链接。

</details>

### 按需加载的参考资料

| 资料 | 何时读取 |
| --- | --- |
| [复杂方案检查清单](solution-design/references/design-checklist.md) | 设计涉及跨服务、权限、并发、迁移或容量等风险时 |
| [高风险方案检查清单](review-proposal/references/review-checklist.md) | 评审需要核对契约、授权、数据一致性或回退路径时 |
| [报告示例](review-proposal/references/reporting-examples.md) | 需要解释争议、区分已证实问题与待验证风险时 |
