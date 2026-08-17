# PrioritizeAI — AI-Powered Product Feature Prioritization Framework

An end-to-end Product Management project that scores, ranks, and roadmaps a 101-item SaaS feature backlog using RICE, MoSCoW, the Kano Model, and an AI-assisted priority score — with the Product Manager's judgment as the final decision layer.

**Live artifacts in this repo:** interactive dashboard, scored dataset (Excel, formula-driven), and a documented prioritization methodology.

---

## 1. Project overview

Every SaaS company receives far more feature requests than it can build. This project simulates that exact situation for a fictional B2B SaaS platform and builds a repeatable, data-informed framework to decide **what gets built next, and why.**

It demonstrates the full Product Management workflow:

`Customer need → Business value → Feature priority → Product decision → Roadmap`

It is designed to be practical, not academic — the same structure a Product Manager, Product Owner, or Product Analyst would use in a real backlog-grooming cycle.

## 2. Business problem

The product team receives feature requests from eight different channels — customers, sales, support, engineering, management, product team, user reviews, and competitor research — with no consistent way to compare them. Sales pushes for enterprise deals, support escalates recurring pain points, and the CEO has a strategic vision. Engineering effort is finite. Without a shared framework, prioritization becomes political rather than evidence-based.

## 3. Objective

Build a transparent, defensible feature prioritization system that:
- Scores every request on customer value, business value, effort, and risk
- Uses AI to summarize demand signals and surface a suggested priority — not to make the final call
- Produces a MoSCoW-classified backlog and a quarterly roadmap
- Gives the Product Manager a clear decision log they can defend to any stakeholder

## 4. Product scenario

**Product:** a mid-market B2B SaaS platform (project/workflow management category)
**Customer base:** Enterprise, Mid-Market, SMB, Startup, and Individual/Freemium segments
**Feature request sources:** Customers, Sales Team, Customer Support, Product Team, Engineering Team, Management, User Reviews, Competitor Research

## 5. Dataset

**File:** `AI_Feature_Prioritization_Dataset.xlsx`

101 realistic feature requests across UI/UX, Analytics, Integrations, Collaboration, Security, Mobile, AI/Automation, Billing, Compliance, and more. The workbook has three tabs:

| Tab | Purpose |
|---|---|
| `Feature Backlog` | The full 101-row dataset with all input and calculated fields (Excel table with autofilter) |
| `Executive Summary` | Live KPI roll-up (totals, averages, revenue opportunity, quick wins) |
| `MoSCoW & Kano Breakdown` | Category counts and average priority score per MoSCoW/Kano bucket |

**Columns:** Feature ID, Feature Name, Feature Description, Request Source, Customer Segment, Number of Customer Requests, Customer Impact Score, Business Value Score, Revenue Potential, Strategic Alignment Score, User Pain Severity, Development Effort, Estimated Development Cost, Development Time, Technical Complexity, Technical Risk, Confidence Score, Reach Score, Impact Score, RICE Score, MoSCoW Category, Kano Category, AI Sentiment Score, AI Demand Score, AI Priority Score, Final Priority Score, Product Manager Decision, Roadmap Quarter, Feature Status.

All scoring columns (RICE Score, AI Priority Score, Final Priority Score, MoSCoW Category, Product Manager Decision, Roadmap Quarter) are **live Excel formulas**, not hardcoded values — change any input and the whole backlog recalculates.

## 6. Feature prioritization methodology

### 6.1 RICE framework
`RICE Score = (Reach × Impact × Confidence) ÷ Effort`

- **Reach** — customers/users affected per period
- **Impact** — how much it moves the needle per user (scale used here: 0.25–3)
- **Confidence** — how sure the team is in the Reach/Impact estimates (%)
- **Effort** — person-weeks of development work

A feature with hundreds of requests but very high effort can still score low — RICE penalizes effort directly, which is the point: popularity alone doesn't justify the cost.

### 6.2 MoSCoW framework
Features are bucketed from their **Final Priority Score**:

| Score | Category |
|---|---|
| ≥ 62 | Must Have |
| 48–61 | Should Have |
| 32–47 | Could Have |
| < 32 | Won't Have (Now) |

### 6.3 Kano Model
Every feature is tagged Basic, Performance, Delighter, or Indifferent, based on the type of satisfaction it drives — Basic features (security, compliance, billing) prevent dissatisfaction if missing but don't excite; Performance features (analytics, integrations) scale satisfaction linearly with quality; Delighters (AI features, UX polish) create disproportionate delight; Indifferent features (niche marketplace add-ons) barely move satisfaction either way.

### 6.4 AI-assisted priority score
`AI Priority Score = weighted blend of AI Demand Score, AI Sentiment Score, User Pain Severity, Strategic Alignment, Business Value — minus a Technical Risk penalty, clamped 0–100`

The AI signal is built from customer feedback (reviews, support tickets, surveys, sales notes) to estimate demand and sentiment at scale — something a PM cannot manually read through 101 (or 10,000) requests to do consistently. It is **one input**, not the decision. The **Final Priority Score** blends AI Priority Score (40%), normalized RICE (35%), and Business Value (25%) into a single ranking number, and the **Product Manager Decision** column applies an extra guardrail: even a high-scoring feature gets flagged "Needs Further Research" if its technical risk is high.

