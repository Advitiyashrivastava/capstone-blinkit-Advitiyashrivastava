# **1\. City filter (all worksheets)**

* Field: City, taken from the merged dark\_stores.csv, so there are no spelling variants.  
* Control: multiple-value dropdown, default "All". Options: Bengaluru, Mumbai.  
* Scope: Apply to Worksheets \> All Using This Data Source, so it covers all five sheets.  
* Make it a context filter. Otherwise the overall late rate in the excess formula stays at the network figure instead of recalculating for the selected city.  
* Effect: Mumbai-only shows 4 clusters, so a Top-N of 5 or more shows all of them. With the City filter set to "All", the figures are the ones shown in C1.

**2. Top-N parameter**

| Property | Value |
| :---- | :---- |
| Name | Top N Clusters |
| Data type | Integer |
| Current value | 5 |
| Allowable values | Range |
| Minimum / maximum / step | 3 / 8 / 1 |
| Display | Slider shown on the dashboard |

* Excess Late \= SUM(\[Late\]) \- COUNT(\[order\_id\]) \* \[Overall Late Rate\], where Overall Late Rate is { FIXED : SUM(\[Late\]) / COUNT(\[order\_id\]) }. Because City is a context filter, the fixed calculation respects it.  
* Cluster Rank \= RANK\_UNIQUE(SUM(\[Excess Late\]), 'desc'), computed along Cluster. RANK\_UNIQUE avoids ties.  
* Filter on sheet 4: Cluster Rank \<= \[Top N Clusters\], set as a table-calculation filter, so it applies after the ranking.  
* At 5, the cluster chart shows Whitefield (+242.9), Lower Parel (+21.0), Andheri West (+15.7), Powai (+14.7) and Bandra (+13.4).  
* At 8, Koramangala (-100.4), Indiranagar (-101.7) and HSR Layout (-105.7) appear, with negative excess.  
* The parameter only affects sheet 4\. Sheets 1, 2, 3 and 5 ignore it.

 

3\. Annotations

| Type | Worksheet | Anchored to | Exact text | Values it refers to |
| :---- | :---- | :---- | :---- | :---- |
| Mark | 4, cluster | Whitefield bar | Whitefield: 74.46% on time, 633 late of 2,478 orders. About 243 more late orders than the network rate predicts. | Compliance 74.46%; late 633; orders 2,478; excess late \+242.9 |
| Point | 2, week | Week 4 point on the line | Week 4: 81.26%, down 5.25 points from 86.51% in week 1\. Still 8.74 points below target. | Week 1 86.51%; week 4 81.26%; target 90% |
| Area | 3, day-part | Box around the Evening bar | Evening (19:00 to 21:59): 70.26% on time. The other four day-parts sit between 92.19% and 92.89%. | Evening 70.26% (2,197 late of 7,387); others 92.19% to 92.89% |

 

