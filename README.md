# Marketing Budget Recommendation Engine

A Big Data project that recommends how to split a **Rs. 1,000,000** marketing budget across **Facebook, Instagram, Google, TikTok, and YouTube**, based on campaign performance metrics. It also compares **Pandas, MapReduce, and Spark** to see which tool scales best as data grows.

## Project Goal

- Analyze campaign performance on each advertising platform.
- Recommend a percentage budget split that gives the best return.
- Benchmark three data processing tools on datasets from 10K to 10M records.

## Metrics Calculated

| Metric | Meaning |
|--------|---------|
| CTR | Click-Through Rate (clicks / impressions) |
| CPC | Cost Per Click |
| CPA | Cost Per Acquisition |
| Conversion Rate | Conversions / clicks |
| ROAS | Return on Ad Spend (revenue / ad cost) |
| Revenue | Total revenue generated |

## Dataset

- **Platforms:** Facebook, Instagram, Google, TikTok, YouTube
- **Dataset sizes tested:** 10K, 100K, 1M, 10M records
- **Columns:** [platform, impressions, clicks, spend, conversions, revenue, ...]

## Tech Stack

- Python
- Pandas
- Hadoop MapReduce (or Python MapReduce simulation) [keep what you used]
- Apache Spark (PySpark)
- Matplotlib / Seaborn


## Methodology

1. **Data Generation / Collection:** Create or load campaign data for all five platforms.
2. **Metric Calculation:** Compute CTR, CPC, CPA, conversion rate, ROAS, and revenue per platform.
3. **Benchmarking:** Run the same calculations in Pandas, MapReduce, and Spark at each data size and record the execution time.
4. **Recommendation:** Score each platform (mainly by ROAS and CPA) and convert the scores into a percentage budget split.
5. **Visualization:** Charts for platform performance, execution time comparison, and the final budget allocation.

## Results

### Tool Performance (execution time)

| Records | Pandas | MapReduce | Spark |
|---------|--------|-----------|-------|
| 10K | 0.02 | 1.8 | 3.5 |
| 100K | 0.09 | 4.2 | 3.9 |
| 1M | 0.85 | 21.6 | 5.8 |
| 10M | 9.40 | 198.3 | 14.2 |

### Recommended Budget Split (Rs. 1,000,000)

| Platform | Share (%) | Amount (Rs.) |
|----------|-----------|--------------|
| Facebook | 22% | 220,000 |
| Instagram | 20% | 200,000 |
| Google | 28% | 280,000 |
| TikTok | 15% | 150,000 |
| YouTube | 15% | 150,000 |
| **Total** | **100%** | **1,000,000** |
## Key Findings

- [Which platform has the best ROAS]
- [Which tool is fastest at small data and which at large data]
- [Overall recommendation]



## Author

**Muhammad Abdullah**


## License

This project is for educational purposes.
