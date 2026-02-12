# Crypto Market Clustering

This project clusters similar cryptocurrencies together so that when there 
is a change in one coin, we can identify which other coins are likely to 
follow a similar pattern.

## What This Is

This is an **unsupervised machine learning** project - meaning there is no 
target variable (y) to predict. Instead, the algorithm finds natural 
groupings in the data on its own.

## Dataset

- 10,422 cryptocurrencies from CoinMarketCap (2024)
- Features: Price, % returns (1h, 24h, 7d, 60d, 90d), Market Cap, 
  Volume, Circulating Supply, Market Pairs

## Steps Taken

### 1. Data Cleaning
- Dropped fully empty columns (YTD %, Volume Change 30d)
- Dropped columns with too many missing values (Max Supply, Total Supply)
- Removed rows with missing values

### 2. Feature Scaling (StandardScaler)
K-means clustering uses distances between points to group them.
Without scaling, features with large values (like Market Cap in trillions) 
would completely overpower smaller features (like 1h % change of -0.5).
Scaling brings everything to the same range (mean=0, std=1) so all 
features contribute equally.

### 3. PCA (Principal Component Analysis)
Reduced 11 features down to 2 components for visualization.
PCA keeps the most important patterns while removing noise.
This allowed us to plot all 10,000+ coins on a single 2D chart.

> Note: PCA stands for Principal **Component** Analysis, not 
> "Comprehensive"

### 4. Elbow Method (Finding Optimal K)
Tested K=2 to K=10 and plotted inertia vs K.
The curve bends around K=4, meaning 4 clusters gives the best 
balance between simplicity and accuracy.


### 5. K-Means Clustering (K=4)
Assigned each cryptocurrency to one of 4 clusters based on similarity.

![Crypto Market Clusters](cluster_plot.png)

### 6. Hierarchical Clustering
Built a relationship tree (dendrogram) using the top 50 coins by 
market cap to understand how coins relate to each other.

![Hierarchical Clustering](dendrogram.png)

## Results

| Cluster | Coins | Characteristics |
|---------|-------|-----------------|
| 0 | ~10,000 small altcoins | Low price, low volume, low market cap |
| 1 | BTC | Complete outlier - dominates by market cap |
| 2 | Exotic outlier | Unusual price/volume patterns |
| 3 | USDT | Stablecoin - massive volume, near-zero volatility |

**Key Finding**: BTC and USDT are such statistical outliers that they 
each form their own cluster. This reflects the extreme inequality in 
crypto markets - Bitcoin alone is worth more than the next 1,000 coins 
combined.

## Trading Insight

Coins in the same cluster tend to move together. When BTC drops, coins 
in Cluster 0 typically follow. This is useful for:
- Portfolio diversification (pick coins from different clusters)
- Risk management (don't hold 10 coins from the same cluster)
- Pattern recognition (if a cluster leader moves, watch the rest)

## Why No Train/Test Split?

Unsupervised learning has no labels (y), so there is nothing to 
"predict" and nothing to evaluate with accuracy or F1-score.
Evaluation is based on visual inspection and whether the clusters 
make business sense.



