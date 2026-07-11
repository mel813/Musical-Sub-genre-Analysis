# Geospatial Analysis of Sub-genre Development Using Unsupervised Techniques

## Overview

This project investigates how machine learning and data mining techniques can uncover patterns in musical sub-genre development across geographic regions and time periods.

While traditional music classification focuses on broad genres such as rock, jazz, and hip-hop, sub-genres provide more detailed insights into musical identity, cultural influence, and stylistic evolution.

This project combines:

- Audio features from the **Million Song Dataset (MSD)**
- Genre and sub-genre metadata from **MusicBrainz**
- Artist geographic information
- Temporal release information

Using unsupervised learning techniques, this project explores whether acoustic characteristics can reveal geographic patterns in musical evolution.

---

# Research Questions

This project investigates:

- Can unsupervised machine learning identify meaningful musical sub-genre groupings?
- How do sub-genres develop and spread across geographic regions?
- Are there measurable acoustic differences between regional musical cultures?
- Can clustering reveal patterns of musical evolution over time?

---

# Key Results

## HDBSCAN Clustering

The final clustering pipeline used:

- Principal Component Analysis (PCA)
- HDBSCAN clustering
- Geographic and temporal analysis

Results:

- **Silhouette Score: 0.685**
- **Two major geographic clusters identified**

The clusters showed strong regional separation:

### Cluster 0
**America-centered**

Dominant examples:
- Blues
- Alternative Rock
- Country
- American regional styles

### Cluster 1
**Western Europe-centered**

Dominant examples:
- British
- Black Metal
- Alternative Dance
- Classic Pop/Rock

These results suggest that geographic regions influence both sub-genre popularity and acoustic characteristics.

---

# Dataset Information

## Million Song Dataset (MSD)

This project uses the Million Song Dataset for large-scale audio analysis.

The dataset provides:

- Audio descriptors
- Tempo
- Loudness
- Timbre features
- Rhythm characteristics
- Track metadata

The Million Song Dataset is **not included in this repository due to its size**.

To reproduce this project, download the dataset separately:

https://labrosa.ee.columbia.edu/millionsong/

After downloading, place the files locally in the project data directory.

---

## MusicBrainz Metadata

MusicBrainz was used to obtain:

- Genre and sub-genre classifications
- Artist metadata
- Geographic information
- Release information

The generated metadata database and API cache are also not included because they are generated files and can become very large.

The notebook contains the processing workflow used to combine MusicBrainz metadata with MSD identifiers.

---

# Methodology

## Data Processing Pipeline

```
Million Song Dataset
        |
        |
MusicBrainz Metadata
        |
        |
Feature Engineering
        |
        |
PCA Dimensionality Reduction
        |
        |
HDBSCAN Clustering
        |
        |
Geographic + Temporal Analysis
```

---

# Feature Engineering

Over **150 features per track** were generated.

## Timbral Features

- MFCC statistics
- Delta MFCC features
- Timbre variation measurements

## Harmonic Features

- Chromagrams
- Pitch entropy
- Pitch distributions
- Key-mode relationships

## Rhythmic Features

- Tempo variation
- Beat regularity
- Beat interval statistics

## Spectral Features

- Loudness characteristics
- Dynamic range
- Spectral balance

## Structural Features

- Song section information
- Duration patterns
- Structural complexity

---

# Machine Learning Models

## HDBSCAN

HDBSCAN was selected as the primary clustering method because it:

- Handles noisy data
- Does not require a predefined number of clusters
- Identifies density-based groupings

## Other Models Tested

- K-Means
- DBSCAN

HDBSCAN produced the strongest separation between discovered clusters.

---

# Visualizations

The project includes:

- Geographic cluster maps
- Temporal sub-genre evolution plots
- Regional acoustic comparisons
- Interactive Plotly visualizations

Due to GitHub rendering limitations, interactive visualizations are provided separately.

Repository structure:

```
Geospatial-Subgenre-Analysis/

├── GeospatialAnalysis.ipynb
├── README.md
├── requirements.txt
│
├── figures/
│   ├── cluster_map.png
│   ├── feature_comparison.png
│   └── temporal_trends.png
│
└── interactive/
    ├── cluster_map.html
    └── trends.html
```

---

# Technical Stack

## Programming

- Python

## Data Processing

- Pandas
- NumPy
- HDF5

## Machine Learning

- Scikit-learn
- HDBSCAN
- PCA

## Visualization

- Plotly
- Matplotlib
- Seaborn

## APIs

- MusicBrainz API

---

# Challenges

## Metadata Quality

Music sub-genre labels contain inconsistencies due to:

- Overlapping genre definitions
- Different tagging approaches
- Sparse representation of certain sub-genres

Because of these limitations, the project shifted from supervised classification toward unsupervised discovery.

---

## API Limitations

MusicBrainz API rate limits required:

- Batched requests
- Local caching
- Efficient metadata retrieval

---

## Dataset Limitations

The Million Song Dataset primarily covers music released before 2010.

Future improvements could include:

- Modern streaming datasets
- Newer sub-genres
- Expanded geographic coverage
- Additional cultural features

---

# Future Work

Potential extensions include:

- Incorporating Spotify or modern streaming datasets
- Adding lyric and language analysis
- Modeling artist collaboration networks
- Studying cultural diffusion patterns
- Applying dynamic clustering to track sub-genre evolution

---

# References

Tzanetakis, G., & Cook, P. (2002).  
*Musical genre classification of audio signals.*

Bertin-Mahieux, T., Ellis, D. P., Whitman, B., & Lamere, P. (2011).  
*The Million Song Dataset.*

MusicBrainz Database. MetaBrainz Foundation.

https://musicbrainz.org/

---

# Author

Melissa Froh
