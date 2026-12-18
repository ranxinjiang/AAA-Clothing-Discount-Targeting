# AAA Clothing Discount Targeting

Should a retailer send a $10 discount to everyone? This Excel analysis of a 5,000-customer discount test for AAA Clothing, a case-study retailer, was built for CIS 9557 Business Analytics at Baruch College (Nov – Dec 2026).

**Full case study:** [ranxinjiang.github.io/project-aaa-clothing.html](https://ranxinjiang.github.io/project-aaa-clothing.html)

## The Question

AAA Clothing sent a $10 offer to a random 2,432 customers and nothing to 2,568 others. The company wanted to know whether to send the offer to all 50,000 customers, to none of them, or only to certain groups. Reaching specific groups meant buying outside customer data for $40,000 a year.

## What I Did

1. **Tested the offer.** Purchase rates for both groups, a two-proportion z-test using the pooled standard error, and a 95% confidence interval using the unpooled standard error.
2. **Segmented the customers.** Age, income, website visits and apparel spending converted to z-scores, then K-means for K = 2 to 6 with five fixed starts each. The elbow plot pointed to four segments.
3. **Priced the data.** Profit per offer for each segment, projected to all 50,000 customers and compared with the best option without the data.

## Key Results

- The offer raised the purchase rate by **3.51 percentage points** (20.64% vs 17.13%, p = 0.0015).
- Sending it to everyone **loses $396,689 a year**. Of the 50,000 customers, 8,567 would buy anyway and collect $85,670 in discounts, so the offer has to lift purchases by a third of the baseline to break even.
- Targeting Frequent Browsers and Young Budget Shoppers **earns $481,753 a year**, or **$441,753 after the $40,000 data cost**. Frequent Browsers bring in about 84% of the profit.
- The most AAA Clothing could pay for the data subscription is **$471,753 a year**.

## The Four Segments

| Segment | Share of customers | Profile | Profit per offer | Decision |
|---|---|---|---|---|
| Frequent Browsers | 21.5% | Younger, about 24 site visits a month, $957 apparel spending | +$3.14 | Target |
| Young Budget Shoppers | 17.2% | Youngest, lowest income, $329 apparel spending, 7.43% baseline purchase rate | +$0.74 | Target |
| Big Spenders | 25.2% | Middle-aged, highest apparel spending at $1,400 | −$2.41 | Skip |
| Older High Earners | 36.1% | Oldest, $124K average income, little interest in apparel | −$2.22 | Skip |

Young Budget Shoppers are profitable despite a modest effect because their baseline is so low: the offer pays once it lifts purchases by a third of 7.43%, about 2.5 points.

## Recommendation

Buy the outside data and send the $10 offer only to Frequent Browsers and Young Budget Shoppers. After launch, track results by segment, because each segment's estimate rests on far fewer customers than the overall test.

## Files

- The Excel workbook with every calculation: the significance test, the scaled data, the K-means runs, the elbow plot, the segment profiles and the profit analysis.

## Built With

Microsoft Excel
