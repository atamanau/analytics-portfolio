# Anton Atamanau | Analytics portfolio

I'm a data analyst working in product analytics, digital measurement and business intelligence, mainly with SQL, Databricks notebooks and Power BI. I support five product teams. I define KPIs and tracking requirements with product owners, build the dashboards and semantic models they report from, investigate changes in their metrics and analyse A/B tests. I also guide two analysts and review their findings.

The case studies here are based on questions I've investigated at work. I use fictional businesses and synthetic data so I can share the analysis without disclosing employer or customer information. Each one says what comes from my work and what was built for the portfolio, including where I used AI assistance. The SQL case studies include the query results, so you can check the figures without running anything.

## [Investigating a decline in website login rate](https://github.com/atamanau/customer-engagement-investigation)

At Telora, a fictional telecoms provider, the website login rate fell from **22.12% to 17.17%** in one quarter. Marketing wanted to know which paid campaigns were underperforming.

The biggest drop among the likely self-service campaigns was in Spanish paid search. Even if it had maintained its previous login rate, the website rate would have been just 0.02 percentage points higher. So I looked at what had brought visitors to the site in the first place.

A device promotion and visits to the plan and bills pages made up a much larger share of traffic in Q1. Applying Q1 login rates to the Q2 mix of visits accounted for **4.45 of the 4.95 percentage point decline**. I chose those groups after exploring the data, so I repeated the split with other groupings. Those that separate campaign and landing page gave 4.3 to 4.5 points. I wouldn't cut the campaign budget on the strength of the website figure alone.

