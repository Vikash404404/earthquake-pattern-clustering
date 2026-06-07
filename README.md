# Earthquake Pattern Clustering

Unsupervised machine learning on 50 years of global earthquake data to discover natural seismic zones without predefined labels.

## Dataset

USGS Significant Earthquakes, 1965–2016 — 23,406 records after cleaning.  
Source: https://www.kaggle.com/datasets/usgs/earthquake-database

## Methods

K-Means (elbow method + silhouette scores), DBSCAN (k-distance plot), PCA for visualisation. Features: latitude, longitude, depth, magnitude.

## Key Findings

- K-Means (k=6) recovered six clusters matching known tectonic features — Ring of Fire, mid-Atlantic ridge, major subduction zones — with no geographic labels provided
- Cluster 3 is 99.8% deep earthquakes (median depth ~550km), identifying a physically distinct event class rather than just a geographic region
- Cluster 4 (Japan/NW Pacific) has median magnitude ~6.8 vs ~5.7 across all other clusters — a zone of systematically elevated seismic hazard
- DBSCAN cannot separate geographic seismic zones due to the continuous chain structure of tectonic boundaries, but its 172 noise points identify meaningful isolated intraplate events (mean depth 303km, mean magnitude 7.22)

## How to Run

1. Download dataset from Kaggle and place CSV in `data/raw/`
2. `pip install -r requirements.txt`
3. Run notebooks in order: Week1_1 → Week1_2 → Week2_1 → Week2_2 → Week3_1 → Week3_2

## Libraries

`pandas` · `numpy` · `scikit-learn` · `matplotlib`
