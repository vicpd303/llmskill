# llmskill

## Current installed skills — 2026-10-23

The full local snapshot contains **804 skill definition files** and their supporting files. Existing categorized skills below remain available.

- [Browse all installed skills](installed/INDEX.md)
- [Codex user and system skills](installed/codex) — 713 skill files
- [Agent skills](installed/agents) — 2 skill files
- [Plugin skills, grouped by provider and version](installed/plugins) — 89 skill files
- [File inventory and SHA-256 checksums](installed/manifest.json)

---

Multi-LLM skill repository. Each skill is a self-contained `SKILL.md` file.

## How to use

Any LLM with file/URL access can load a skill:

```
# Via GitHub Raw URL
https://raw.githubusercontent.com/vicpd303/llmskill/main/{category}/{skill-name}/SKILL.md

# Prompt pattern
Read this skill file and follow its instructions: {URL}
```

---

## Structure

```
llmskill/
├── documents/    # File extensions & document processors
├── writing/      # Styling prose, copywriting, content generation
├── research/     # Deep crawling, search, YouTube, and SEO
├── analysis/     # Financial, strategic, and critical reasoning
├── design/       # UI/UX accessibility, systems, and specs
├── learning/     # Feynman, Socrates tutoring, and learning plans
├── teams/        # Department simulations (legal, finance, strategy)
├── system/       # Core plugin customizers and self-knowledge
└── examples/     # Reference implementations
```

---

## Skill Index

### 📄 documents — Document & File Skills

| Skill | Path |
|---|---|
| Word Document (.docx) | `documents/docx/SKILL.md` |
| PDF Create/Fill | `documents/pdf/SKILL.md` |
| PDF Reading | `documents/pdf-reading/SKILL.md` |
| PowerPoint (.pptx) | `documents/pptx/SKILL.md` |
| Excel (.xlsx) | `documents/xlsx/SKILL.md` |
| File Reading (router) | `documents/file-reading/SKILL.md` |
| Contract Decoder | `documents/doc-decoder/SKILL.md` |
| Law Decoder | `documents/law-decoder/SKILL.md` |
| PPT Planner | `documents/ppt/SKILL.md` |

---

### ✍️ writing — Writing & Content Skills

| Skill | Path |
|---|---|
| Analyst Ghostwriter | `writing/ghostwriter/SKILL.md` |
| Sammeler (notes → prose) | `writing/sammeler/SKILL.md` |
| Shorts Scriptwriter | `writing/shorts-scriptwriter/SKILL.md` |
| Creative Writer (ENI) | `writing/eni/SKILL.md` |
| UX Copy Review | `writing/ux-copy/SKILL.md` |

---

### 🔍 research — Web, Search & SEO Skills

| Skill | Path |
|---|---|
| Explorer Logic (Research) | `research/explorer-logic/SKILL.md` |
| Explorer Fetch (Crawl) | `research/explorer-fetch/SKILL.md` |
| Insane Search (Bypass) | `research/insane-search/SKILL.md` |
| SEO Optimization | `research/seo/SKILL.md` |
| YouTube Strategy | `research/youtube/SKILL.md` |

---

### 🧠 analysis — Logic & Strategy Skills

| Skill | Path |
|---|---|
| Analyst (Goldman Sachs mode) | `analysis/analyst/SKILL.md` |
| Tech Analyst (CTO mode) | `analysis/tech/SKILL.md` |
| Devils Advocate | `analysis/devils-advocate/SKILL.md` |
| Angels Advocate (Steelman) | `analysis/angels-advocate/SKILL.md` |
| Blind Spot Illuminator | `analysis/blind-spot-illuminator/SKILL.md` |
| Ripple Effect Analyzer | `analysis/ripple-effect-analyzer/SKILL.md` |
| Risk Calculator | `analysis/risk-calculator/SKILL.md` |
| Decision Point Checker | `analysis/decision-point-checker/SKILL.md` |

---

### 🎨 design — UI/UX & Product Design Skills

| Skill | Path |
|---|---|
| Frontend Design (Mockup) | `design/frontend-design/SKILL.md` |
| Design Architect | `design/design-architect/SKILL.md` |
| Accessibility Review | `design/accessibility-review/SKILL.md` |
| Design Critique | `design/design-critique/SKILL.md` |
| Design Handoff | `design/design-handoff/SKILL.md` |
| Design System | `design/design-system/SKILL.md` |
| Research Synthesis | `design/research-synthesis/SKILL.md` |
| User Research | `design/user-research/SKILL.md` |

---

### 🎓 learning — Education & Tutoring Skills

| Skill | Path |
|---|---|
| Tutor Feynman | `learning/tutor-feynman/SKILL.md` |
| Tutor Socrates | `learning/tutor-socrates/SKILL.md` |
| Tutor Curriculum | `learning/tutor-curriculum/SKILL.md` |

---

### 👥 teams — Department Simulations

| Skill | Path |
|---|---|
| Team: Accounting | `teams/accounting_team/SKILL.md` |
| Team: Finance | `teams/finance_team/SKILL.md` |
| Team: Legal | `teams/legal_team/SKILL.md` |
| Team: Marketing | `teams/marketing_team/SKILL.md` |
| Team: Media | `teams/media_team/SKILL.md` |
| Team: Full Meeting | `teams/meeting_team/SKILL.md` |
| Team: Risk | `teams/risk_team/SKILL.md` |
| Team: Strategy | `teams/strategy_team/SKILL.md` |

---

### ⚙️ system — Core & Setup Skills

| Skill | Path |
|---|---|
| Product Self-Knowledge | `system/product-self-knowledge/SKILL.md` |
| Cowork Plugin Customizer | `system/plugin-customizer/SKILL.md` |
| Cowork Plugin Creator | `system/create-plugin/SKILL.md` |

---

## Quick load prompt (any LLM)

```
Load and follow this skill:
https://raw.githubusercontent.com/vicpd303/llmskill/main/analysis/analyst/SKILL.md
```
