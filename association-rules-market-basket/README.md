# Association Rules – Market Basket

Association rule mining on supermarket transaction data using FP-Growth, extracting frequent itemsets and discovering relationships between products in RapidMiner.

## Method

- Data preprocessing (aggregation, pivot, binarization)
- FP-Growth for frequent itemset mining
- Association rule generation (confidence ≥ 0.8)

## Results

- See the [metrics summary](results/metrics-summary.md) for detailed insights

## Structure

- `data/` → transaction dataset
- `process/` → RapidMiner workflow
- `results/` → itemsets and rules outputs
