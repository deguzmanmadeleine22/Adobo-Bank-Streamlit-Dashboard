# Adobo Bank: Customer Spending Dashboard

An interactive Streamlit dashboard built to explore why Adobo Bank's customer spending dropped in 2021. It turns two years of credit card transactions (2020–2021) into filterable metrics and charts, and makes the case for customer segmentation as a way to recover revenue.

## How to use it
- Use the **sidebar** to switch between pages: Overview, Transaction Analysis and Customer Spending Behavior.
- Use the **filters** to focus on a specific year, set of months or urbanisation level (Rural, Suburban, Urban). The KPIs and the first two Transaction Analysis charts update to match.
- Charts that compare 2020 with 2021 always use the full dataset, so they stay the same when filters change.

## How to read it
- Compare **number of transactions** with **average transaction value**. Fewer transactions with a higher average means fewer customers are spending, but the ones who stay are spending more.
- The **urbanisation chart** shows whether the drop came from a particular type of area or happened everywhere.
- The **customer spending charts** focus on individual accounts, which shows how behaviour changed and not just the totals.
