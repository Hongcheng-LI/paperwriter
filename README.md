# paperwriter

适用于全学科科研论文写作、期刊风格学习、转刊与投稿包检查的通用 AI Agent Skill（兼容 Codex、Claude Code、Cursor 等支持本地文件操作与 Skill 规范的 Agent 工具）。

通过目标期刊的真实范文锚定研究领域、论证结构、语域与常用句式，依据作者的原始项目材料组织实验与研究事实，避免大模型脱离语境自由发挥（告别“通用 AI 腔”与瞎编方法）。参考文章用于学习写作，研究事实来自作者记录；二者严格分开。

> 本 README 分两部分：**Part A「使用者」** 面向需要用它写论文的作者；**Part B「开发者」** 面向想了解结构、修改或验证本仓库的人。可只读 Part A。

---

# Part A · 使用者

## 适用任务

- 初始化论文工作目录，整理期刊材料、研究证据与写作计划。
- 从目标期刊范文学习领域表达习惯、段落任务、信息顺序和证据组织。
- 构建论文主线、起草和修改英文稿件，并单独提供中文编辑说明。
- 基于作者最新 Word 稿进行转刊，保留其内容、公式和格式。
- 核对主稿、Supporting Information、图表、Cover Letter 等文件的一致性。
- 根据编辑的技术退回意见检查文章类型、实际字数与独立图表附件。

不用于替代原始实验核验，也不承诺投稿接收、科学正确性或查重结果。单句润色通常无需启用完整工作流。

## 环境要求

- 任意支持本地文件读写与 Skill 规范的 **AI Agent 工具**（如 Codex、Claude Code、Cursor 等）。
- 推荐本机安装 **Python 3.10+**（用于目录初始化、材料清单与占位符检查；若缺失，Agent 会按内置模板降级创建目录）。
- 如需直接生成或修改 `.docx` 正式主稿，建议具备可用的 Word/DOCX 读写环境。

## 安装

任选一种方式，把本仓库放到你所用 Agent 工具的 skills 目录中，并命名为 `paperwriter`。

**方式一：让 Agent 帮你装（推荐给不熟悉命令行的用户）**

在你的 Agent 工具中直接说：

```text
请把 [https://github.com/Hongcheng-LI/paperwriter](https://github.com/Hongcheng-LI/paperwriter)
安装为我的本地 skill，目录名用 paperwriter。
```

Agent 会自行拉取仓库并放到对应的 skills 目录；若本机缺少 git，也可让 Agent 通过下载解压的方式完成。

**方式二：命令行手动安装**

将仓库克隆到你所用工具的 skills 目录下（以下以 Codex 和 Claude Code 为例，其他工具请替换为对应路径）：

- **macOS / Linux (bash / zsh)**：

```bash
# Codex 示例
git clone [https://github.com/Hongcheng-LI/paperwriter.git](https://github.com/Hongcheng-LI/paperwriter.git) "${CODEX_HOME:-$HOME/.codex}/skills/paperwriter"

# Claude Code 示例
git clone [https://github.com/Hongcheng-LI/paperwriter.git](https://github.com/Hongcheng-LI/paperwriter.git) "$HOME/.claude/skills/paperwriter"
```

- **Windows (PowerShell)**：

```powershell
# Codex 示例
git clone [https://github.com/Hongcheng-LI/paperwriter.git](https://github.com/Hongcheng-LI/paperwriter.git) "$env:USERPROFILE\.codex\skills\paperwriter"

# Claude Code 示例
git clone [https://github.com/Hongcheng-LI/paperwriter.git](https://github.com/Hongcheng-LI/paperwriter.git) "$env:USERPROFILE\.claude\skills\paperwriter"
```

已有同名安装时，先保留本地定制内容，再同步更新，不直接覆盖。

## 快速开始

> 提示：不同 Agent 调用 Skill 的语法略有差异（例如 Codex 可用 `$paperwriter`，Claude Code 可用 `/paperwriter`，或直接在对话中说明“使用 `paperwriter` skill”）。以下示例均采用通用写法。

**1. 初始化论文工作目录。** 在 Agent 工具中打开你的论文项目文件夹，输入：

