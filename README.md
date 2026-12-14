# RFM Customer Segmentation — Online Retail II

Segmenting the customers of a UK online gift retailer with RFM analysis and K-means clustering, to show a marketing team which customers bring most of the revenue and how to treat each group.

**Tools:** Python, pandas, scikit-learn, matplotlib · **Notebook:** [rfm_online_retail.ipynb](rfm_online_retail.ipynb)

## Business question
Which customers bring most of the revenue, and how should marketing treat each group, for example with personalised campaigns per segment?

## Data
[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (UCI Machine Learning Repository), sheet "Year 2010-2011": 541,910 transactions from December 2010 to December 2011. The data is not included in this repository; download it and place `online_retail_II.xlsx` next to the notebook.

## Approach
1. **Explore:** check data quality (missing Customer IDs, cancellations, returns).
2. **Clean and build RFM:** one row per customer with Recency (days since last purchase), Frequency (unique invoices) and Monetary (net spend).
3. **Prepare:** cap each measure at the 1st and 99th percentiles, then standardise.
4. **Cluster:** K-means, with k = 3 chosen by the elbow method and checked with the silhouette score (0.54; k = 2 scores 0.65 but only splits big spenders from everyone else).
5. **Segment:** name the clusters from their averages and measure each segment's revenue share.
6. **Seasonality:** net revenue per month and month-on-month change.

## Key findings
| Segment | Customers | Avg recency (days) | Avg frequency | Avg spend | Share of revenue |
| --- | --- | --- | --- | --- | --- |
| Premium | 267 (6%) | 15.9 | 23.0 | 15,706 | 50.4% |
| Regular | 2,985 (69%) | 43.6 | 3.6 | 1,220 | 43.8% |
| Lapsed | 1,070 (25%) | 246.8 | 1.5 | 446 | 5.7% |

**Insight:** 6% of customers bring half of all revenue, so keeping Premium customers buying is the top priority. Lapsed customers bring only 5.7%, so win-back campaigns for them should stay low-cost.

**Seasonality:** revenue grew sharply from September (+51% month on month) and peaked in November at about 1.13 million, roughly double the January–August average, likely driven by Christmas orders. December 2011 covers only 9 days and is left out of the comparison. Recommendation: prepare stock and staffing from August and start seasonal campaigns in September, focused on Premium customers.

## Data quality check
While checking the segments, I found a customer labelled Premium whose only order had been cancelled. My first cleaning removed cancellation rows but kept the original orders, so cancelled orders counted as revenue. I switched to net spend (purchases minus cancellations), which removed 17 customers and changed Premium's revenue share from 51.8% to 50.4%.

## Limitations and next steps
- Frequency still counts orders that were later cancelled; matching each cancellation to its original order would fix this.
- Monetary is strongly skewed; a log transform before clustering could give more balanced segments.
- Remove non-product rows such as fees and manual adjustments (StockCode "M", "AMAZONFEE").
