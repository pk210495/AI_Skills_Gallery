---
name: agentic-solutions-architect-pptx
description: >
  Creates polished technical presentations purpose-built for an AI Agentic Solutions Architect — covering agent frameworks, LLM pipelines, multi-agent orchestration, RAG architectures, agentic OS concepts, NLP/ML system design, and enterprise AI deployment. Always use this skill when the user asks to build slides, a deck, or a presentation on any AI agent topic, LLM system architecture, ML engineering project, or technical proposal for a solutions architect audience. Also trigger for "pitch deck", "architecture overview", "technical briefing", "stakeholder presentation", or any presentation where the content involves AI agents, orchestration systems, RAG, vector databases, fine-tuning, reinforcement learning, NLP pipelines, or enterprise ML solutions.
---

# AI Agentic Solutions Architect — Presentation Skill

Builds presentation decks tailored to Prem's professional context as a senior ML/AI engineer and solutions architect specializing in agentic systems, LLM pipelines, NLP, and enterprise AI deployment.

**Before starting**: Also read `/mnt/skills/public/pptx/SKILL.md` for tooling, rendering, QA steps, and design rules. This skill provides the *what and who* — the pptx skill provides the *how*.

---

## Persona & Audience Profile

**Creator persona (Prem):**
- ~9 years ML engineering experience
- Deep expertise: NLP pipelines (NER, classification, OCR), PyTorch/TensorFlow, agentic RL (BERT-based), ServiceNow automation
- Exploring: LLM API parameter tuning, time series forecasting, OpenClaw agent framework, Agentic OS (Linux OS configurable via natural language chat)
- Voice: technically precise, senior-level, business-impact aware

**Typical audiences:**
- Technical peers / ML engineers — want architecture depth
- Product / business stakeholders — want impact and clarity
- Leadership / investors — want ROI, feasibility, differentiation
- Open-source / developer community — want opinionated design choices

Adjust slide depth, jargon density, and framing based on the declared or inferred audience. When in doubt, ask.

---

## Presentation Types

Read [references/presentation-types.md](references/presentation-types.md) for slide-by-slide blueprints for each type.

| Type | Use When |
|------|----------|
| **Architecture Overview** | Explaining a system's components, data flow, and design choices |
| **Technical Proposal** | Pitching a new system, framework, or product to stakeholders |
| **Project Showcase** | Presenting a completed ML project with results and learnings |
| **Concept Explainer** | Teaching an agent pattern, LLM concept, or system design idea |
| **Stakeholder Briefing** | Business-facing summary of AI initiative progress or capabilities |
| **Conference / Demo Talk** | External-facing technical talk or live demo structure |

---

## Content Philosophy

### Lead with the problem, not the solution
Every deck opens with a crisp problem statement before any architecture. Audiences tune in when they understand what's at stake.

### Agent-native framing
Prem's work is inherently agentic. Prefer these framings over generic ML language:

| Generic | Preferred |
|---------|-----------|
| "AI model" | "reasoning agent" or "orchestration layer" |
| "runs inference" | "executes tool calls / takes actions" |
| "retrieval system" | "memory + retrieval pipeline" |
| "fine-tuned model" | "task-specialized agent backbone" |

### Show real stack choices
Reference real frameworks and tools wherever possible — don't use placeholder names. Examples from Prem's context:
- OpenClaw (open-source agentic framework)
- LangChain / LlamaIndex (orchestration)
- BERT / GPT-based classifiers
- PyTorch (model training)
- ServiceNow (enterprise automation target)
- Anthropic API (claude-sonnet-4-20250514 preferred)

### Quantify impact early
If Prem shares metrics (e.g., $7.5M cost savings, % accuracy improvements), put the headline number on slide 2 or in the deck title — not buried in slide 8.

---

## Slide Content Standards

