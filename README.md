# Awesome-People-Analytics-Workforce-Data

# Top People Analytics & Workforce Data Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Payroll-Grounded Benchmarking, Workforce Intelligence & Self-Hosted Analytics Foundations*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **People Analytics & Workforce Data**. These tools help HR, finance, and business leaders unify payroll, time, talent, and recruiting data into a single source of truth—enabling headcount planning, attrition prediction, compensation benchmarking, and evidence-based workforce decisions.

**Examples** include ADP DataCloud, Visier, One Model, SplashBI, ChartHop, Crunchr, Workday People Analytics, SAP SuccessFactors People Analytics, Oracle Fusion Analytics, PeopleInsight, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine but fragmented open-source presence**, concentrated in **attrition prediction research prototypes and HRMS foundations** rather than full people analytics platforms. **OrbitHR** is the most complete open-source AI-native HR platform surfaced—with workforce overview, attrition intelligence, and exit analytics—but its attrition model is explicitly a **synthetic-data research prototype** and the project is **all rights reserved**, not open-source licensed . The gap versus SaaS is **payroll-grounded benchmarking, governed data integration, and enterprise scale**—ADP DataCloud draws on anonymized data from **42 million employee records** , while open-source projects analyze single datasets without peer benchmarks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[ADP DataCloud](https://www.adp.com/)**  
  People analytics built on top of ADP payroll, time, and core HR data. **Key differentiator**: benchmarking from anonymized data across **42 million employee records**—compare compensation, turnover, and overtime against similar companies by industry and region . **Enhanced Insights** priced at **$3.00 per employee per month** (100% off first payment) includes unlimited users, HR/pay benchmarks, data explorers, DE&I dashboard, and data mashups . **Limitations**: users report report-building friction and a dated interface compared to newer tools; advanced analytics is a separate module . **Best for**: midmarket US companies (50–1,000 employees) already running payroll on ADP.

- **[Visier](https://www.visier.com/)**  
  People analytics platform with AI-driven modeling, trend analysis, and predictive analytics for workforce planning. Starting price listed at **$1 per user per month** on Capterra . Enterprise deployments typically **$42,000–$180,000 per organization per year** . Positioned as the dominant standalone people analytics platform in 2026 . **Best for**: midsize and enterprise organizations wanting predictive analytics without bundling into an HCM suite.

- **[ChartHop](https://www.charthop.com/)**  
  AI-powered people operations and headcount planning platform. **No public list price**—Vendr buyer-reported median **$28,761/year** (range $11,895–$110,577 across 126 purchases), with implementation fees **$5,000–$25,000+** . **ChartHop Core Platform with Analytics & AI** listed at **$10,000 minimum starting price** scaling by FTE count, including "Ask ChartHop" AI, unlimited dashboards, and 1 SAP instance connection (EUR 8,685/year per employee headcount, minimum 1-year contract) . **Every plan includes**: live org chart, people analytics, Ask ChartHop, 100+ integrations, role-based permissions, map view . **Best for**: HR and Finance teams wanting shared headcount planning on a live organizational model.

- **[Crunchr](https://www.crunchr.com/)**  
  People analytics with **one fee for the full platform** based on workforce size—**unlimited users** at no additional cost, every capability included as standard (no modules), and field-level access governance . Built under European data protection requirements with traceable provenance for every number. **Best for**: European organizations wanting governed, traceable workforce numbers with unlimited user access.

- **[Workday People Analytics](https://www.workday.com/)**  
  Augmented analytics with **organization-level pricing** rather than per-user: **$4,800–$14,000/year** for mid-market, **$14,000–$42,000/year** for enterprise . **Advanced augmented analytics** (predictive attrition, performance, succession) licensed separately at **$24,000–$78,000/year** for enterprise . **Bundle economics**: frequently included at no incremental subscription cost with Workday HCM Enterprise edition; added as a separate line to HCM Standard typically captures 12–22% off list through bundle negotiation . **Best for**: Workday HCM customers wanting embedded analytics without per-user licensing.

- **[SAP SuccessFactors People Analytics](https://www.sap.com/)**  
  People analytics solution in SAP Business Data Cloud unifying HR, skills, and business data. **Joule AI copilot** for self-service metrics and forecasts. **Story Reporting** training listed at MSRP **$920 per student** . **Pricing note**: SAP SuccessFactors starts at **$18/mo per user** per third-party comparison . **Best for**: SAP SuccessFactors customers wanting AI-powered people insights across the SAP ecosystem.

- **[Oracle Fusion Analytics (HCM Analytics)](https://www.oracle.com/)**  
  Packaged analytics application with prebuilt data pipelines and ready-made dashboards. **Licensed per Hosted Named User per month** in user-count tiers. **List pricing $90–$175 per user/month** before discount; **negotiated enterprise rates commonly $35–$80/user/month** for committed multi-year volume . **HCM Analytics**: list **$110–$150/user/month**, typical negotiated **$45–$75** . **Critical cost lever**: the metric counts **authorized users, not concurrent users**—if you provision 800 employees, you owe for 800 even if only 120 log in. Right-sizing user tiers before signature routinely cuts licensing **30–50%** against Oracle's opening proposal . **Hidden costs**: custom data and ad-hoc querying consume extra OCI credits billed separately . **Best for**: Oracle Fusion Cloud HCM customers wanting packaged analytics with prebuilt HCM content.

- **[One Model](https://www.onemodel.co/)**  
  People Data Cloud with **three plans**: Essentials, Data Mesh, and Enterprise—**custom pricing, no free plan** . **Essentials** includes pre-built insight packs, limited IDE, standard API integrations, Data Stories, and Embedded Insights; **One AI Assistant is an add-on**. **Data Mesh** adds configurable API integrations and data augmentation but **no Data Stories or Embedded Insights**. **Enterprise** includes **One AI predictive modeling, One AI Assistant, and MCP Server** . **Hidden costs**: add-on costs for One AI Assistant and MCP Server on lower tiers; potential overage charges for API call volume . **Best for**: large organizations with complex workforce data needs and budget for a high-end people analytics platform.

- **[SplashBI](https://www.splashbi.com/)**  
  HR reporting and analytics on top of existing HR systems. **Pricing is inconsistent across pages**—one source lists Small-Medium starting at **$9.99/month**, Enterprise custom ; another says **quote-only with three different price bases** (user count, data volume, products/deployment) . **Critical caveat**: online terms do **not** cover the software—use is governed by a separate written agreement (MSA, order form, or evaluation agreement) . **US government order references**: Department of Transportation license renewal **$1,454,413.80** (July 2024); Department of Defense software **$24,768.07** (September 2024)—neither described as People Analytics purchases, treat as scale range only . **Best for**: HR teams wanting reports and AI on top of existing HR systems; settle price basis and MSA before demo.

- **[PeopleInsight (for ADP Workforce Now)](https://www.peopleinsight.com/)**  
  People analytics with **unlimited users** across all editions . **Essentials HR Data (up to 1,000 employees)**: **$12,000/year** or $1,000/month—15 HR dashboards, monthly executive reports, AI-generated insights, limited AI chat. **Essentials HR & TA Data**: **$24,000/year** or $2,000/month—adds 14 TA dashboards. **Enterprise HR Data (up to 500 employees)**: **$18,000/year** or $1,500/month—full suite, custom dashboards, unlimited AI chat, dedicated analyst support. **Enterprise HR & TA Data (up to 500 employees)**: **$36,000/year** or $3,000/month. **Enterprise HR Data (501–1,000 employees)**: **$22,000/year**; **HR + TA (501–1,000)**: **$44,000/year** . **Best for**: ADP Workforce Now customers wanting unlimited-user analytics with dedicated analyst support.

## Open-Source GitHub Projects

- **[OrbitHR](https://github.com/vxhll/OrbitHR-AI-Native-HR-Platform)**  
  AI-native HR platform combining workforce operations, employee self-service, recruitment, people analytics, and responsible AI in one interface . **Modules**: Workforce Overview (headcount, active/exited counts, salary averages), Employee Workspace, Recruitment Operations, **Attrition Intelligence** (synthetic-data event-based logistic-regression research prototype with feature-contribution explanations), Exit Analytics, and HR Assistant chat . **Tech stack**: Python/FastAPI/SQLAlchemy/PostgreSQL backend; Next.js/React frontend; JWT bearer-token auth . **Critical caveats**: **Attrition model is explicitly a synthetic-data research prototype**—"must not be treated as a validated predictor for real employees or used as the sole basis for employment decisions" . **License: All rights reserved**—this is **not open-source licensed** despite being publicly visible on GitHub . **Best for**: teams wanting a working reference architecture for AI-native HR platform structure; **not production-ready and not open-source**.

### Additional Strong Open-Source Options

- **HRMS foundations with analytics** — Frappe HR, Horilla HRMS, and OrangeHRM provide employee data foundations that can feed custom people analytics pipelines, though they do not ship prebuilt analytics dashboards.
- **Attrition prediction repositories** — GitHub topic search surfaces numerous projects focused on employee attrition prediction with SHAP explainability, XGBoost models, and Streamlit dashboards. Quality and maturity vary widely; evaluate maintenance status and documentation before committing.

**Frameworks for building custom systems**: There is **no open-source people analytics platform** matching ADP DataCloud's payroll-grounded benchmarking , Visier's predictive analytics , or ChartHop's live headcount planning . **OrbitHR** provides a reference architecture for AI-native HR platform structure, but its attrition model is a research prototype and the license is all rights reserved . Building a self-hosted people analytics stack would require: HRMS data foundation (Frappe HR/Horilla), custom ETL to a warehouse, and BI dashboards (Metabase/Superset)—none of which provide peer benchmarking or prebuilt workforce metrics.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **No open-source people analytics platform matches commercial depth**: **OrbitHR** is the most complete open-source AI-native HR platform surfaced, but its attrition model is a **synthetic-data research prototype** and the project is **all rights reserved**—not open-source licensed . HRMS foundations (Frappe HR, Horilla, OrangeHRM) provide employee data but not analytics dashboards.
- **ADP DataCloud's benchmarking is its moat**: 42 million anonymized employee records enable peer comparison on compensation, turnover, and overtime . No open-source project has comparable benchmark data.
- **Oracle Fusion Analytics counts authorized users, not concurrent users**: Provisioning 800 employees means paying for 800 even if only 120 log in. Right-sizing user tiers before signature cuts licensing **30–50%** against Oracle's opening proposal . Custom data and ad-hoc querying consume extra OCI credits billed separately .
- **ChartHop pricing is opaque**: No public list price; Vendr buyer-reported median **$28,761/year** with implementation fees **$5,000–$25,000+** . ChartHop Core Platform with Analytics & AI lists **$10,000 minimum** scaling by FTE . Count contractors carefully—the quote form counts them .
- **SplashBI pricing is inconsistent across pages**: One source lists **$9.99/month** starting ; another says **quote-only with three different price bases** . Online terms do not cover the software—a separate written agreement governs use .
- **Workday People Analytics is edition-mapped**: Frequently included at no incremental cost with HCM Enterprise but excluded from HCM Standard. Edition-mapping ambiguity is the **single most consequential contract issue** in this procurement . Advanced augmented analytics (predictive attrition, performance, succession) licensed separately at **$24,000–$78,000/year** for enterprise .

---

**Made for HR analysts, people-ops teams, and developers evaluating people analytics and workforce data infrastructure.**  
Let's be honest about the gap between commercial people analytics platforms and open-source research prototypes.
