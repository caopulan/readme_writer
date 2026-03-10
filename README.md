<p align="center">
  <img src="assets/logo.svg" alt="readme-writer" width="120">
</p>

<h1 align="center">readme-writer</h1>

<p align="center">
  A Claude skill that writes production-quality READMEs — distilled from 20 high-star open source repositories.
</p>

<p align="center">
  <a href="#what-it-covers">What It Covers</a> •
  <a href="#installation">Installation</a> •
  <a href="#usage">Usage</a> •
  <a href="#project-types">Project Types</a> •
  <a href="#whats-inside">What's Inside</a>
</p>

---

Most READMEs are written from intuition. This skill was built from evidence — by analyzing what actually makes top open source projects compelling. It covers three project categories: **CLI tools & software**, **AI/ML projects**, and **code frameworks**, each with their own proven patterns.

## What It Covers

- 📐 **Universal structure** shared by all 20 analyzed repos — logo, tagline, badges, demo, install, usage, license
- 🛠️ **Tool-specific patterns** — demo GIFs first, platform installation matrix, integration showcases, honest trade-off sections
- 🤖 **AI/ML-specific patterns** — hardware requirements upfront, model support matrices, Colab fallbacks, tiered access paths
- 🏗️ **Framework-specific patterns** — minimal Hello World, performance benchmarks, design philosophy, social proof
- ✅ **Pre-flight checklist** — 6 questions to verify your README before publishing

## Before / After

**Before** — a typical first README:

```markdown
# MyTool
A tool for searching files.

## Usage
Run myapp [options] to search.
```

**After** — applying this skill:

```markdown
# myapp
> Like grep, but respects your project structure and skips noise automatically.

[![CI](https://github.com/you/myapp/actions/workflows/ci.yml/badge.svg)](...)
[![Version](https://img.shields.io/github/v/release/you/myapp)](...)
[![License](https://img.shields.io/github/license/you/myapp)](...)

<p align="center">
  <img src="doc/demo.gif" alt="demo" width="700">
</p>

## Installation

**macOS / Linux**
```bash
brew install myapp
```
**Windows**
```
winget install myapp
```

## Quick Start

```bash
$ myapp "TODO" ./src
src/main.go:42:  // TODO: handle this error
src/api.go:17:   // TODO: add rate limiting
```
```

## Installation

This is a Claude Skill — a portable prompt bundle that works in Claude Desktop (Cowork mode) or Claude Code.

**Option A — Install from `.skill` file** *(recommended)*

1. Download `readme-writer.skill` from [Releases](https://github.com/your-org/readme-writer/releases)
2. In Claude Desktop, open **Settings → Skills**
3. Click **Install from file** and select the downloaded `.skill` file

**Option B — Copy manually**

```bash
# Clone this repo into your Claude skills directory
git clone https://github.com/your-org/readme-writer ~/.claude/skills/readme-writer
```

**Option C — Claude Code**

```bash
cp -r readme-writer/ ~/.claude/skills/
```

After installing, restart Claude. The skill activates automatically when you ask to write or improve a README.

## Usage

Just describe your project and ask:

```
Write a README for my CLI tool — it's a fast file watcher written in Go
that supports glob patterns and runs shell commands on file change.
```

Or paste an existing README and ask for a review:

```
Here's my current README. What's missing or weak compared to top open source projects?
```

Claude will identify the project type, apply the relevant patterns, and produce (or critique) a full Markdown document.

## Project Types

The skill applies different patterns depending on what you're building:

| Type | Examples Studied | Key Patterns |
|------|-----------------|--------------|
| **Tool / Software** | ripgrep, bat, fzf, GitHub CLI, Caddy, Traefik, Meilisearch | Demo GIF first · Platform install matrix · Integration showcase · Trade-off honesty |
| **AI / ML** | Ollama, llama.cpp, AutoGPT, Stable Diffusion, Transformers, AutoGen, openpilot | Hardware requirements upfront · Model matrix · Colab fallback · Tiered access |
| **Framework** | Express, FastAPI, Gin, NestJS, Laravel, SQLModel | Minimal Hello World · Benchmarks · Philosophy section · Sponsor / social proof |

## What's Inside

```
readme-writer/
├── SKILL.md                  # Core instructions + universal structure
└── references/
    ├── tools.md              # Patterns from 7 tool repos
    ├── ai-ml.md              # Patterns from 7 AI/ML repos
    └── frameworks.md         # Patterns from 6 framework repos
```

Each reference file contains:
- Full section-by-section structure template
- Annotated real-world examples (with which repo uses which pattern)
- Common mistakes to avoid
- Tone and voice guidance

## Design Decisions

**Why three separate reference files?**
A CLI tool and a web framework have fundamentally different README needs. Tool users want a demo GIF and `brew install` in 30 seconds. Framework users want a Hello World and performance benchmarks. Merging these into one template produces mediocre results for both.

**Why not just generate a template?**
Templates optimize for coverage; this skill optimizes for persuasion. Every section exists because it was found in multiple high-star repos and demonstrably helps adoption. Sections not found in the wild were left out.

**Why these 20 repos?**
They represent the upper end of the GitHub star distribution across three distinct categories. The patterns that appear across multiple repos in the same category — regardless of language or organization — are more likely to be genuinely effective than patterns from any single "legendary" README.

## Contributing

Contributions that extend the reference base are most welcome — especially:

- Additional repo analyses (following the format in `references/`)
- A new project type (e.g., mobile apps, browser extensions, data pipelines)
- Improved examples or corrections to existing patterns

Please open an issue to discuss before submitting large changes.

## License

[MIT](LICENSE)
