---
name: paper-audit
description: "Academic paper audit tool for quantitative research with code implementations. Upon invocation, asks user to specify paper file, code files, and audit Excel path, then runs a paper → code → data → paper circular verification loop. Features: systematic numerical cross-validation (every paper number traced to audit Excel or cited reference), formula-code consistency check with grep, reproducibility test by running code twice, LaTeX control character binary repair, Bootstrap/Fisher small-sample correction, DOI validation via web search. Target users: researchers who have a complete draft and working code, need to verify all numbers and logic before submission. Triggers: audit paper, pre-submission check, 论文审计, 投稿前检查, formula-code consistency, numerical accuracy verification."
metadata:
  version: "1.1.0"
---

# Paper Audit

A circular verification framework for quantitative research papers with code implementations. It establishes an intermediate audit file as the single source of truth, then runs a **paper → code → data → paper** consistency loop.

## When to Use

You have:
- A complete paper draft with formulas, numerical results, figures
- Working code that produces output data (Excel, CSV, etc.)
- Need to verify every number in the paper matches the code output

## Core Concept: The Audit Loop

```
  ┌──────────┐    read formulas     ┌──────────┐
  │  PAPER   │ ──────────────────→  │  CODE    │
  │  .md     │                      │  .py     │
  └────┬─────┘                      └────┬─────┘
       ↑                                 ↓
       │    compare values               │ run & export
       │                                 ↓
  ┌────┴─────┐                      ┌──────────┐
  │  AUDIT   │ ←── cross-validate ──│  DATA    │
  │  .xlsx   │                      │  output  │
  └──────────┘
```

The audit file (`audit.xlsx`) is the single source of truth. Every number in the paper that is not from a cited reference must be traceable to this file.

## Configuration

Tell me:
1. **Paper file**: path to your manuscript (`.md` or `.tex`)
2. **Code directory**: folder containing your analysis scripts
3. **Data output file**: the output file your code produces (`.xlsx`, `.csv`, or `.json`)
4. **Audit scope**: which items to run (all, or specific items by number)
5. **Output format**: target journal name (for format checks and document export)

I will ask for these before running any audit.

---

## Audit Items

Select which items to run:
- `all` — run everything
- `1,2,3` — run only formula check, numerical check, and figure check
- `2,4` — run only numerical check and reproducibility

After running, if the paper is modified to fix issues, call `/paper-audit recheck` to re-run only the previously-failed items.

### 1. Formula-Code Consistency

For each formula in the paper, locate its implementation in the code using grep.

Check:
- Variable names, coefficients, bounds match between paper and code
- Constraint types (equality/inequality) match
- Parameter values match

Output: formula ID | paper location | code line | status

### 2. Numerical Value Accuracy (Full Cross-Validation)

**Process**: Systematically cross-validate every number in the paper against the audit Excel.

**Step 1 — Extract numbers from the paper**:
Scan the paper text for all numerical values (percentages, means, standard deviations, coordinates, p-values, etc.), excluding formula numbers and reference years.

**Step 2 — Load audit Excel**:
Read all sheets from the audit Excel file using openpyxl. Build a dictionary of all metric names and their values.

```python
import openpyxl
wb = openpyxl.load_workbook('audit.xlsx', data_only=True)
excel_values = {}
for sheet in wb.sheetnames:
    ws = wb[sheet]
    for row in ws.iter_rows(values_only=True):
        if row[0] and row[1] is not None:
            excel_values[str(row[0])] = row[1]
```

**Step 3 — Cross-reference**:
For each numerical value found in the paper:
- Check if it exists in the audit Excel (allow for rounding differences)
- If not found in Excel, check if it comes from a cited reference
- If neither, flag as a potential fabrication

**Step 4 — Check code outputs directly**:
For values not found in the Excel but claimed to come from code (e.g., specific scenario results), trace back to the code to verify the calculation.

**Rule**: Every number in the paper must be traceable to either:
- A specific cell/value in the audit Excel file, or
- A specific cited reference with verifiable source

No fabricated numbers. If a number cannot be traced, flag it as CRITICAL.

### 3. Figure Completeness

- All figure files exist on disk
- Each figure is referenced in the text
- Figure descriptions match actual content
- No broken markdown or HTML tags in figure references

### 4. Code Reproducibility

Run the main analysis script twice and verify outputs are identical. Works with Python, R, MATLAB, or any CLI-executable language.

```bash
# Generic: replace with your actual command
python main.py        # or Rscript main.R, matlab -batch main.m
cp output/data.xlsx output/data_old.xlsx
python main.py
```

Then compare outputs:
- **Excel**: openpyxl, compare every cell across all sheets (difference must be < 1e-10)
- **CSV**: pandas, compare DataFrames row by row
- **JSON**: jsonlib, recursive key-value comparison

### 5. LaTeX Control Character Repair

When converting via Pandoc, LaTeX commands like `\alpha` can be corrupted into control characters (`\x07lpha`).

Fix with binary replacement:

```python
with open('paper.md', 'rb') as f:
    content = f.read()
# Replace corrupted LaTeX commands
content = content.replace(bytes([0x07]) + b'lpha', b'\\alpha')
content = content.replace(bytes([0x08]) + b'eta', b'\\beta')
content = content.replace(bytes([0x0c]) + b'orall', b'\\forall')
content = content.replace(bytes([0x09]) + b'heta', b'\\theta')
with open('paper.md', 'wb') as f:
    f.write(content)
```

### 6. Statistical Enhancement (Small Samples)

When sample size N < 30:
- Bootstrap confidence intervals (B = 1000 resamples)
- Fisher z-transformation confidence intervals
- Bonferroni correction or FDR for multiple comparisons

### 7. Reference Validation

For each reference:
- Search title + first author + year + journal via web search
- Verify DOI is resolvable
- Check journal name format consistency (full name vs abbreviation)
- Flag references that cannot be verified

### 8. Journal Format Check

Check against target journal requirements:
- Abstract word count
- Number of keywords
- Highlights format and count
- Required declarations (competing interests, CRediT, data availability, AI usage)
- Reference count and proportion of recent publications

### 9. Document Export

Convert the paper to a formatted document. I will ask which output format and journal to apply the correct style.

```bash
# Markdown → Word
pandoc paper.md -o paper.docx --from markdown --to docx --wrap=none

# LaTeX → PDF
pdflatex paper.tex
```

---

## Audit Report

After all checks, produce a summary:

| Item | Status | Issues |
|------|--------|--------|
| Formula-Code | pass/fail | count |
| Numerical values | pass/fail | count |
| Figures | pass/fail | count |
| Reproducibility | pass/fail | - |
| References | pass/fail | count |
| Format | pass/fail | count |
| **Overall** | **pass/warn/fail** | **total** |

Flag severity: CRITICAL (must fix) > MAJOR > MINOR > INFO

## Recheck After Fixes

After you fix the flagged issues, run `/paper-audit recheck` to:
- Re-run only the items that previously failed (skipping passed items)
- Compare the new audit Excel with the previous one to confirm only the intended values changed
- Verify no new issues were introduced

This creates a fix → verify → fix → verify loop until all CRITICAL and MAJOR items pass.

## Related Skills

For starting from scratch (not covered by this skill):

| Skill | Source | Use Case |
|-------|--------|----------|
| academic-paper | Built-in | Writing paper from scratch |
| academic-research-deep-research | Built-in | Literature review and research |
| deep-research | Built-in | Multi-source web research |
| citation-validator | Built-in | Reference format checking |
