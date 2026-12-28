# Tristen Campayne

**Data Science · Product · Applied AI**

BSBA in Marketing, University of Central Florida · December 2026

**Portfolio and case studies: [tcampayne.github.io](https://tcampayne.github.io/)** · [LinkedIn](https://www.linkedin.com/in/tristen-campayne/)

---

## Selected work

### Promotion Incrementality & Causal Inference
Would a **10% discount** generate enough incremental revenue from high-value customers to cover its cost? I used SQL and Python to simulate a randomized test on Instacart orders from **55,102 customers**. The analysis recovered the planted 8% effect closely ($28.50 per customer vs. $27.99 expected). After discount costs, modeled net revenue fell **$9.29 per customer**.

[Case study](https://tcampayne.github.io/projects/promotion-incrementality/) · [Code and tests](https://github.com/tcampayne/targeted-promotion-incrementality-experiment) · [Interactive app](https://targeted-promotion-incrementality-experiment-ltfx4qbfgnsn5ey2x.streamlit.app) (may take ~30 s to wake)

`SQL` `Python` `statsmodels` `EconML` `Streamlit` `pytest`

### AI Application Copilot
I designed a browser extension to cut repetitive work on job applications without inventing qualifications. I defined when to use rules, call an LLM or ask the applicant for input, then tested how it handled missing evidence and user edits. The applicant reviews and submits each form. Claude Code and Codex generated most of the code. The demo uses fictional data.

[Case study and demo](https://tcampayne.github.io/projects/application-copilot/)

`Python` `LLM structured output` `Browser extension` `pytest`

### FP&A Profitability Dashboard
Which measures track sales and profit most closely across public companies? I built a two-view Tableau dashboard and compared advertising, R&D and long-term debt across two decades of financial data. Advertising had the strongest association with sales **(R² = 0.36)** and R&D with profit **(R² = 0.39)**.

[Case study](https://tcampayne.github.io/projects/fpa-dashboard/) · [Live dashboard](https://public.tableau.com/views/Company_Performance_Dashboard/d1_PerformanceOverview) · [Repository](https://github.com/tcampayne/fpa-profitability-market-trends-dashboard)

`Tableau` `Excel`

### LibTech Conjoint & Pricing Analysis
Our UCF team studied how to make laptop loans more useful to students. I helped design the survey and analyzed preferences in Sawtooth Discover. The broader study included **300 responses** and **two focus groups of 12**. The conjoint model estimated a **$37.08 premium per semester** for extending a one-week loan to a full semester. We recommended piloting a semester loan included in tuition.

[Case study](https://tcampayne.github.io/projects/libtech-conjoint/) · [Data and analysis code](https://github.com/tcampayne/libtech-conjoint-analysis)

`Focus groups` `Choice-based conjoint` `Sawtooth Discover`

### Costco Capital Budgeting & Launch Strategy
To assess a proposed Costco meal prep launch, I rebuilt our UCF team’s seven-year Excel cash flow model in Python and tested how demand affected returns. The base case projected **$32.03M in net present value** at a 20% discount rate. Selling about **7% fewer multipacks** would erase that value, so I recommended testing demand in a few warehouses first.

[Case study](https://tcampayne.github.io/projects/costco-meal-prep/) · [Model code and tests](https://github.com/tcampayne/costco-meal-prep-capital-budgeting)

`Excel` `Python` `pytest`

### Trader Joe’s Shopper Research
Were shoppers abandoning trips because they couldn’t find parking? I helped design our UCF team’s survey of Winter Park shoppers and compared search times with reports of leaving without shopping. Parking ease scored **1.9 out of 5**, but the survey couldn’t establish why people left. I proposed testing clearer signs and parking assistance on matched weekends.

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
