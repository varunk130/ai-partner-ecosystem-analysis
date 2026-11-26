> [!IMPORTANT]
> **This project has moved.** It is now the `partner-research` skill in [ai-ecosystem-partnerships](https://github.com/varunk130/ai-ecosystem-partnerships), which covers the full partner cycle: research, scoring and tiering, co-sell account mapping, attribution, and a one-page executive report. This repository is archived and read-only.

<div align="center">

<img src="assets/hero.svg" alt="AI Partner Ecosystem Analysis — Scan any company's site, extract customers, metrics, positioning, output 1-slide PPTX" width="100%"/>

# 🔍 AI Partner Ecosystem Analysis

### AI-Powered Company & Partner Research for Claude Code & GitHub Copilot

[![Platform](https://img.shields.io/badge/Claude_Code_%26_Copilot-Ready-green?style=for-the-badge)](#-quickstart)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![How To Use](https://img.shields.io/badge/How_To_Use-Guide-purple?style=for-the-badge)](docs/HOW-TO-USE.md)
[![Output](https://img.shields.io/badge/Output-1--slide_PPTX-orange?style=for-the-badge)](#slide-output-format)

**Created and maintained by [Varun Kulkarni](https://github.com/varunk130)**

Give your AI assistant the ability to research any ISV, partner, or competitor in depth — scanning its public website to produce a structured customer list, company profile, and an executive-ready 1-slide PowerPoint summary.

</div>

---

## Table of Contents

- [How It Works](#-how-it-works)
- [Quickstart](#-quickstart)
- [What It Does](#what-it-does)
- [How to Use](#how-to-use)
- [SCOUT Framework](#scout-framework)
- [Use Cases](#use-cases)
- [What the Skill Extracts](#what-the-skill-extracts)
- [Slide Output Format](#slide-output-format)
- [Tips for Best Results](#tips-for-best-results)
- [Requirements](#requirements)
- [Related Work](#related-work)
- [License](#license)

---

## 🔭 How It Works

```mermaid
flowchart LR
    A["🧑‍💼 You say:<br/><i>Run company-intel<br/>on Tavily</i>"] --> B["🌐 SCOUT scan<br/>tavily.com"]
    B --> C1["🏢 Customers<br/>logo bars · case studies"]
    B --> C2["📊 Metrics<br/>user counts · ARR · growth"]
    B --> C3["💬 Testimonials<br/>quote · person · role"]
    B --> C4["🎯 Positioning<br/>tagline · value prop · ICP"]
    C1 --> D["🧠 Pattern analysis<br/>by size · industry · segment"]
    C2 --> D
    C3 --> D
    C4 --> D
    D --> E["📑 1-slide PPTX<br/>exec-ready briefing"]

    classDef step fill:#1a73e8,color:#fff,stroke:#1558b0,stroke-width:2px,rx:6,ry:6
    classDef io fill:#f8f9fa,color:#202124,stroke:#dadce0,stroke-width:1px,rx:6,ry:6
    classDef output fill:#e6f4ea,color:#0d652d,stroke:#0d652d,stroke-width:2px,rx:6,ry:6
    class B,D step
    class C1,C2,C3,C4 io
    class A,E output
```

---

## ⚡ Quickstart

```bash
# 1. Clone the repo
git clone https://github.com/varunk130/ai-partner-ecosystem-analysis.git

# 2. Install the company-intel skill (Claude Code)
cp -r ai-partner-ecosystem-analysis/skills/company-intel ~/.claude/skills/

# 3. In Claude Code, ask:
#      "Run company-intel on Tavily"
#      "Research https://www.clay.com"
#      "Who are Notion's enterprise customers?"
```

For **GitHub Copilot**: copy `skills/company-intel` into `.github/skills/` in your repo and invoke via natural language.

---

## What It Does

AI Partner Ecosystem Analysis is a Claude Code / GitHub Copilot skill that turns a company name or URL into actionable intelligence. Point it at any company's website and it will:

- **Find its customers** by scanning logo bars, case studies, and testimonials
- **Extract key metrics** like user counts, revenue claims, and growth stats
- **Capture testimonial quotes** with the person's name, title, and company
- **Summarize its positioning** including tagline, value prop, and differentiators
- **Analyze customer patterns** by size, industry, and segment
- **Generate a polished 1-slide PPTX** ready for exec review or internal briefing

---

## How to Use

Once the skill is installed (see [Quickstart](#-quickstart)), open your AI assistant and provide a company name or URL. That's it — the skill handles everything else.

**Example prompts:**

| What You Say | What Happens |
|-------------|-------------|
| `Run company-intel on Tavily` | Fetches tavily.com, extracts customers, builds a slide |
| `Research https://www.clay.com` | Scans Clay's site for customer logos, case studies, metrics |
| `Company intel on [any ISV name]` | Searches for the company, finds its site, runs the full [SCOUT framework](#scout-framework) |
| `Who are Company X's customers?` | Extracts and categorizes all featured customers |
| `Build me an intel slide on [partner name]` | Full research + 1-slide PPTX output |

### What You Get

The skill produces two deliverables:

| Output | Format | What's In It |
|--------|--------|-------------|
| Research Notes | Markdown (.md) | Customer list, company profile, pattern analysis |
| Intel Slide | PowerPoint (.pptx) | Polished 1-slide summary with customers, metrics, and positioning |

---

## SCOUT Framework

The skill follows a 5-step research process:

```text
  S ──── C ──── O ──── U ──── T
  │      │      │      │      │
  Scan   Capture Outline Uncover Tabulate
  │      │      │      │      │
  Fetch  Extract Build  Analyze Generate
  pages  customers profile patterns slide
```

| Step | What It Does | Output |
|------|-------------|--------|
| **S**can | Fetches homepage, /customers, /about, /pricing pages | Raw web content |
| **C**apture | Extracts customer names, logos, quotes, case studies | Structured customer table |
| **O**utline | Builds company profile: what they do, key metrics, audience | Company summary |
| **U**ncover | Analyzes patterns: customer size, industry, segments | Segmentation insights |
| **T**abulate | Compiles everything into a polished PowerPoint slide | 1-slide PPTX |

---

## Use Cases

### Pre-Meeting Research
> "I have a call with an ISV tomorrow. Run company-intel on their website so I know who their customers are and how they position themselves."

### Competitive Intelligence
> "Research our top 3 competitors and build intel slides for each. I want to see who they're selling to."

### Partner Evaluation
> "We're considering a partnership with Company X. Run company-intel to see their customer base and whether there's overlap with ours."

### Account Planning
> "Research this prospect's website and tell me what metrics they claim, who their customers are, and how they describe their product."

### Portfolio Review
> "Run company-intel on each of our top 10 ISV partners and build a slide for each."

---

## What the Skill Extracts

| Data Point | Where It Looks | Example |
|-----------|---------------|---------|
| Customer logos | Homepage "Trusted by" bars, footer logos | Company A, Company B, Company C |
| Case studies | /customers, /case-studies pages | "Company D increased pipeline by 3x" |
| Testimonial quotes | Homepage, customer pages | "This tool is essential" - Person A, VP Sales |
| Key metrics | Homepage hero, about page | "100M+ users", "10,000+ companies" |
| Positioning | Homepage headline, meta description | "The all-in-one platform for..." |
| Target audience | Messaging, customer types | Enterprise, Mid-Market, Developers |
| Partners/Integrations | Integration pages, footer badges | Listed technology partners |

---

## Slide Output Format

The generated PPTX follows this layout:

```text
+------------------------------------------------------------------+
|  [COMPANY NAME]  Company Intelligence Brief          [Date]       |
|  [Tagline - 1 line]                                              |
+------------------------------------------------------------------+
|                           |                                       |
|   COMPANY OVERVIEW        |   FEATURED CUSTOMERS                  |
|                           |                                       |
|   What They Do:           |   Case Studies:                       |
|   [1-2 sentences]         |     Company A, Company B              |
|                           |   Logo Features:                      |
|   Key Metrics:            |     Company C, D, E, F, G, H          |
|   - Metric 1              |                                       |
|   - Metric 2              |   Notable Quote:                      |
|   - Metric 3              |   "[Quote]" - Person, Title           |
|                           |                                       |
+------------------------------------------------------------------+
|  Segments: [Enterprise] [Mid-Market] [Tech] [Finance]            |
+------------------------------------------------------------------+
```

Uses Microsoft Fluent design: navy header, Segoe UI typography, blue/teal accents.

---

## Tips for Best Results

- **Be specific:** "Run company-intel on https://www.clay.com" works better than "research clay"
- **Combine with other skills:** Pair with [`battle-scanner`](https://github.com/varunk130/ai-gtm-skill-library/tree/master/gtm-skills/battle-scanner) for competitive analysis or [`gtm-exec-plan`](https://github.com/varunk130/ai-gtm-skill-library/tree/master/gtm-skills/gtm-exec-plan) for full GTM planning (both live in the [ai-gtm-skill-library](https://github.com/varunk130/ai-gtm-skill-library) repo)
- **Run on multiple companies:** Research 3-5 competitors in sequence to build a comparative landscape
- **Check multiple pages:** If the first scan misses customers, ask the skill to also check /partners or /integrations pages

---

## Requirements

| Requirement | Details |
|-------------|---------|
| AI Assistant | Claude Code or GitHub Copilot |
| Python 3.9+ | Only required when generating the PPTX summary |
| python-pptx | `pip install python-pptx` (required alongside Python for PPTX output) |

---

## Related Work

Part of a portfolio of AI agent and skill libraries for product, GTM, and decision-making teams.

**Discovery & research**

- [ai-customer-discovery-skills](https://github.com/varunk130/ai-customer-discovery-skills) - Turn raw customer signal into validated product opportunities (5 of 12 shipped)
- [jtbd-extractor](https://github.com/varunk130/ai-customer-discovery-skills/tree/main/skills/jtbd-extractor) - Extract Jobs-to-be-Done statements from research, with opportunity scoring

**Strategy & decisions**

- [claude-code-skills](https://github.com/varunk130/claude-code-skills) - 42 production-grade skills across AI UX, AI marketing, finance, product, strategy, and game theory
- [AI-Builder-Decision-Analyst](https://github.com/varunk130/AI-Builder-Decision-Analyst) - 11 skills that catch bad bets before you ship across DECIDE / BUILD / COMMUNICATE / LEARN

**Go-to-market**

- [ai-gtm-skill-library](https://github.com/varunk130/ai-gtm-skill-library) - 37 opinionated GTM skills across the full discover -> renew lifecycle
- [ai-strategic-partnerships-skills](https://github.com/varunk130/ai-strategic-partnerships-skills) - 12 skills for partnership strategy, deal design, negotiation, and agentic trust terms
- [ai-marketing-claude-skills](https://github.com/varunk130/ai-marketing-claude-skills) - 13 marketing-ops skills with scoring algorithms and statistical frameworks
- [ai-marketing-os](https://github.com/varunk130/ai-marketing-os) - Run a marketing org as an orchestrated AI team: 9 agents, 12 expert skills, end-to-end missions that ship real artifacts

**UX & design**

- [ai-ux-skill-library](https://github.com/varunk130/ai-ux-skill-library) - 13 frameworks for designing UX for AI products, agents, and AI-powered experiences

**Multi-agent demos**

- [ai-pm-agents-suite](https://github.com/varunk130/ai-pm-agents-suite) - 6-agent pipeline plus 3 standalone PM agents (decision engine, financial analyst, stakeholder translator) that turn customer feedback into strategy, PRDs, and comms
- [ai-legal-agents-skills-os](https://github.com/varunk130/ai-legal-agents-skills-os) - Agentic operating system for legal work: one master agent, nine specialist skills, MCP + MCP Apps
- [ai-growth-os](https://github.com/varunk130/ai-growth-os) - Compound: a multi-agent growth experiment engine that runs the find -> design -> ship -> learn loop end-to-end, offline
- [ai-customer-acquisition](https://github.com/varunk130/ai-customer-acquisition) - Beacon: five agents allocate a budget across channels, build the creative, and reallocate on week-1 results
- [ai-revops](https://github.com/varunk130/ai-revops) - Atlas: nine agents across GTM, Partnerships, and RevOps take a company into a new market with one Vertical Launch Plan

**Evaluation & operations**

- [AI-Eval-Skills](https://github.com/varunk130/AI-Eval-Skills) - 7 skills to plan, generate, run, interpret, and triage AI agent evaluations
- [ai-workflow-playbooks](https://github.com/varunk130/ai-workflow-playbooks) - 21 playbooks + 10 skills + 4 guardians + 5 runbooks across the 7-stage delivery pipeline

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Built by Varun Kulkarni**

*Can be used in Claude Code, OpenAI Codex, or GitHub Copilot*

</div>