### Required slides for every deck
1. **Title slide** — Project name, one-sentence positioning, Prem's name/role
2. **Problem / Why this matters** — Business or technical pain being solved
3. **(Type-specific core slides)** — See presentation-types.md
4. **Results / Impact** — Metrics, improvements, outcomes (required unless concept-only deck)
5. **Next Steps / Roadmap** — What's next; what decisions are needed

### Optional but high-value slides
- **Tech Stack at a Glance** — Icon grid of tools/frameworks used
- **Architecture Diagram** — Full system diagram with labeled flows
- **Before vs. After** — Comparison of old and new approach
- **Demo / Screenshot** — Real output from the system

### Slide density rules
- Max 5 bullet points per content slide
- Prefer diagrams, callouts, or stat blocks over dense bullets
- One key idea per slide — if you need two sub-points, split the slide

---

## Diagram & Visual Standards

### Architecture diagrams
Build these as `pptxgenjs` shape compositions (boxes, arrows, labels). Don't use placeholder images.

Standard components to render for agentic systems:

```
[User / Trigger] → [Orchestrator / Agent Loop]
                         ↓
          ┌──────────────┴──────────────┐
    [Tool Use Layer]           [Memory / RAG Layer]
    (APIs, code exec,          (vector DB, context
     web search, etc.)          window, episodic)
          └──────────────┬──────────────┘
                         ↓
                   [LLM Backbone]
                         ↓
                   [Action / Output]
```

Use labeled boxes with colored backgrounds. Agent components = dark fill (e.g., `1E2761` navy). External tools/APIs = lighter fill. Data flows = arrows with short text labels.

### Stat callout blocks
For impact numbers, use large-format callout boxes:
- Primary metric: 60–72pt bold, accent color
- Label below: 12pt, muted

### Technology icon rows
For "Tech Stack" slides, use colored circle backgrounds (40pt diameter) with text initials or Unicode symbols inside. Consistent sizing across all icons.

---

## Color Palettes (Curated for AI / Tech)

These are pre-approved palettes that fit Prem's professional context:

| Name | Primary | Secondary | Accent | Mood |
|------|---------|-----------|--------|------|
| **Neural Dark** | `0D1117` (near-black) | `161B22` (dark gray) | `58A6FF` (electric blue) | Modern AI, dev tools |
| **Architect Navy** | `1E2761` (deep navy) | `CADCFC` (ice blue) | `F59E0B` (amber) | Enterprise, trustworthy |
| **Agentic Teal** | `0F4C5C` (deep teal) | `E0F4F1` (mint cream) | `F97316` (orange) | Agent-native, energetic |
| **LLM Gradient** | `4F46E5` (indigo) | `1E1B4B` (dark indigo) | `A78BFA` (lavender) | Research, product |
| **Charcoal Pro** | `1C1C1E` (charcoal) | `2C2C2E` (dark gray) | `30D158` (green) | CLI / OS / developer |

**For Agentic OS decks**: Use "Charcoal Pro" — it mirrors a terminal aesthetic.
**For enterprise/stakeholder decks**: Use "Architect Navy".
**For conference/demo talks**: Use "Agentic Teal" or "LLM Gradient".

---

## Workflow

1. **Clarify** (if not provided): audience, deck type, number of slides, any existing content or metrics
2. **Read** `references/presentation-types.md` to select the blueprint
3. **Draft slide outline** in conversation — confirm with user before building
4. **Build** using `pptxgenjs` (see pptx SKILL.md → pptxgenjs.md)
5. **QA** using pptx skill's visual QA loop (convert to images, inspect, fix)
6. **Deliver** to `/mnt/user-data/outputs/`

---

## Clarifying Questions (use when input is vague)

Ask these before drafting. Keep it to 1–2 most important questions:

- "Who's the audience — technical peers, leadership, or external?"
- "Is this a new concept pitch or a recap of something already built?"
- "Do you have any metrics or results I should feature?"
- "How many slides? (Default: 8–12 for a standard deck)"
- "Any specific tools or frameworks to highlight?"