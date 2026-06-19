# llmskill

Multi-LLM skill repository. Each skill is a self-contained `SKILL.md` file.

## How to use

Any LLM with file/URL access can load a skill:

```
# Via GitHub Raw URL
https://raw.githubusercontent.com/YOUR_USERNAME/llmskill/main/{category}/{skill-name}/SKILL.md

# Prompt pattern
Read this skill file and follow its instructions: {URL}
```

---

## Structure

```
llmskill/
├── public/       # Document & file handling skills
├── user/         # Personal productivity & thinking skills
├── plugins/      # Team, design, search plugins
└── examples/     # Reference implementations
```

---

## Skill Index

### 📄 public — Document & File Skills

| Skill | Path |
|---|---|
| Word Document (.docx) | `public/docx/SKILL.md` |
| PDF Create/Fill | `public/pdf/SKILL.md` |
| PDF Reading | `public/pdf-reading/SKILL.md` |
| PowerPoint (.pptx) | `public/pptx/SKILL.md` |
| Excel (.xlsx) | `public/xlsx/SKILL.md` |
| File Reading (router) | `public/file-reading/SKILL.md` |
| Frontend Design | `public/frontend-design/SKILL.md` |
| Product Self-Knowledge | `public/product-self-knowledge/SKILL.md` |

---

### 🧠 user — Thinking & Writing Skills

| Skill | Path |
|---|---|
| Analyst (Goldman Sachs mode) | `user/analyst/SKILL.md` |
| Angels Advocate (Steelman) | `user/angels-advocate/SKILL.md` |
| Blind Spot Illuminator | `user/blind-spot-illuminator/SKILL.md` |
| Decision Point Checker | `user/decision-point-checker/SKILL.md` |
| Design Architect | `user/design-architect/SKILL.md` |
| Devils Advocate | `user/devils-advocate/SKILL.md` |
| Doc Decoder (contracts) | `user/doc-decoder/SKILL.md` |
| ENI | `user/eni/SKILL.md` |
| Explorer Logic (research) | `user/explorer-logic/SKILL.md` |
| Ghostwriter | `user/ghostwriter/SKILL.md` |
| Law Decoder | `user/law-decoder/SKILL.md` |
| PPT Planner | `user/ppt/SKILL.md` |
| Ripple Effect Analyzer | `user/ripple-effect-analyzer/SKILL.md` |
| Risk Calculator | `user/risk-calculator/SKILL.md` |
| Sammeler (notes → prose) | `user/sammeler/SKILL.md` |
| SEO | `user/seo/SKILL.md` |
| Shorts Scriptwriter | `user/shorts-scriptwriter/SKILL.md` |
| Tech Analyst | `user/tech/SKILL.md` |
| Tutor Curriculum (30-day) | `user/tutor-curriculum/SKILL.md` |
| Tutor Feynman | `user/tutor-feynman/SKILL.md` |
| Tutor Socrates | `user/tutor-socrates/SKILL.md` |
| YouTube Strategy | `user/youtube/SKILL.md` |

---

### 🔌 plugins — Team & Specialized Plugins

| Skill | Path |
|---|---|
| Team: Accounting | `plugins/team-pyhi:accounting/SKILL.md` |
| Team: Finance | `plugins/team-pyhi:finance/SKILL.md` |
| Team: Legal | `plugins/team-pyhi:legal/SKILL.md` |
| Team: Marketing | `plugins/team-pyhi:marketing/SKILL.md` |
| Team: Media | `plugins/team-pyhi:media/SKILL.md` |
| Team: Full Meeting | `plugins/team-pyhi:meeting/SKILL.md` |
| Team: Risk | `plugins/team-pyhi:risk/SKILL.md` |
| Team: Strategy | `plugins/team-pyhi:strategy/SKILL.md` |
| Design: Accessibility Review | `plugins/design:accessibility-review/SKILL.md` |
| Design: Critique | `plugins/design:design-critique/SKILL.md` |
| Design: Handoff | `plugins/design:design-handoff/SKILL.md` |
| Design: System | `plugins/design:design-system/SKILL.md` |
| Design: Research Synthesis | `plugins/design:research-synthesis/SKILL.md` |
| Design: User Research | `plugins/design:user-research/SKILL.md` |
| Design: UX Copy | `plugins/design:ux-copy/SKILL.md` |
| Agent Reach (Explorer Fetch) | `plugins/agent-reach:explorer-fetch/SKILL.md` |
| Insane Search | `plugins/insane-search:insane-search/SKILL.md` |
| Cowork Plugin Customizer | `plugins/cowork-plugin-management:cowork-plugin-customizer/SKILL.md` |
| Cowork Plugin Creator | `plugins/cowork-plugin-management:create-cowork-plugin/SKILL.md` |

---

## Quick load prompt (any LLM)

```
Load and follow this skill:
https://raw.githubusercontent.com/YOUR_USERNAME/llmskill/main/user/analyst/SKILL.md
```
