# Tristen Campayne

**Data Science · Product · Applied AI**

I turn complex data into better product and business decisions. My work spans machine learning, causal inference, experimentation and applied AI, with a focus on translating technical insights into measurable business outcomes. BSBA in Marketing from UCF, December 2026.

**Portfolio and case studies: [tcampayne.github.io](https://tcampayne.github.io/)** · [LinkedIn](https://www.linkedin.com/in/tristen-campayne/)

---

## Selected work

### Promotion Incrementality: a known-effect simulation study
Would a 10% discount for high-value customers pay for itself? I built a SQL and Python experiment analysis on public Instacart orders with simulated prices and a **planted +8% effect**, to test whether the analysis could find the truth. It recovered **+$28.50 per user vs +$27.99 true** (95% CI $23.90–$33.11). The discount cost **$37.79** per user, a net revenue impact of **−$9.29** per user after discount costs, so I recommended against a blanket rollout. A causal forest found "segments" that cannot exist under a constant effect: a useful lesson in false heterogeneity.

[Case study](https://tcampayne.github.io/projects/promotion-incrementality/) · [Code and tests](https://github.com/tcampayne/targeted-promotion-incrementality-experiment) · [Interactive app](https://targeted-promotion-incrementality-experiment-ltfx4qbfgnsn5ey2x.streamlit.app) (may take ~30 s to wake)

`SQL` `Python` `statsmodels` `EconML` `Streamlit` `pytest`

### AI Application Copilot
A human-in-the-loop browser assistant for complex application workflows, combining deterministic rules, evidence-grounded LLM responses, structured validation and user-controlled execution. AI answers must be grounded in confirmed facts or it abstains; the person reviews every page and clicks Submit. I independently led the product definition, requirements, safety policies, evaluation framework and regression testing, and implemented it with Claude Code and Codex as AI coding agents, which generated most of the code. The code is private; the case study uses fictional data.

[Case study and demo](https://tcampayne.github.io/projects/application-copilot/)

`Python` `LLM structured output` `Browser extension` `pytest`

### FP&A Profitability Dashboard
Which spending moves with profit? A two-view Tableau dashboard covering two decades of public-company financials. Advertising is the closest match for sales (**R² 36%**), while R&D is the closest match for profit (**39%**). These are associations across companies of very different sizes, not causes.

[Case study](https://tcampayne.github.io/projects/fpa-dashboard/) · [Live dashboard](https://public.tableau.com/views/Company_Performance_Dashboard/d1_PerformanceOverview) · [Repository](https://github.com/tcampayne/fpa-profitability-market-trends-dashboard)

`Tableau` `Excel`

### LibTech Semester Access
How should UCF design a semester laptop loan? Our student team ran two focus groups and a choice-based conjoint study with **84 completed responses**. In the team's simulator, extending the loan from one week to a full semester raised preference from **44.92% to 57.02%**, and the longer loan was worth an estimated **$37.08 per semester**. We recommended a limited pilot with the loan included in tuition. I worked across discovery, survey design, analysis and the recommendation.

[Case study](https://tcampayne.github.io/projects/libtech-conjoint/) · [Data and analysis code](https://github.com/tcampayne/libtech-conjoint-analysis)

`Focus groups` `Choice-based conjoint` `Sawtooth Discover`

### Costco Meal Prep Strategy
An independent UCF team proposal with a seven-year cash flow model. The base case projects **+$32.03M** NPV at a 20% hurdle, but the margin is thin: selling about **7% fewer multipacks** erases the return, while food-court meals have about 27% of room. I would pilot multipack sales first.

[Case study](https://tcampayne.github.io/projects/costco-meal-prep/) · [Model code and tests](https://github.com/tcampayne/costco-meal-prep-capital-budgeting)

`Excel` `Python` `pytest`

---

## Tools I use

- **Analysis:** SQL (PostgreSQL), Python (pandas, statsmodels, scikit-learn, EconML)
- **Experimentation:** randomized A/B analysis, difference-in-differences, event studies, synthetic control
- **Product research:** focus groups, choice-based conjoint, pricing simulation
- **BI and apps:** Tableau, Streamlit
- **Engineering practice:** pytest, GitHub Actions, AI-assisted development (Claude Code, Codex), disclosed in each project

## Contact

[LinkedIn](https://www.linkedin.com/in/tristen-campayne/) (preferred) · [tcampayne@gmail.com](mailto:tcampayne@gmail.com)
