# 2Market: understanding customers to improve marketing

Who are a global supermarket's customers, which advertising channels actually convert them, and which products sell best in each segment?
An analysis of **2,216 customers** of 2Market, a global online and in-store supermarket (course case study), using **Excel**, **SQL (PostgreSQL)** and an interactive **Tableau** dashboard.

📄 **[Read the report (PDF)](report/2Market_Report.pdf)**

![Main dashboard](docs/dashboard_overview.jpg)

## Key findings

- **Only about 1 in 5 customers responds to any ad.** 20.7% responded to at least one campaign, and response rates are almost flat across countries and segments (from 19.8% to 23.7% by marital status). The problem is how customers are reached rather than who they are.
- **Three channels work, one doesn't.** Twitter (164 conversions), bulk email (163) and Instagram (162) are effectively tied; brochures convert only 30 customers.
- **The best social platform depends on the market.** Instagram leads in Australia, South Africa and Spain, Twitter in Canada, Germany and India, and Facebook in the US. Instagram works best for partnered customers and Twitter for single ones.
- **Spend is concentrated.** $1.35M in total, led by alcohol and then meat. Education is the strongest differentiator of both spending and ad response. Almost half of the customers (1,093) are in Spain.

| Conversion detail | Social platform effectiveness by segment |
|---|---|
| ![Conversion detail](docs/dashboard_conversion_detail.jpg) | ![Story: social platforms](docs/story_social_platforms.jpg) |

## Recommendations

1. **Reallocate the ad budget:** cut brochure spend and move it to Twitter, bulk email and Instagram.
2. **Localise the social strategy:** match the platform to the market and to the customer's life stage.
3. **Win back the silent 80%:** test new messaging and offers, since response is low everywhere.
4. **Promote the top categories:** lead promotions with alcohol and meat, which drive spend in every segment.

![Recommendations](docs/recommendations.jpg)

## Approach

| Step | Tool | What I did |
|---|---|---|
| Problem framing | 5 Whys | Traced low sales growth to the lack of an integrated view of customer, spend and advertising data |
| Cleaning and data quality | Excel | Checked accuracy, completeness, consistency, uniqueness and timeliness; handled `#N/A` values with `AGGREGATE`; banded income; pivot tables of age by marital status and income |
| Joining and aggregation | SQL (PostgreSQL) | `FULL OUTER JOIN` on customer ID as a data-quality check (no unmatched records), then `INNER JOIN`; `SUM … GROUP BY` of conversions by country, marital status and channel |
| Dashboard | Tableau | KPI scorecards, age histogram, spend map, channel ranking, parameter-driven breakdowns (country / marital status / education), highlight table of platform × segment, drill-down tables and a Tableau Story |

**Accessibility.** The dashboard uses a colour-blind-friendly blue/orange palette, never relies on colour alone (every chart has numeric labels), and puts key figures on the charts rather than only in tooltips.

**Caveat.** Country comparisons are skewed by group size (Spain about 1,093 customers, Montenegro 3), so per-customer conversion rates would be fairer. Campaign-cost data would be needed to measure revenue per channel.

## Repository contents

```
├── report/2Market_Report.pdf   # technical report
└── docs/                       # dashboard screenshots
```

The customer and advertising data were provided by the course and are not redistributed here, so the Tableau workbook (which embeds the data) is not included.

## About this project

Assignment 1 of the **LSE Data Analytics Certificate** (2026). The tutor's feedback described the dashboard as "highly interactive" and the submission as "excellent".

**Tools:** Excel · SQL (PostgreSQL) · Tableau
