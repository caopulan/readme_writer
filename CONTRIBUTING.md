# Contributing to readme-writer

Thanks for your interest in improving this skill. Contributions that extend or sharpen the reference base are especially welcome.

## What to Contribute

**High-value contributions:**
- **New repo analyses** — analyze a high-star repo we haven't covered and add findings to the relevant reference file in the format used by existing entries
- **New project type** — create a new `references/<type>.md` for a category not yet covered (e.g., mobile apps, browser extensions, data pipelines, CLI frameworks)
- **Pattern corrections** — if a pattern in the reference files is inaccurate or outdated, open an issue or PR with evidence

**Lower-priority but welcome:**
- Typo / grammar fixes in any file
- Improved examples or code snippets
- Better tagline / description wording

## How to Add a Repo Analysis

Each reference file follows this structure per repo:

```markdown
### Repo Name

**Category:** TOOL | AI_ML | FRAMEWORK
**Stars (approx):** e.g. 45k
**Language:** e.g. Go

**Structure:**
1. Section one
2. Section two
...

**Notable patterns:**
- Pattern A
- Pattern B

**Opening hook strategy:** (one sentence)

**Unique / effective elements:**
- ...
```

Add the repo analysis to the appropriate `references/` file. Include the repo in the "Based on analysis of:" list at the top.

## Process

1. **Open an issue first** for anything beyond typo fixes — describe the repo or pattern you want to add and why it belongs here
2. Fork and clone the repo
3. Make your changes to the relevant file(s) in `readme-writer/`
4. Re-package the `.skill` file: `cd readme-writer && zip -r ../readme-writer.skill .`
5. Open a PR with a clear description of what you changed and why

## Code of Conduct

Be direct and evidence-based. Patterns should be grounded in what real, high-adoption repos actually do — not personal preference.
