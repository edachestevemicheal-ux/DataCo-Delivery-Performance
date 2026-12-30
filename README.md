# DataCo Delivery Performance

**57% of shipped orders arrived late (36,048 of 62,897).**

![Dashboard](dashboard%20png.png)

## The problem
DataCo is not keeping its delivery promises. Late deliveries can upset customers and cost repeat business.

## What I found
- First and Second Class caused 54% of all late orders.
- First Class is promised in 1 day but takes 2. Every First Class order shipped was late.
- Second Class is promised in 2 days but takes about 4. 80% were late.
- Late rates are similar across markets and months (about 56% to 58%).

## Recommendation
1. Promise what can be delivered now: 2 days for First Class and about 4 for Second Class.
2. Find where the delay happens, then fix it. This would make delivery faster, not just the promise.

## How I did it
- Cleaned the data in Power Query
- Wrote DAX measures for total, late and canceled orders, and late order %
- Built the dashboard in Power BI

## Limitations
- This is a public dataset, not data from a company I worked for.
- Canceled orders are excluded from the late order %.
- The data does not show why the delays happen.
- First Class averages exactly 2 days, which may reflect how the dataset was built.

**Data:** [DataCo Smart Supply Chain](https://data.mendeley.com/datasets/8gx2fvg2k6/5)