```text
使用 paperwriter skill，为当前论文项目初始化工作目录。
请说明需要准备哪些材料，以及应该存放在哪里。
```

初始化后，作者最常接触的核心目录如下：

```text
<project-root>/
├── 01_inputs/            # 原始输入材料（只读），含目标期刊范文、投稿指南与研究数据
├── 04_manuscript_plan/   # 期刊画像（journal_profile.md）与章节写作蓝图
├── 05_drafts/            # 工作稿件，默认主稿为 merged_manuscript/manuscript.docx
└── 06_submission/        # 经作者最终确认的投稿包与清单
```

**2. 学习目标期刊。** 把目标期刊参考论文放到 `01_inputs/01_target_journal/reference_articles`，输入：

```text
使用 paperwriter skill，学习我提供的目标期刊论文。
请分析它们的写作结构、论证逻辑、领域表达习惯和结果组织方式，并结合我的研究内容，
提出适合本项目的论文写作框架。不要从参考论文中编造我的实验结果。
```

Agent 会先给出推荐的叙事架构及其依据，并说明材料范围与提取局限，交你确认后再进入下一步。

**3. 建立研究证据与主线。** 提供真实研究结果、方法、数据、图表与现有草稿。先明确主要科学问题、核心证据与结论边界，再制定各章节写作蓝图；重要的范围与核心结论会先请你确认。

**4. 起草与修改。** 按已确认的主线分节撰写（语言可与作者约定，默认英文稿 + 中文段落级写作说明）。新项目默认以 `05_drafts/merged_manuscript/manuscript.docx` 作为唯一正式工作主稿。

**5. 投稿前检查。** 核对主稿、Supporting Information、图表与 Cover Letter 的数据、编号、引用及格式一致性。本地文件准备完成不等于正式提交：需作者确认科学内容后才整理投稿包，且不会自动外发提交。

> 转刊（journal transfer）见 `references/official-guidance-and-docx.md`；技术退回（字数、图表独立上传等）见 `references/technical-resubmission.md`。

## 使用示例

- 初始化工作目录：`使用 paperwriter skill，为这个论文项目初始化工作目录。`
- 先学期刊再定主线：`使用 paperwriter skill，先学习我提供的目标期刊文章，再结合我的研究结果提出论文主线和章节安排。`
- 处理技术退回：`使用 paperwriter skill，依据指定文件夹中的最新投稿文件，处理编辑提出的字数统计和图表独立上传要求。`

## 工作原则

原始数据只读；优先保留作者最新版本；重要结论可追溯。区分期刊要求、范文习惯、研究事实与编辑判断。写作时锚定范文的修辞功能、领域语域与常用句法模式，但严禁逐句套壳改写；对未知参数保留核对事项，不从范文补造方法。

转刊时分别检查数据、正文信息和字符格式。技术重投时先统计实际字数，再判断是否需要删减，按适用要求拆分图表并校准主稿与 SI 引用。这里没有固定某个期刊的字数上限或通用的图表上传方式。

---

# Part B · 开发者

> 仅在需要了解内部结构、修改或验证本仓库时阅读。

## 文件结构

- `SKILL.md`：入口、适用边界、任务路由和工作流。
- `references/`：写作、证据、方法、Word 保真、投稿包及技术重投指引。
- `scripts/project_tools.py`：项目初始化、材料清单与占位符检查工具。
- `scripts/test_project_tools.py`：隔离临时目录中的功能测试。
- `assets/`：通用目录结构和证据记录模板。

本仓库不包含作者论文、实验记录、原始数据、文献全文或访问凭据。

## 验证

修改 `scripts/` 下的工具后，可在仓库根目录运行以下测试确认行为未变：

```text
python -m unittest discover -s scripts -p "test_*.py" -v
```

这些测试覆盖脚本的以下行为：初始化（幂等、保留用户文件、冲突预检）、安全路径（拒绝路径逃逸与符号链接重定向）、材料清单（revision 与 scope）、占位符检查。它们**只验证脚本行为，不验证论文写作质量，也不等同于科学或格式审查通过**。