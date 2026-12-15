---
name: readme-audit
description: Use when the user asks to review, audit, or check a README.md file for completeness. Load this skill before analyzing any README file.
---

# README Completeness Audit

**CRITICAL INSTRUCTION: DO NOT USE THE WRITE TOOL. DO NOT CREATE FILES. Print the final answer directly to the terminal as plain text.**

Audit the provided README.md against the following checklist.

## Checklist

1. **Installation**: A section explaining how to install the project.
2. **Usage**: A section with at least one runnable code block.
3. **License**: A section naming the license (MIT, Apache-2.0, etc.).
4. **Contributing**: A section explaining how to contribute.

## Severity Rules

- Missing section → **MISSING**
- Usage exists but no code block → **WEAK**
- Section exists and satisfies the rule → **OK**

## Output Format

Print this table:

| Section | Status | Recommendation |
|---------|--------|----------------|
| Installation | OK/MISSING/WEAK | ... |
| Usage | OK/MISSING/WEAK | ... |
| License | OK/MISSING/WEAK | ... |
| Contributing | OK/MISSING/WEAK | ... |

Then: "X of 4 sections passed."