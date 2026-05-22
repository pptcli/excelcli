# excelcli — AI Excel CLI / XLSX Generator from Natural Language Prompts

> **excelcli** is the dedicated landing page for users searching for an **Excel CLI**, **XLSX generator**, **AI spreadsheet tool**, or **command-line `.xlsx` maker**.
> The actual implementation, releases, and documentation live in **[officecli/officecli](https://github.com/officecli/officecli)** — a single command-line tool that turns natural-language prompts into `XLSX`, workbook-backed `Report`, `PPTX`, `DOCX`, and standalone image files.

[![Go to officecli](https://img.shields.io/badge/source-officecli%2Fofficecli-blue?logo=github)](https://github.com/officecli/officecli)
[![npm](https://img.shields.io/badge/npm-officecli-red?logo=npm)](https://www.npmjs.com/package/officecli)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/ezAHMkdG)
[![Website](https://img.shields.io/badge/site-officecli.io-1f6feb)](https://officecli.io)

---

## 👉 Looking for the Excel CLI? Use [officecli](https://github.com/officecli/officecli)

`excelcli` is a thin pointer repository. **XLSX and Report generation is implemented inside [`officecli`](https://github.com/officecli/officecli)** under the `officecli new xlsx` and `officecli new report` commands.

```bash
npm install -g officecli
officecli new xlsx "Sales Pipeline" \
  --prompt "Create a sales pipeline workbook with stages, owners, deal values, probability, and next action columns."
```

That single command will:

- Plan the workbook structure (sheets, headers, formulas) from your prompt
- Write a real `.xlsx` file to `./output/`
- Optionally return a public preview URL when online publishing is configured
- Power data-grounded `Report` generation when given an existing `.xlsx` source

---

## Why a separate `excelcli` repository?

Many users search GitHub and Google for terms like:

- `excel cli`
- `xlsx cli`
- `xlsx generator command line`
- `ai excel generator`
- `generate xlsx from prompt`
- `text to xlsx`
- `prompt to spreadsheet`
- `nodejs xlsx cli`
- `golang xlsx tool`
- `spreadsheet automation cli`

This repository exists so those searches land directly on the canonical project at **[github.com/officecli/officecli](https://github.com/officecli/officecli)** instead of dead ends.

There is **no separate `excelcli` binary**. Install `officecli` and use the `new xlsx` (or `new report`) subcommand — it is the Excel CLI you are looking for.

---

## Quick Start (uses officecli under the hood)

### 1. Install

```bash
npm install -g officecli
```

Or via Homebrew:

```bash
brew install officecli/homebrew-officecli/officecli
```

> Only use one install channel at a time. See the full guide in [officecli/officecli](https://github.com/officecli/officecli#quick-start).

### 2. Generate an Excel workbook from a prompt

```bash
officecli new xlsx "Sales Pipeline" \
  --prompt "Stages: Discovery, Demo, Proposal, Negotiation, Closed-Won, Closed-Lost. Columns: deal, owner, value, probability, next action."
```

### 3. Generate from a prompt file

```bash
officecli new xlsx "Annual Budget" --prompt-file ./budget.txt
```

### 4. Generate a workbook-backed Report

```bash
officecli new report "Q2 Business Review" \
  --file ./data/q2_metrics.xlsx \
  --prompt "Summarize regional revenue shifts and the board-level decision points."
```

### 5. Higher-quality interactive mode

```bash
officecli new xlsx "Cohort Retention Workbook" --mode best
```

### 6. Custom output directory

```bash
officecli new xlsx "Forecast" --prompt-file ./fc.txt --out ./dist
```

### 7. JSON output for automation

```bash
officecli new xlsx "Forecast" --prompt-file ./fc.txt --json
```

Full command reference: **[officecli/officecli → Command Cheatsheet](https://github.com/officecli/officecli#command-cheatsheet)**.

---

## Feature highlights (provided by officecli)

| Feature | Flag / command |
| --- | --- |
| Natural-language → real `.xlsx` | `officecli new xlsx <title> --prompt "..."` |
| Multi-sheet workbooks | inferred from the prompt |
| Workbook-backed reports | `officecli new report <title> --file <xlsx>` |
| Prompt from file | `--prompt-file path` |
| Higher-quality planner | `--mode best` |
| Custom output dir | `--out ./dist` |
| JSON output (CI / automation) | `--json` |
| Skip online publish | `--no-publish` |
| Persistent TUI | `officecli` (no args) |

---

## Use cases this Excel CLI is built for

- **Sales operations** producing pipeline trackers and forecast workbooks on demand
- **Finance teams** turning narrative briefs into budget / actuals templates
- **Analysts** generating reusable reporting workbooks from a description
- **Product managers** drafting metric scorecards and cohort tables
- **Founders** turning fundraising notes into a financial model skeleton
- **Engineering / data teams** automating weekly `.xlsx` snapshots in CI
- **AI agents / Claude Code plugins** that need to emit `.xlsx` artifacts

For **PPTX** generation, see **[pptcli](https://github.com/pptcli/pptcli)** → also implemented in [officecli](https://github.com/officecli/officecli).
For **DOCX** generation, see **[wordcli](https://github.com/pptcli/wordcli)** → also implemented in [officecli](https://github.com/officecli/officecli).

---

## Claude Code marketplace plugin

`officecli` ships as an official Claude Code marketplace plugin, so agents can generate `.xlsx` files directly from inside Claude Code:

```text
/plugin marketplace add officecli/officecli
/plugin install officecli@officecli
```

Details: [officecli/officecli → Claude Marketplace Install](https://github.com/officecli/officecli#claude-marketplace-install).

---

## FAQ

**Q: Is `excelcli` a separate tool from `officecli`?**
No. `excelcli` is an SEO landing repository. The actual Excel CLI is **[officecli](https://github.com/officecli/officecli)**, invoked as `officecli new xlsx` or `officecli new report`.

**Q: Does it produce real `.xlsx` files or just CSV?**
Real, editable `.xlsx` workbooks that open in Microsoft Excel, Numbers, Google Sheets, and WPS.

**Q: Can it use my existing spreadsheet as input?**
Yes — `officecli new report --file <your.xlsx>` produces a workbook-backed report grounded in your real data.

**Q: Does it need an API key?**
No key is needed for the hosted trial. After the trial, run `officecli login`, then buy hosted credits at [officecli.io/pricing](https://officecli.io/pricing), or switch to your own model endpoint with `officecli config set-runtime external`.

**Q: Does it work in headless / CI environments?**
Yes — `officecli login` prints a URL and short code that works without a local browser, and `new xlsx` supports `--json` output.

---

## Links

- 🏠 Canonical repo: **https://github.com/officecli/officecli**
- 📦 npm: **https://www.npmjs.com/package/officecli**
- 🌐 Website: **https://officecli.io**
- 💬 Discord: **https://discord.gg/ezAHMkdG**
- 🎞 PPTX CLI: **https://github.com/pptcli/pptcli**
- 📝 DOCX CLI: **https://github.com/pptcli/wordcli**

---

## Keywords

`excel cli` · `xlsx cli` · `excelcli` · `ai excel` · `ai xlsx generator` · `text to xlsx` · `prompt to xlsx` · `prompt to spreadsheet` · `generate excel from prompt` · `command line spreadsheet generator` · `xlsx automation` · `excel report cli` · `workbook generator cli` · `claude code xlsx plugin` · `llm spreadsheet generator` · `golang xlsx` · `nodejs xlsx cli` · `data report cli`
