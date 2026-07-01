# Gaming Market Analysis

Analysis of global video game sales to determine where a publisher should focus its efforts, using Excel pivot tables and a one-page dashboard.

## The question

Which parts of the video game market are growing, and where should a publisher place its bets — with the same genre strategy everywhere, or a different one by region?

## Key findings

- **Action leads globally**, with ~1,751M units sold across all regions.
- **Genre preference varies sharply by market.** Role-Playing games outsell every other genre in **Japan** (352M units) — more than they sell in North America (327M), despite Japan being a much smaller market overall.
- **Shooters are overwhelmingly a North American genre** (583M units in NA vs just 38M in Japan).

In other words, the global best-seller is *not* the regional winner everywhere — the two largest markets pull in opposite directions.

## Recommendation

A publisher should run a **region-specific strategy** — push Shooter titles in North America and RPGs in Japan — rather than marketing a single genre globally. Matching genre to regional taste captures demand that a one-size-fits-all approach would miss.

## Method & tools

- **Tool:** Microsoft Excel (pivot tables, pivot charts, dashboard)
- **Analysis:** aggregated sales by genre, platform, and region; compared North America vs Japan to surface the regional preference gap
- **Output:** a one-page dashboard summarizing the finding and recommendation (`Gaming_sales_Analysis.pdf`)

## Data source

Video Game Sales dataset (16,500+ titles with sales above 100,000 copies), sourced from Kaggle:
https://www.kaggle.com/datasets/gregorut/videogamesales

## Files

- `Gaming_sales_Analysis.pdf` — the one-page dashboard (charts, recommendation, key takeaways)
- `vgsales-analysis.xlsx` — the Excel workbook with pivot tables and charts
