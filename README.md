# Tristen Campayne

**Data Science · Product · Applied AI**

I solve business problems with data, experiments and applied AI, combining technical execution, analytical rigor and product judgment. BSBA in Marketing at UCF, expected December 2026.

**Portfolio and case studies: [tcampayne.github.io](https://tcampayne.github.io/)** · [LinkedIn](https://www.linkedin.com/in/tristen-campayne/)

---

## Selected work

### Promotion Incrementality: a known-effect simulation study
Would a 10% discount for high-value customers pay for itself? I built a SQL and Python experiment analysis on public Instacart orders with simulated prices and a **planted +8% effect**, to test whether the analysis could find the truth. It recovered **+$28.50 per user vs +$27.99 true** (95% CI $23.90–$33.11). The discount cost **$37.79** per user, so I recommended against a blanket rollout. A causal forest found "segments" that cannot exist under a constant effect: a useful lesson in false heterogeneity.

[Case study](https://tcampayne.github.io/projects/promotion-incrementality/) · [Code and tests](https://github.com/tcampayne/targeted-promotion-incrementality-experiment) · [Interactive app](https://targeted-promotion-incrementality-experiment-ltfx4qbfgnsn5ey2x.streamlit.app) (may take ~30 s to wake)

`SQL` `Python` `statsmodels` `EconML` `Streamlit` `pytest`

### AI Application Copilot
A browser copilot for long application forms, designed around one rule: AI may only say what it can ground in confirmed facts. Rules come first and AI last. Short answers are chosen from a list of confirmed facts or abstained; essay numbers are checked against cited records; edits are never overwritten; the person reviews and submits. I own the product requirements, evaluation and test design; most of the code was written with AI coding agents (Claude Code, Codex). The code is private; the case study uses fictional data.

[Case study](https://tcampayne.github.io/projects/application-copilot/)

`Python` `LLM structured output` `Browser extension` `pytest`

### FP&A Profitability Dashboard
A two-view Tableau dashboard for seeing where profit comes from: revenue, margin, R&D and advertising spend compared across companies and industries, fiscal years 2000–2023.

[Case study](https://tcampayne.github.io/projects/fpa-dashboard/) · [Live dashboard](https://public.tableau.com/views/Company_Performance_Dashboard/d1_PerformanceOverview) · [Repository](https://github.com/tcampayne/fpa-profitability-market-trends-dashboard)

`Tableau` `Excel`

---

## Tools I use

**Analysis:** SQL (PostgreSQL), Python (pandas, statsmodels, scikit-learn, EconML)
**Experimentation:** randomized A/B analysis, difference-in-differences, event studies, synthetic control
**BI and apps:** Tableau, Streamlit
**Engineering practice:** pytest, GitHub Actions, AI-assisted development (Claude Code, Codex), disclosed in each project

## Contact

[LinkedIn](https://www.linkedin.com/in/tristen-campayne/) (preferred) · [tcampayne@gmail.com](mailto:tcampayne@gmail.com)
