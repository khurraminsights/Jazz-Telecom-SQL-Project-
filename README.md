# Jazz Telecom · Customer churn and revenue

This SQL study examines revenue per user, churn and plan changes. Separate customers who switched plans from customers who left before evaluating retention.

[Portfolio](https://khurraminsights.github.io/Portfolio-/) · [Project index](https://github.com/khurraminsights/Portfolio-)

## Project files

- [Jazz_Telecom_Customers.sql](./Jazz_Telecom_Customers.sql)
- [ChatGPT Image Jul 25, 2025, 01_08_05 AM.png](./ChatGPT%20Image%20Jul%2025%2C%202025%2C%2001_08_05%20AM.png)
- [Dashboard image.png](./Dashboard%20image.png)
- [Jazz Telecom SQL Data Analytics Portfolio Project.pdf](./Jazz%20Telecom%20SQL%20Data%20Analytics%20Portfolio%20Project.pdf)
- [SCHEMA.PNG](./SCHEMA.PNG)

<img width="1983" height="793" alt="Jazz Telecom Analytics Dashboard" src="https://github.com/user-attachments/assets/70083d78-d155-4d9a-84df-add7f8f3a985" />

<div align="center">


### Customer Intelligence · ARPU · Usage Trends · Churn Signals · Subscription Migration

![SQL Server](https://img.shields.io/badge/SQL_Server-T--SQL-CC2927?style=for-the-badge)
![SQL Analytics](https://img.shields.io/badge/Analytics-12_Business_Questions-F3B61F?style=for-the-badge)
![Telecom](https://img.shields.io/badge/Domain-Telecommunications-E4262F?style=for-the-badge)
![Project](https://img.shields.io/badge/Type-Independent_Case_Study-172554?style=for-the-badge)

**An SQL-based telecom analytics case study translating customer, service-usage and plan-history records into business questions, interpretable findings and practical recommendations.**

[Overview](#executive-summary) · [Dashboard](#analytics-dashboard) · [Business Analysis](#twelve-business-questions) · [SQL Methods](#technical-approach) · [Recommendations](#recommendations--next-steps)

</div>

---

> [!IMPORTANT]
> **Portfolio context:** This is an independent simulation of telecom operations using the Jazz Pakistan brand as a case-study setting. It is not an official Jazz Pakistan analysis, and the data or results should not be interpreted as actual customer, financial or operational information. Findings below describe what the supplied presentation reports; figures not independently reconciled against query outputs are identified as such.

## Executive summary

**Business challenge.** Telecom teams need to understand how customer value changes over time, which services people use, which accounts become inactive and how subscribers move between plans. Data scattered across customer, usage and plan-history records makes these questions harder to answer consistently.

**My approach.** I used **SQL Server / T-SQL** to structure 12 business questions around revenue, usage, inactivity and subscription behavior. The analysis uses aggregations, joins, common table expressions, date logic and window functions to prepare information for reporting.

**What this project demonstrates.**

- **Revenue intelligence:** monthly ARPU, high-value customers and prepaid/postpaid comparisons.
- **Customer behavior:** voice, SMS and data trends by customer segment.
- **Retention signals:** activity gaps and zero-usage months (indicators, not a validated churn prediction model).
- **Plan analytics:** prepaid/postpaid migration and most recent plan assignment.
- **Business communication:** SQL-derived questions, dashboard views and recommendations for further investigation.

## Project snapshot

| Dimension | Scope |
|:--|:--|
| **Role** | Data Analyst — independent portfolio work |
| **Industry scenario** | Telecom customer and subscription operations |
| **Primary technology** | Microsoft SQL Server, T-SQL |
| **Presentation** | 23-slide project walkthrough |
| **Analysis** | 12 business questions |
| **Source areas** | Customer profiles, monthly usage, plan-change history |
| **Output** | SQL analysis, dashboard summary and recommendations |
| **Key methods** | `JOIN`, `GROUP BY`, `SUM`, `AVG`, `COUNT`, CTEs, `ROW_NUMBER`, `NTILE`, `DATEDIFF`, `CASE`, `COALESCE` |

## Analytics dashboard

<img width="1448" height="1086" alt="Jazz Telecom Data Insights Dashboard" src="https://github.com/user-attachments/assets/ce868d31-e14b-42ca-8353-8e77373dfb1c" />

*Dashboard image supplied with the project. It presents ARPU, top customer revenue, gender-based comparisons, reported churn, usage and inactivity. Some chart labels and calculations require validation before the dashboard can be treated as a final, quality-assured report; see [Quality-assurance notes](#quality-assurance-notes).* 

### From business question to analysis

```text
Customer records ──────┐
Usage activity ─────────┼──► SQL Server ──► Validation & joins ──► KPI queries
Plan-change history ───┘                                        │
                                                                ▼
                                        Revenue | Usage | Inactivity | Plan history
                                                                │
                                                                ▼
                                                  Dashboard & recommendations
```

## Twelve business questions

The business questions below follow the attached presentation. Where the presentation makes a qualitative claim, I report it as a **presentation finding**, not as a newly audited fact.

| # | Question | Method / metric | Presentation finding or analytical output |
|:--:|:--|:--|:--|
| 01 | How does monthly ARPU change? | Monthly revenue ÷ defined subscriber base | The presentation describes variation in ARPU across periods. |
| 02 | Who are the highest-revenue customers? | Customer revenue ranking | Revenue concentration is discussed; the exact top-five contribution needs query-output verification. |
| 03 | How does revenue vary by gender or region? | Grouped revenue and customer counts | Segment differences are reported, but rate/volume comparisons require appropriate denominators. |
| 04 | How does churn change over time? | Period-level churn or inactivity logic | The presentation connects inactivity and churn signals; a formal churn definition is needed. |
| 05 | How do call minutes and data usage trend? | Monthly aggregates in separate units | Data consumption is described as growing relative to traditional services. |
| 06 | Which services are most used? | Voice, SMS and data metrics | The presentation identifies stronger data demand; unlike units must not be summed into one usage measure. |
| 07 | How do prepaid and postpaid customers compare? | ARPU by plan type | The presentation reports higher ARPU among postpaid users. |
| 08 | How does churn vary by gender? | Churned users ÷ eligible users in each segment | Presentation claims a difference; the supplied chart does not by itself verify a **rate**. |
| 09 | How many customers changed plan type? | Count distinct customers with plan transitions | The presentation reports prepaid/postpaid movement, without a confirmed count in its summary text. |
| 10 | What is each customer's latest plan? | `ROW_NUMBER()` over plan history | Most recent recorded plan can be selected per customer. |
| 11 | Who had zero usage in a month? | Customer-month calendar + `LEFT JOIN` | Customers without monthly activity can be surfaced for review. |
| 12 | How does monthly data usage vary by plan? | Monthly data volume and per-user averages | The presentation reports differences between prepaid and postpaid usage. |

### Key analytical themes

**Revenue and customer value.** ARPU alone does not identify profitability. It should be paired with subscriber counts, retention and costs before using it to justify changes to pricing or product strategy.

**Customer inactivity.** A period with no logged usage is an operational signal. It does **not** automatically mean the customer formally churned; a defensible churn rate needs an explicit numerator, denominator, eligibility rule and observation window.

**Subscription behavior.** A customer's latest plan is a snapshot. A plan-change history adds the sequence of transitions needed to distinguish one-time upgrades, downgrades and repeated switching.

**Demographic and regional differences.** Report segments with clear denominators and sample sizes. Differences should guide further analysis rather than assumptions about why a group behaves a certain way.

## Technical approach

### 1. Customer, usage and plan-history data

The presentation identifies these three SQL data areas:

| Source / file mentioned | Role in the analysis |
|:--|:--|
| `Jazz_Telecom_Customers` | Customer identifiers and attributes, including subscription information |
| `Usage_Log` | Monthly call, SMS, data activity and revenue analysis |
| `PlanChangeLog` | Historical prepaid/postpaid plan transitions |

*The schema names above are taken from the presentation. The snippets below are illustrative SQL patterns—not copies of a verified schema or executable claims about the repository's exact column names.*

### 2. Handling customers without usage rows

A `LEFT JOIN` retains customer records even when matching activity does not exist. For true **monthly** inactivity, build a customer × reporting-month scaffold before joining usage; otherwise a customer with activity in another month may be misclassified or omitted.

```sql
-- Illustrative pattern; adapt names to the actual schema.
SELECT
    c.CustomerID,
    m.MonthStart,
    COALESCE(u.TotalUsage, 0) AS TotalUsage
FROM Customers AS c
CROSS JOIN ReportingMonths AS m
LEFT JOIN MonthlyUsage AS u
    ON u.CustomerID = c.CustomerID
   AND u.MonthStart = m.MonthStart;
```

### 3. Calculating inactivity using a CTE

```sql
-- @AsOfDate should be a defined reporting cutoff.
WITH LastUsage AS (
    SELECT CustomerID, MAX(UsageDate) AS LastUsageDate
    FROM UsageLog
    GROUP BY CustomerID
)
SELECT
    c.CustomerID,
    l.LastUsageDate,
    DATEDIFF(DAY, l.LastUsageDate, @AsOfDate) AS InactiveDays
FROM Customers AS c
LEFT JOIN LastUsage AS l
    ON l.CustomerID = c.CustomerID;
```

*Customers with no activity history will have `NULL` inactivity days and should receive a separate "never active" or "no recorded activity" classification.*

### 4. Finding the latest plan with a window function

```sql
WITH RankedPlans AS (
    SELECT
        CustomerID,
        PlanType,
        ChangeDate,
        ROW_NUMBER() OVER (
            PARTITION BY CustomerID
            ORDER BY ChangeDate DESC, PlanChangeID DESC
        ) AS RowNum
    FROM PlanChangeLog
)
SELECT CustomerID, PlanType, ChangeDate
FROM RankedPlans
WHERE RowNum = 1;
```

*`PlanChangeID` is an illustrative tie-breaker; replace it with the source system's unique event key where available.*

### 5. Segmentation and ranking

Aggregation and window functions help identify high-revenue customers or form analytical revenue bands. These rankings should be tested against duplicate rows, incomplete periods and negative adjustments before reporting results.

**Concepts practiced:** `SUM()`, `AVG()`, `COUNT()`, `INNER JOIN`, `LEFT JOIN`, CTEs, `ROW_NUMBER()`, `NTILE()`, `CASE`, `COALESCE()` and date functions.

## Findings and interpretation

| Theme | What the presentation reports | What should be verified next |
|:--|:--|:--|
| **ARPU** | Postpaid users have higher ARPU than prepaid users. | Subscriber denominator, selected months and revenue definition. |
| **Customer concentration** | The top five customers contribute nearly 20% of revenue. | Top-five revenue sum ÷ total revenue, with the same reporting period and customer scope. |
| **Usage shift** | Data usage is growing faster than call/SMS usage. | Unit-specific trend series and consistent date granularity. |
| **Customer activity** | Low-usage months and zero-usage accounts may signal churn risk. | Inactivity thresholds, actual cancellations and cohort follow-up. |
| **Plan movement** | A movement from prepaid to postpaid is noted. | Counts of each transition direction and net subscriber movement. |
| **Demographic comparison** | The slides describe male customers as higher-revenue and higher-churn. | Per-segment revenue and churn rates; the dashboard does not establish the claimed churn-rate difference. |

> [!NOTE]
> The dashboard visual and presentation narrative do not fully agree on certain segment-based metrics. The source SQL outputs should be the final authority before publishing precise conclusions or percentages.

## Recommendations & next steps

| Business priority | Recommended action | How to evaluate success |
|:--|:--|:--|
| **Retention signals** | Define inactivity cohorts and review customers with repeated zero-usage periods. | Reactivation rate, true churn rate and follow-up cohort performance. |
| **High-value customers** | Analyze the customer revenue distribution and design retention tests for valuable segments. | Revenue retained and campaign uplift versus control. |
| **Data package fit** | Assess customers with sustained high data consumption. | Adoption, data usage, satisfaction and margin by plan. |
| **Plan migration** | Study prepaid → postpaid and postpaid → prepaid flows separately. | Migration volume, post-change activity and customer retention. |
| **Regional performance** | Compare standardized revenue and usage KPIs across locations. | Segment-adjusted ARPU and service experience. |
| **Dashboard governance** | Reconcile SQL query outputs against every visual. | Consistent KPI definitions and passed chart-level QA checks. |

These are **proposed** improvements, not implemented retention campaigns or verified business impact.

## Challenges and solutions

| Challenge | SQL solution | Why it matters |
|:--|:--|:--|
| Missing usage records | `LEFT JOIN` + `COALESCE()` | Keeps customers with no logged usage visible. |
| Measuring gaps between activities | `LastUsage` CTE + `DATEDIFF()` | Produces a reproducible inactivity measure. |
| Repeated plan changes | `ROW_NUMBER()` by customer and timestamp | Selects the latest recorded plan. |
| Comparing distinct segments | Grouped aggregates and appropriate denominators | Avoids confusing raw counts with rates. |

## Quality-assurance notes

Before presenting this as a final validated analytical dashboard, I would check these items:

1. **Top-five visual:** the chart titled "Top 5 Revenue-Generating Customers" displays six bars in the supplied screenshot. Restrict the visual to five customers or correct its title.
2. **Churn by gender:** a bar chart of counts is not sufficient to establish which gender has a *higher churn rate*. Use `churned / eligible customers` for each group, with consistent reporting rules.
3. **ARPU trend labeling:** review repeated or out-of-sequence month labels and confirm the formula's revenue and subscriber denominator.
4. **Usage charts:** avoid mixing plan types, genders and service categories on a nominally monthly comparison axis. Do not put call minutes and data volume onto one unqualified scale.
5. **The "nearly 20%" claim:** verify the top-five share using customer totals and overall revenue for exactly the same reporting period.
6. **Churn semantics:** differentiate zero usage, inactive subscribers and confirmed cancellations.
7. **Visual evidence:** use actual exported dashboard visuals rather than conceptual graphics containing invented KPI values.

**This section documents a quality-review checklist; it does not imply the underlying SQL scripts have already been independently retested.**

## Next version roadmap

- [ ] Reconcile all 12 business question outputs with saved query results.
- [ ] Correct chart titles, dates, segment denominators and service units.
- [ ] Publish a simple data dictionary and metric definitions.
- [ ] Add an executable SQL query folder and reproducible setup steps.
- [ ] Add a Power BI report or verified dashboard export, if available.
- [ ] Expand customer cohorts and retention analysis using a defined churn label.

## About the analyst

**Khurram Naveed**  
Data Analyst | SQL Server | Excel | Power BI  

[![GitHub](https://img.shields.io/badge/GitHub-khurraminsights-181717?style=flat-square&logo=github)](https://github.com/khurraminsights)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/khurram-naveed-0083851aa/)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:khurramnaveeddddd@gmail.com)

---

<div align="center">

**SQL analysis is most useful when definitions, evidence and business decisions stay connected.**

*Independent learning and portfolio case study — not official Jazz Pakistan reporting.*

</div>
