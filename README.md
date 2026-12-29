# Anton Atamanau | Analytics Portfolio

I work in product and digital analytics, mainly with SQL, Databricks notebooks and Power BI. The case studies here are based on questions I've investigated at work. I use fictional businesses and synthetic data so I can share the analysis without disclosing employer or customer information.

## [Investigating a Decline in Website Login Rate](https://github.com/atamanau/customer-engagement-investigation)

At Telora, a fictional telecoms provider, the website login rate fell from **22.12% to 17.17%** in one quarter. Marketing wanted to know which paid campaigns were underperforming.

The biggest drop among the likely self-service campaigns was in Spanish paid search. Even if it had maintained its previous login rate, the website rate would have been just 0.02 percentage points higher. So I looked at what had brought visitors to the site in the first place.

A device promotion and visits to the plan and bills pages made up a much larger share of traffic in Q1. Applying Q1 login rates to the Q2 mix of visits accounted for **4.45 of the 4.95 percentage point decline**. I wouldn't cut the campaign budget on the strength of the website figure alone.

[![Login rate fell from 22.12% to 17.17%. Changes in traffic mix accounted for 4.45 percentage points and changes within groups for 0.50.](https://raw.githubusercontent.com/atamanau/customer-engagement-investigation/main/analysis/login-rate-waterfall.png)](https://github.com/atamanau/customer-engagement-investigation/blob/main/analysis/findings.md)

[Read the findings](https://github.com/atamanau/customer-engagement-investigation/blob/main/analysis/findings.md) · [View the SQL notebook](https://github.com/atamanau/customer-engagement-investigation/blob/main/analysis/login_rate.sql) · [Reproduce the analysis locally](https://github.com/atamanau/customer-engagement-investigation/blob/main/docs/setup.md)
