# Product Roadmap — PrioritizeAI Feature Backlog

Derived automatically from each feature's **Final Priority Score** and **MoSCoW Category** in `AI_Feature_Prioritization_Dataset.xlsx`, then reviewed against Product Manager judgment (technical risk, strategic timing, dependency sequencing).

## Now / Next / Later view

### Now — build this quarter (Must Have)
High customer value, strong business case, manageable risk. Committed to the current sprint cycle.

- **In-App Surveys (NPS/CSAT)** — final score 73.4 — captures satisfaction data needed to validate every other roadmap decision
- **Predictive Analytics / Forecasting** — final score 73.3 — high strategic alignment and revenue potential, acceptable effort

### Next — following quarter (Should Have)
Strong value, but effort, dependencies, or sequencing push these one quarter out. 20 features, top of the list:

- A/B Testing Framework — 59.6
- Biometric Login (Face/Fingerprint) — 57.9
- Advanced Data Encryption (At Rest) — 57.0
- AI Churn Prediction Alerts — 53.5
- Integration Health Monitor — 53.1
- Single Sign-On (SSO) — 52.1
- Custom Workflow Automation Builder — 51.8
- Custom Dashboards — 51.1
- Automated Reports — 49.7
- Advanced Analytics Dashboard — 49.0
- Mobile Push Notifications — 48.0

*Flagged for a technical spike before commitment (high value, high technical risk):* Native Mobile Application (iOS/Android), SLA Management, In-App Search, Custom SSO per Enterprise Domain — each carries a **"Needs Further Research"** Product Manager Decision.

### Later — this year, not this half (Could Have)
61 features. Valuable, but not urgent enough to displace Now/Next work. Highest-scoring examples: Customer Loyalty / Referral Program (47.6), Customer Health Score (47.2), Multi-Currency Support (46.4), AI Meeting Notes Summarizer (45.7), Data Export to BigQuery/Snowflake (45.0). Full list in the dashboard's "Q3 (Later)" column.

### Backlog — not now (Won't Have for now)
18 features that don't clear the value-to-effort bar at this time — not rejected permanently, just not competitive against the rest of the backlog today. Includes Dark Mode (31.5), WhatsApp Integration (30.8), Slack Integration (28.6), Webhook Support (26.5), Offline Mode (18.5). Revisit each quarter as demand signals shift.

## Quarterly view

| Quarter | Focus | Feature count | Theme |
|---|---|---|---|
| **Q1** | Now | 2 | Customer feedback infrastructure + forecasting — the data foundation the rest of the roadmap depends on |
| **Q2** | Next | 20 | Security & trust (SSO, encryption, 2FA groundwork), analytics depth, and workflow automation |
| **Q3** | Later | 61 | Broad platform expansion — integrations, collaboration, localization, marketplace features |
| **Backlog** | Not now | 18 | Niche or low-leverage requests; reassessed every quarter |

## Why each stage is where it is

- **Q1 items** score highest because they combine high AI Demand/Sentiment signal, strong strategic alignment, and comparatively low technical risk — a rare combination.
- **Q2 items** cluster around security, trust, and analytics — features that unblock Enterprise and Mid-Market deals and compound in value once shipped, but need one more quarter of engineering capacity.
- **Q3 items** are legitimate customer value but lower urgency — many are Kano "Performance" features that scale satisfaction gradually rather than solving an acute pain point.
- **Backlog items** typically have either low Strategic Alignment, high Technical Risk relative to their impact, or duplicate the value of a feature already scheduled earlier (e.g. platform-specific integrations before the public API ships).

## How to re-run this roadmap

1. Update any input column in the `Feature Backlog` tab (customer impact, effort, sentiment, etc.)
2. All formulas — RICE Score, AI Priority Score, Final Priority Score, MoSCoW Category, Product Manager Decision, Roadmap Quarter — recalculate automatically
3. Refresh `dashboard.html` with the latest export to see the updated Now/Next/Later board

---
*Roadmap stages are a starting recommendation from the scoring model. Final sequencing is a Product Manager decision that also weighs team capacity, dependencies, and go-to-market timing not captured in this dataset.*