**What AI does / doesn't do here:**
| AI does | Product Manager does |
|---|---|
| Summarizes sentiment and demand from raw feedback at scale | Weighs business strategy and market timing |
| Suggests a ranked-order priority score | Owns trade-offs across competing stakeholders |
| Flags outliers (very high pain, very high risk) | Makes the final build/defer/reject call |
| Never sees company strategy, competitive context, or budget reality | Holds accountability for the outcome |

## 7. Feature prioritization matrix

| | Low effort | High effort |
|---|---|---|
| **High impact** | **Quick Wins** — build first | **Strategic Projects** — plan deliberately |
| **Low impact** | **Fill-ins** — do when capacity allows | **Avoid / Postpone** |

Visualized as the Impact vs. Effort bubble chart in the dashboard, bubble size = customer request volume.

## 8. Dashboard

**File:** `dashboard.html` — open directly in any browser, no server required.

- Executive KPI cards (total requests, must-haves, avg RICE, avg final score, revenue opportunity)
- Filters by customer segment, request source, MoSCoW category, and free-text search
- Impact vs. Effort matrix (bubble chart)
- Top-15 RICE ranking, AI score vs. Final score comparison
- Requests-by-source, MoSCoW distribution, and sentiment distribution charts
- Full sortable feature ranking table with MoSCoW/decision pills
- Now / Next / Later / Backlog roadmap board, auto-derived from MoSCoW category

## 9. Product roadmap

| Stage | MoSCoW basis | What it means |
|---|---|---|
| **Now (Q1)** | Must Have | High customer + business value, manageable effort and risk — build immediately |
| **Next (Q2)** | Should Have | Strong value, but effort, sequencing, or dependencies push it one quarter out |
| **Later (Q3)** | Could Have | Valuable but not urgent — revisit once Now/Next capacity frees up |
| **Backlog** | Won't Have (Now) | Low current value-to-effort ratio, or misaligned with strategy — not rejected forever, just not now |

See `Product_Roadmap.md` for the full breakdown and reasoning.

## 10. Key insights

- Most feature demand clusters around **Analytics, Integrations, and AI/Automation** — the categories with the highest average AI Demand Score.
- **Security, Compliance, and Billing** features score as Kano "Basic" — low excitement, but their absence is a dealbreaker for Enterprise deals.
- A meaningful share of high-request-volume features (e.g. broad UI asks) still land in **Could Have / Won't Have (Now)** once effort and strategic alignment are factored in — proof that request volume alone is a poor prioritization signal.
- **Quick wins** (high impact, effort ≤ 8 person-weeks) exist across nearly every module and should be the first pull from the backlog when a sprint has spare capacity.
- Features flagged **"Needs Further Research"** are high-value but high-risk — the right next step is a technical spike, not an immediate build commitment.

## 11. Recommendations

1. Commit the **Must Have** list to the current quarter's roadmap and communicate it to sales and support to reset expectations on the rest of the backlog.
2. Run technical spikes on every "Needs Further Research" feature before the next roadmap review.
3. Re-score the backlog every quarter — RICE and AI Priority Score are only as good as their inputs, and demand signals shift.
4. Treat the AI Priority Score as a **discussion starter** in backlog grooming, not an auto-approval mechanism.

## 12. Technologies / tools used

- **Python** (pandas, openpyxl) — dataset generation and scoring logic
- **Microsoft Excel** — live-formula backlog, KPI summary, and MoSCoW/Kano breakdown
- **HTML / CSS / JavaScript, Chart.js** — interactive dashboard
- **Product frameworks** — RICE, MoSCoW, Kano Model, Impact vs. Effort Matrix

## 13. Future scope

- Replace the simulated AI Sentiment/Demand columns with a real NLP pipeline (e.g. an LLM or fine-tuned classifier) run against actual support tickets and review text.
- Add a Now/Next/Later drag-and-drop editor so PMs can override AI suggestions directly in the dashboard.
- Connect the dataset to a live backlog tool (Jira, Linear, ProductBoard) via API instead of a static export.
- A/B test the shipped "Must Have" features against their projected Customer Impact and Revenue Potential to calibrate future scoring.

## 14. Conclusion

Feature prioritization is where product strategy meets engineering reality. This project shows that AI can meaningfully accelerate the *evidence-gathering* side of that decision — reading feedback at scale, surfacing sentiment, and proposing a ranked order — while the *judgment* side (trade-offs, timing, strategic fit, accountability) stays firmly with the Product Manager. That division of labor, not full automation, is what makes the framework trustworthy enough to actually use.

## 15. Repository structure

```
prioritize-ai-feature-framework/
├── README.md
├── AI_Feature_Prioritization_Dataset.xlsx
├── dashboard.html
├── Product_Roadmap.md
├── docs/
│   ├── methodology.md
│   └── screenshots/
└── LinkedIn_Content.md
```

## 16. Repo details

**Suggested repository name:** `prioritize-ai-feature-framework`
**Description:** AI-assisted feature prioritization framework for a SaaS product backlog — RICE, MoSCoW, Kano Model, and an AI priority score feeding into a Product Manager decision layer and quarterly roadmap.
**Topics/tags:** `product-management` `product-strategy` `rice-framework` `moscow-method` `kano-model` `product-roadmap` `feature-prioritization` `product-analytics` `ai-analytics` `agile` `stakeholder-management`

---

*This is a portfolio/demonstration project built with a realistic but simulated dataset. Scores, feedback, and figures are illustrative and not from a real production system.*
