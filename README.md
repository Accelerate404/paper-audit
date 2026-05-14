# Paper Audit — Academic Paper Audit Tool

[![Claude Code Skill](https://img.shields.io/badge/Claude_Code-Skill-blue)](https://claude.ai) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

**English** | [中文](#中文介绍)

---

A circular verification framework for quantitative research papers with code implementations. It establishes an **audit file** as the single source of truth, then runs a **paper → code → data → paper** consistency loop.

```
  ┌──────────┐    read formulas     ┌──────────┐
  │  PAPER   │ ──────────────────→  │  CODE    │
  │  .md/.tex │                     │  .py/.r   │
  └────┬─────┘                      └────┬─────┘
       ↑                                 ↓
       │    compare values               │ run & export
       │                                 ↓
  ┌────┴─────┐                      ┌──────────┐
  │  AUDIT   │ ←── cross-validate ──│  DATA    │
  │  .xlsx   │                      │  output  │
  └──────────┘
```

## Why This Exists

When writing quantitative papers with code, the most common mistakes are:

- Numbers in the paper don't match code output
- Formulas are implemented differently than described
- Figures are missing or mislabeled
- Code changes after writing — paper no longer reflects actual results

This skill catches these issues before submission.

## When to Use

You have:
- A complete paper draft with formulas, numerical results, figures
- Working code that produces output data (Excel, CSV, JSON)
- Need to verify every number in the paper matches the code output

## Audit Items

| # | Item | What It Checks |
|---|------|----------------|
| 1 | **Formula-Code Consistency** | Every formula in paper → grep its code implementation |
| 2 | **Numerical Accuracy** | Cross-validate every number against audit Excel; flag untraceable values as CRITICAL |
| 3 | **Figure Completeness** | File existence, text references, content-caption match, no broken markup |
| 4 | **Code Reproducibility** | Run code twice, compare outputs (diff < 1e-10) |
| 5 | **LaTeX Repair** | Fix control character corruption from Pandoc conversion |
| 6 | **Statistical Enhancement** | Bootstrap CI / Fisher z / Bonferroni correction for N < 30 |
| 7 | **Reference Validation** | DOI resolution, author-year-title match, web search verification |
| 8 | **Journal Format** | Abstract length, keywords, highlights, required declarations |
| 9 | **Document Export** | Convert to formatted Word/PDF |

## Usage

### Configure

When you invoke the skill, tell me:

```
1. Paper file path (.md or .tex)
2. Code directory
3. Data output file (.xlsx / .csv / .json)
4. Audit scope: all, or specific items (e.g., "1,2,3")
5. Target journal name (for format checks)
```

### Run

```
/paper-audit
```

### Recheck after fixes

```
/paper-audit recheck
```

## Output

After all checks, a structured report is produced:

| Item | Status | Issues |
|------|--------|--------|
| Formula-Code | pass/fail | count |
| Numerical values | pass/fail | count |
| Figures | pass/fail | count |
| ... | ... | ... |
| **Overall** | **pass/warn/fail** | **total** |

Severity: CRITICAL > MAJOR > MINOR > INFO

## Integration with Claude Code

To install:

```bash
# Clone to your Claude Code skills directory
git clone https://github.com/[your-username]/paper-audit.git ~/.claude/skills/paper-audit
```

Or copy `SKILL.md` into your project's `.claude/skills/` directory.

## Related Skills (Built-in)

| Skill | Use Case |
|-------|----------|
| `academic-paper` | Writing paper from scratch |
| `deep-research` | Literature review |
| `citation-validator` | Reference format checking |

## License

MIT

---

<h2 id="中文介绍">中文介绍</h2>

一个面向含代码实现的量化研究论文的审计工具。核心思路：建立一个 **审计文件** 作为所有数据的单一来源，然后运行 **论文 → 代码 → 数据 → 论文** 的一致性循环。

## 解决什么问题

写量化学术论文时，常见的问题：
- 论文里的数字和代码跑出来的对不上
- 论文写的公式和代码实现的不一致
- 图片缺失、描述和实际内容不匹配
- 修了代码后没同步更新论文

这个 skill 在投稿前系统性地检查这类问题。

## 什么时候用

你已经有了：
- 完整的论文初稿（含公式、数值结果、图表）
- 可运行的代码（能产出 Excel / CSV / JSON 等数据文件）
- 需要验证论文里每个数字和代码输出是否一致

## 审计项（共9项）

| # | 审计项 | 说明 |
|---|--------|------|
| 1 | **公式-代码一致性** | 每个公式在代码中找到对应实现 |
| 2 | **数值准确性** | 论文中每个数字追溯到审计Excel或引用文献；无法追溯的标记为CRITICAL |
| 3 | **图表完整性** | 文件存在、引用正确、描述匹配、无断链 |
| 4 | **可重复性** | 代码跑两次，输出完全一致才通过 |
| 5 | **LaTeX修复** | 修复Pandoc转换过程中的控制字符损坏 |
| 6 | **统计补强** | N < 30时补充Bootstrap/Fisher/Bonferroni |
| 7 | **参考文献验证** | 逐条DOI验证，web search确认 |
| 8 | **期刊格式** | 摘要字数、关键词、Highlights、声明完整 |
| 9 | **文档导出** | 转换为格式化的Word/PDF |

## 使用方法

### 配置

调用skill后，告诉我以下信息：

```
1. 论文文件路径 (.md 或 .tex)
2. 代码目录
3. 代码输出的数据文件 (.xlsx / .csv / .json)
4. 审计范围：全部，或指定项（如 "1,2,3"）
5. 目标期刊名称（用于格式检查）
```

### 执行审计

```
/paper-audit
```

### 修改后复查

```
/paper-audit recheck
```

## 审计报告

审计完成后生成结构化报告，每项标记为 pass / fail，问题按严重度分级：

- **CRITICAL** — 必须修复
- **MAJOR** — 强烈建议修复
- **MINOR** — 建议修复
- **INFO** — 仅供参考

## 安装

```bash
git clone https://github.com/[你的用户名]/paper-audit.git ~/.claude/skills/paper-audit
```

或者把 `SKILL.md` 复制到项目的 `.claude/skills/` 目录下。

## 许可证

MIT
