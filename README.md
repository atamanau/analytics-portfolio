# Anton Atamanau | Analytics Portfolio

I work in product and digital analytics, mainly with SQL, Databricks notebooks and Power BI. The case studies here are based on questions I've investigated at work. I use fictional businesses and synthetic data so I can share the analysis without disclosing employer or customer information.

## [Investigating a Decline in Website Login Rate](https://github.com/atamanau/customer-engagement-investigation)

At Telora, a fictional telecoms provider, the website login rate fell from **22.12% to 17.17%** in one quarter. Marketing wanted to know which paid campaigns were underperforming.

The biggest drop among the likely self-service campaigns was in Spanish paid search. Even if it had maintained its previous login rate, the website rate would have been just 0.02 percentage points higher. So I looked at what had brought visitors to the site in the first place.

A device promotion and visits to the plan and bills pages made up a much larger share of traffic in Q1. Applying Q1 login rates to the Q2 mix of visits accounted for **4.45 of the 4.95 percentage point decline**. I wouldn't cut the campaign budget on the strength of the website figure alone.

[![Login rate fell from 22.12% to 17.17%. Changes in traffic mix accounted for 4.45 percentage points and changes within groups for 0.50.](https://raw.githubusercontent.com/atamanau/customer-engagement-investigation/main/analysis/login-rate-waterfall.png)](https://github.com/atamanau/customer-engagement-investigation/blob/main/analysis/findings.md)

[Read the findings](https://github.com/atamanau/customer-engagement-investigation/blob/main/analysis/findings.md) · [View the SQL notebook](https://github.com/atamanau/customer-engagement-investigation/blob/main/analysis/login_rate.sql) · [Reproduce the analysis locally](https://github.com/atamanau/customer-engagement-investigation/blob/main/docs/setup.md)

## [Did the New Homepage Make Self-Service Easier?](https://github.com/atamanau/product-redesign-impact)

A motor insurer replaced 15 links on its account homepage with four task cards. In the pilot region, the median time to start a task fell from **32 to 28 seconds**. That figure left out anyone who couldn't find their task.

I compared the pilot with a region that kept the original homepage. On mobile, the pilot gained 22.8 policy document downloads but lost 18.5 claim evidence uploads per 1,000 homepage visits, relative to the comparison region.

In the pilot, about 68% of mobile uploads that started were completed both before and after the release. Fewer visits reached the upload screen in the first place. I'd check whether demand for uploads changed and test moving the claims card higher on mobile before rolling out the redesign.

[![Change in completions per 1,000 homepage visits by device. Policy downloads improved on both devices, while claim uploads fell on mobile relative to the comparison region.](https://raw.githubusercontent.com/atamanau/product-redesign-impact/main/figures/tasks.png)](https://github.com/atamanau/product-redesign-impact/blob/main/docs/findings.md)

[Read the findings](https://github.com/atamanau/product-redesign-impact/blob/main/docs/findings.md) · [View the SQL notebook](https://github.com/atamanau/product-redesign-impact/blob/main/analysis/redesign.sql) · [Reproduce the analysis locally](https://github.com/atamanau/product-redesign-impact/blob/main/docs/setup.md)

## [Does a More Prominent Resume Button Help Learners Finish a Lesson?](https://github.com/atamanau/product-experimentation)

An online learning platform replaced three equally prominent links with a large **Resume lesson** button and two smaller links underneath. Over four weeks, 69,279 learners were randomly assigned to one of the two layouts. Each had seven days to finish the lesson they'd started.

With the new layout, **22.94% finished the lesson, compared with 20.05% on the original**. But the share who opened a course file fell from 15.68% to 12.99%. I counted file opens regardless of how learners reached them, not just clicks on the Resources link.

I'd keep the original layout. The 2.69 percentage point drop in resource access exceeded the one-point limit set before the test. I'd try putting Resources alongside the button to see whether learners can still find their files without losing the gain in lesson completion.

[![The new layout increased lesson completion by 2.89 percentage points but reduced resource access by 2.69 points.](https://raw.githubusercontent.com/atamanau/product-experimentation/main/figures/outcomes.png)](https://github.com/atamanau/product-experimentation/blob/main/docs/findings.md)

[Read the findings](https://github.com/atamanau/product-experimentation/blob/main/docs/findings.md) · [View the experiment plan](https://github.com/atamanau/product-experimentation/blob/main/docs/experiment.md) · [View the SQL notebook](https://github.com/atamanau/product-experimentation/blob/main/analysis/experiment.sql) · [Reproduce the analysis locally](https://github.com/atamanau/product-experimentation/blob/main/docs/data.md)
