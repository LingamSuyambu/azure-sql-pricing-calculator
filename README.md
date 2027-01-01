# Azure SQL Database Pricing Calculator

**Open it: https://lingamsuyambu.github.io/azure-sql-pricing-calculator/**

One static HTML page that answers two questions about a single Azure SQL database:

- **How many active hours a day does serverless stay cheaper than provisioned General Purpose?**
- **How do 44 regions rank by price for the same setup?**

It compares General Purpose, serverless, Business Critical, Hyperscale and a DTU tier side by side, each with its Dev/Test price, with pay-as-you-go, 1-year and 3-year reservations, Azure Hybrid Benefit and Hyperscale replicas. No ads, no analytics scripts, no sign-up.

## Where the prices come from

The [Azure Retail Prices API](https://learn.microsoft.com/rest/api/cost-management/retail-prices/azure-retail-prices), in US dollars before tax. The page states the date they were read. Prices are stored in the page, not fetched live.

## What it does not cover

Elastic pools, savings plans, backup storage beyond the included amount, zone redundancy, geo-replicas and negotiated discounts. Sizes are standard-series (Gen5). Check the result in the [official Azure pricing calculator](https://azure.microsoft.com/pricing/calculator/) before you commit to a budget.

## Found a wrong price?

Open an issue with the region, tier and the price you see. The page was built with AI assistance. The same calculator is on [SQL & Cloud Lab](https://sqlcloudlab.blogspot.com/p/azure-sql-database-pricing-calculator.html). Not affiliated with Microsoft.

MIT licence.
