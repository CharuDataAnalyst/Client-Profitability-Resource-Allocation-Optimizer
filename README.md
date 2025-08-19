# Client-Profitability-Resource-Allocation-Optimizer
Overview

Every service-based company faces the same tension:
Which clients deserve more time, and which ones drain resources?

This project introduces a decision-support tool that combines financial metrics with resource utilization models to guide client strategy. Instead of relying on gut feeling, leadership can test multiple allocation scenarios and see the profitability impact in real time.

Problem Statement

Some clients look big but contribute very little to profit.

Teams spend more hours than budgeted, leading to hidden losses.

Without a clear view of utilization, companies misallocate talent.

Solution Approach

The solution was built as a two-layer system:

Analytics Layer

Consolidated client/project data (2015–2025) into a structured SQL table

Designed profitability KPIs and utilization benchmarks

Segmented clients into 3 strategy groups: Growth, Strategic, Watchlist

Optimization Layer

Created an Excel Solver model to simulate reallocation of hours

Designed a Power BI dashboard with interactive profitability heatmaps and allocation sliders

Built drill-through reports: Client → Project → Employee

What Makes This Unique

Unlike a traditional dashboard, this system allows scenario planning:

What if 10% of hours move from low-margin clients to top-tier clients?

What if utilization thresholds change from 70% → 80%?

What happens to net profit under these scenarios?

Managers can test, adjust, and see immediate financial outcomes before making a decision.

Results

Identified that 20% of clients contributed ~70% of total profit (Pareto trend)

Found that underutilized projects (<60% utilization) consistently produced losses

Reallocating just 10% of hours improved projected profitability by 15%

Tech Stack

SQL → Data consolidation & ETL

Excel Solver + VBA → Optimization modeling

Power BI → Visualization, drill-through, scenario controls

Business Impact

This project mirrors how consulting firms evaluate client portfolios and provides a reusable framework for:

Deciding which clients to prioritize

Spotting hidden losses early

Aligning resource planning with profit-first strategy