[![Login rate fell from 22.12% to 17.17%. Changes in traffic mix accounted for 4.45 percentage points and changes within groups for 0.50.](https://raw.githubusercontent.com/atamanau/customer-engagement-investigation/main/analysis/login-rate-waterfall.png)](https://github.com/atamanau/customer-engagement-investigation/blob/main/analysis/findings.md)

[Read the findings](https://github.com/atamanau/customer-engagement-investigation/blob/main/analysis/findings.md) · [View the SQL notebook](https://github.com/atamanau/customer-engagement-investigation/blob/main/analysis/login_rate.sql) · [See the query results](https://github.com/atamanau/customer-engagement-investigation/blob/main/analysis/results.md) · [Reproduce the analysis locally](https://github.com/atamanau/customer-engagement-investigation/blob/main/docs/setup.md)

## [Account homepage redesign: rollout decision](https://github.com/atamanau/product-redesign-impact)

A motor insurer replaced 15 links on its account homepage with four task cards. In the pilot region, the median time to start a task fell from **32 to 28 seconds**. That figure left out anyone who couldn't find their task.

I compared the pilot with a region that kept the original homepage. Completion was 1.53 percentage points better in the pilot, mostly because it fell in the comparison region. Sampling alone could move that figure between +0.73 and +2.33 points, so I didn't treat it as the effect of the redesign.

On mobile, the pilot gained 22.8 policy document downloads but lost 18.5 claim evidence uploads per 1,000 homepage visits, relative to the comparison region.

In the pilot, about 68% of mobile uploads that started were completed both before and after the release. Fewer visits reached the upload screen in the first place. I'd check whether demand for uploads changed and test moving the claims card higher on mobile before rolling out the redesign.

[![Change in completions per 1,000 homepage visits by device. Policy downloads improved on both devices, while claim uploads fell on mobile relative to the comparison region.](https://raw.githubusercontent.com/atamanau/product-redesign-impact/main/figures/tasks.png)](https://github.com/atamanau/product-redesign-impact/blob/main/docs/findings.md)

[Read the findings](https://github.com/atamanau/product-redesign-impact/blob/main/docs/findings.md) · [View the SQL notebook](https://github.com/atamanau/product-redesign-impact/blob/main/analysis/redesign.sql) · [See the query results](https://github.com/atamanau/product-redesign-impact/blob/main/analysis/results.md) · [Reproduce the analysis locally](https://github.com/atamanau/product-redesign-impact/blob/main/docs/setup.md)

## [A/B test: making Resume lesson the primary action](https://github.com/atamanau/product-experimentation)

An online learning platform replaced three equally prominent links with a large **Resume lesson** button and two smaller links underneath. Over four weeks, 69,279 learners were randomly assigned to one of the two layouts. Each had seven days to finish the lesson they'd started.

With the new layout, **22.94% finished the lesson, compared with 20.05% on the original**. But the share who opened a course file fell from 15.68% to 12.99%. I counted file opens regardless of how learners reached them, not just clicks on the Resources link.

I'd keep the original layout. The 2.69 percentage point drop in resource access exceeded the one-point limit set before the test. I'd try putting Resources alongside the button to see whether learners can still find their files without losing the gain in lesson completion.

The result was easy to call because the effects were large. When I reviewed the plan afterwards, a true gain of 0.75 points, the minimum the rule required, would have passed in only half of tests. I'd size the next test on the decision rule.

[![The new layout increased lesson completion by 2.89 percentage points but reduced resource access by 2.69 points.](https://raw.githubusercontent.com/atamanau/product-experimentation/main/figures/outcomes.png)](https://github.com/atamanau/product-experimentation/blob/main/docs/findings.md)

[Read the findings](https://github.com/atamanau/product-experimentation/blob/main/docs/findings.md) · [View the experiment plan](https://github.com/atamanau/product-experimentation/blob/main/docs/experiment.md) · [View the SQL notebook](https://github.com/atamanau/product-experimentation/blob/main/analysis/experiment.sql) · [See the query results](https://github.com/atamanau/product-experimentation/blob/main/analysis/results.md) · [Reproduce the analysis locally](https://github.com/atamanau/product-experimentation/blob/main/docs/data.md)

## [Travel Extras | Power BI performance dashboard](https://github.com/atamanau/product-performance-dashboard)

A fictional European coach operator sold **11.7% more tickets** in 2025, but revenue from extras grew by only **2.9%**. The three-page Power BI report shows which services passengers could buy, how often they bought them and how much of the checkout journey was visible in the website data.

[![Power BI sales overview for 2025: 56,467 paid tickets, EUR 142,431 in extra revenue and EUR 2.52 per ticket.](https://raw.githubusercontent.com/atamanau/product-performance-dashboard/main/figures/sales-overview.png)](https://github.com/atamanau/product-performance-dashboard)

In Germany and the Netherlands, the share of tickets eligible for a bicycle space fell from 57.75% to 41.27%. Among passengers who could buy one, the purchase rate barely changed, from 8.78% to 8.67%. I'd check capacity by departure before changing the price.

[Read the findings](https://github.com/atamanau/product-performance-dashboard/blob/main/docs/findings.md) · [Explore the DAX measures](https://github.com/atamanau/product-performance-dashboard/blob/main/powerbi/Travel%20Extras.SemanticModel/definition/tables/Metrics.tmdl) · [Open the report locally](https://github.com/atamanau/product-performance-dashboard/blob/main/powerbi/README.md#refresh-locally)

## [Buy again: is the shortcut worth keeping?](https://github.com/atamanau/feature-adoption-analysis)

A fictional office supplies retailer added a **Buy again** card to its business customers' order history. Buyers used it for 19.6% of eligible coffee offers but only 9.4% of toner offers. Toner is reordered less often, though. Among products that were reordered, the card handled 43.5% of coffee orders and 40.5% of toner orders.

I put a value on the orders using fictional prices and margins. A toner reorder is worth almost five times a coffee one, so toner carried **49.4% of the contribution** that went through the card. The card handled EUR 61,714 over the pilot and pays for its upkeep if 4.5% of that was genuinely additional. A test with the pilot's accounts couldn't detect an effect that small, so I'd keep the card as a judgement and trace mobile clicks before paying for a basket fix.

[![Verified Buy again purchases as a share of eligible offers and as a share of paid reorders. Coffee and toner differ much less on the second measure.](https://raw.githubusercontent.com/atamanau/feature-adoption-analysis/main/figures/products.png)](https://github.com/atamanau/feature-adoption-analysis/blob/main/docs/findings.md)

[Read the findings](https://github.com/atamanau/feature-adoption-analysis/blob/main/docs/findings.md) · [View the SQL notebook](https://github.com/atamanau/feature-adoption-analysis/blob/main/analysis/adoption.sql) · [See the query results](https://github.com/atamanau/feature-adoption-analysis/blob/main/analysis/results.md) · [Check the decision sizing](https://github.com/atamanau/feature-adoption-analysis/blob/main/analysis/sizing.py)
