---
title: Customer Segmentation Analysis
permalink: /customer-segmentation.html
---

# Customer Segmentation Analysis

**Business analytics project · Saint Louis University · Spring 2026**

## Business question

How many customer groups best describe the supermarket mall's
membership data, and how could the marketing team use those groups
to tailor its campaigns?

## What I did

1. **Prepared the data.** I one-hot encoded categorical variables and
   excluded Customer ID so the analysis grouped customers by their
   characteristics rather than their identifiers.
2. **Reduced the number of inputs.** I ran principal component analysis
   (PCA) in R on Posit Cloud. I retained the first nine components,
   which together explained approximately 97% of the variance.
3. **Chose the number of clusters.** I compared average silhouette widths
   across candidate cluster counts. Ten clusters scored highest among the
   options tested. I chose seven over five to give the marketing team
   more specific customer profiles, then fitted a K-means model.
4. **Profiled the segments.** I joined the cluster assignments back to the
   original customer records. I used charts to identify prominent
   demographic traits and box plots to compare median age and income.
![PCA variance explained by component](./segmentation-pca-variance.png)

![Average silhouette width by number of clusters](./segmentation-silhouette.png)
## What the data showed

| Segment | Defining traits | Median age | Median annual income |
| --- | --- | ---: | ---: |
| 1 | Skilled employees in mid-sized cities | 34 | 122,870 |
| 2 | Married university graduates with the highest median income | 54 | 135,705 |
| 3 | Men in skilled jobs in big cities | 35 | 131,095 |
| 4 | Married women in skilled jobs in small cities | 30 | 114,430 |
| 5 | Young single men in skilled jobs in mid-sized cities | 27 | 128,639 |
| 6 | Unemployed women in small cities with the lowest median income | 33 | 85,690 |
| 7 | Young single men in small cities | 27 | 105,012 |
![Median age and income across the seven customer segments](./segmentation-median-profiles.png)
Two segments had the same median age of 27 and were both predominantly
single men. They differed in city size and median annual income.
Segment 5 was based in mid-sized cities and had a median income of
128,639, compared with 105,012 for Segment 7 in small cities. An
age-only campaign would have grouped these customers together.

## Marketing recommendation

I would test different offers for Segments 5 and 7. For Segment 5,
I would test convenience-focused messaging tied to mid-sized-city
locations. For Segment 7, I would test a value-focused offer tied
to small-city locations. I would compare each offer with the same
general campaign within its segment and track redemption and
incremental sales before expanding it.

[Back to portfolio](/)
