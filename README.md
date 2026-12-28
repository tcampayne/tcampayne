# Tristen Campayne

**Data Science · Product · Applied AI**

BSBA in Marketing, University of Central Florida · December 2026

**Portfolio and case studies: [tcampayne.github.io](https://tcampayne.github.io/)** · [LinkedIn](https://www.linkedin.com/in/tristen-campayne/)

---

## Selected work

### Promotion Incrementality & Causal Inference
I tested whether a **10% discount** for high-value customers could pay for itself. I built a SQL pipeline for **55,102 Instacart customers**, simulated a randomized experiment in Python and checked the estimate with difference-in-differences. The estimated lift was $28.50 per customer against a simulated 8% effect worth $27.99. After discount costs, modeled net revenue fell **$9.29 per customer**.

[Case study](https://tcampayne.github.io/projects/promotion-incrementality/) · [Code and tests](https://github.com/tcampayne/targeted-promotion-incrementality-experiment) · [Interactive app](https://targeted-promotion-incrementality-experiment-ltfx4qbfgnsn5ey2x.streamlit.app) (may take ~30 s to wake)

`SQL` `Python` `statsmodels` `EconML` `Streamlit` `pytest`

### AI Application Copilot
I designed a browser extension to reduce repetitive work on job applications. I specified how it routes fields through rules, verified answers and structured LLM responses. I used **pytest** to check that the extension preserves user edits and skips unsupported answers. The applicant controls submission. Claude Code and Codex generated most of the code. The demo uses fictional data.

[Case study and demo](https://tcampayne.github.io/projects/application-copilot/)

`Python` `LLM structured output` `Browser extension` `pytest`

### FP&A Profitability Dashboard
I built a two-view Tableau dashboard to compare profitability across industries. I prepared two decades of public-company financials and used regression to compare advertising, R&D and long-term debt. Advertising had the strongest association with sales **(R² = 0.36)** and R&D with profit **(R² = 0.39)**.

[Case study](https://tcampayne.github.io/projects/fpa-dashboard/) · [Live dashboard](https://public.tableau.com/views/Company_Performance_Dashboard/d1_PerformanceOverview) · [Repository](https://github.com/tcampayne/fpa-profitability-market-trends-dashboard)

`Tableau` `Excel`

### LibTech Conjoint & Pricing Analysis
I helped our UCF team design a laptop lending study with **300 responses** overall and **two focus groups of 12**. I used choice-based conjoint analysis in Sawtooth Discover to compare loan terms and pricing. The model estimated a **$37.08 premium per semester** for extending a one-week loan to a full semester. We recommended piloting a semester loan included in tuition.

[Case study](https://tcampayne.github.io/projects/libtech-conjoint/) · [Data and analysis code](https://github.com/tcampayne/libtech-conjoint-analysis)

`Focus groups` `Choice-based conjoint` `Sawtooth Discover`

### Costco Capital Budgeting & Launch Strategy
I helped our UCF team assess competitors, price single meals and five-packs, and plan a rollout through Costco’s food courts and warehouses. I rebuilt our seven-year Excel model in Python and verified it against the workbook. At a 20% discount rate, selling 37 instead of 40 multipacks per product per warehouse each week took projected NPV from **+$32.03M to −$4.54M**. I recommended testing demand in a few warehouses before expanding.

[Case study](https://tcampayne.github.io/projects/costco-meal-prep/) · [Model code and tests](https://github.com/tcampayne/costco-meal-prep-capital-budgeting)

`Excel` `Python` `pytest`

### Trader Joe’s Shopper Research
I helped design a UCF survey on the Winter Park Trader Joe’s that drew **153 submissions**. I analyzed the **78 responses** covering both parking questions. A chi-square test found no clear association between typical search time and leaving without shopping. I proposed testing clearer signs and parking assistance on matched weekends.

[Case study](https://tcampayne.github.io/projects/trader-joes/) · [Interactive results](https://tcampayne.github.io/projects/trader-joes/#explore)

`Survey design` `Statistical testing` `Pilot design`

---

## Tools I use

- **Analysis:** SQL (PostgreSQL), Python (pandas, statsmodels, scikit-learn, EconML)
- **Experimentation:** randomized A/B analysis, difference-in-differences, event studies, synthetic control
- **Product research:** focus groups, choice-based conjoint, pricing simulation
- **BI and apps:** Tableau, Streamlit
- **Engineering practice:** pytest, GitHub Actions, AI-assisted development (Claude Code, Codex), disclosed in each project

[How I built my portfolio](https://tcampayne.github.io/how-i-built-this-site/) · WebGL, interactive charts, accessibility and browser testing

## Contact

[LinkedIn](https://www.linkedin.com/in/tristen-campayne/) (preferred) · [tcampayne@gmail.com](mailto:tcampayne@gmail.com)
