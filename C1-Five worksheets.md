

| \# | Question answered | Chart type | Columns shelf | Rows shelf | Marks (colour) | Filters | Values the view shows |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 1 | Are we meeting the 90% target overall? | Big number (text) with a reference line | none (single mark) | SLA Compliance | Text: SLA Compliance; colour red if below 0.90, else green | status \= delivered; City (all worksheets) | 84.26% against the 90% target, on 19,772 delivered orders (gap of 5.74 points) |
| 2 | Is compliance getting better or worse week by week? | Line chart with markers | Week (discrete, 1 to 4\) | SLA Compliance | Single line, plus a constant reference line at 0.90 | status \= delivered; City | W1 86.51%, W2 85.52%, W3 83.73%, W4 81.26% |
| 3 | Which part of the day is missing the promise? | Bar chart | Day-part (ordered Morning, Midday, Afternoon, Evening, Night) | SLA Compliance | Red if below 0.90, else green | status \= delivered; City | Morning 92.19%, Midday 92.62%, Afternoon 92.83%, **Evening 70.26%**, Night 92.89% |
| 4 | Which dark-store clusters are below target? | Horizontal bar chart | SLA Compliance | Cluster, sorted by excess late orders descending | Calculated field Compliance \>= 0.90: green if true, red if false | status \= delivered; City; Top-N parameter (see C2) | Whitefield 74.46%, Lower Parel 83.43%, Andheri West 83.62%, Powai 83.66%, Bandra 83.72%, Koramangala 88.31%, Indiranagar 88.50%, HSR Layout 88.53%. All 8 are red, so none meets 90%. |
| 5 | Which product categories are weak? | Horizontal bar chart | SLA Compliance | Category, sorted ascending | Red if below 0.90, else green | status \= delivered; City | Fruits & Vegetables 80.07%, Ice Cream & Frozen 83.07%, Personal Care & Household 84.82%, Grocery & Staples 85.56%, Dairy & Bakery 85.95%, Snacks & Beverages 86.06% |

 

