# Spotify lyrics clusters
Clustering 5000 Spotify songs into themes with TF-IDF vectorizer and K-Means, unsupervised learning.

This case study tries to answer the question: *Can we group song lyrics into recognizable themes (love, parties, holidays, etc.) without giving labels*

## Data
- [Spotify Million Song Dataset](https://www.kaggle.com/datasets/notshrirang/spotify-million-song-dataset) (on kaggle), columns: artist, song, link, text
- Random samples of 5,000 songs, no duplicates and empty lyrics

## Method
1. **Cleaning (pandas):** load the CSV, drop missing and duplicate lyrics, sample 5,000 songs.
2. **Text to numbers (TF-IDF):** each song became a vector of 3,000 word scores. Common filler words ("oh", "yeah", "chorus") were removed so rare and more meaningful words count more.
3. **Clustering (KMeans, scikit-learn):** grouped the songs into k = 10 clusters.
4. **Interpretation:** read the top 10 words and example songs in each cluster, then named each theme by hand.
5. **Visualization:** PCA reduced the vectors to 2 dimensions to draw a map of the songs.

## Results

![Songs per lyric theme](https://github.com/saganasaka/spotify-lyrics-clusters/blob/1957b5d3fb50095f18f366f479e0aecc059113ae/cluster_sizes%202.png)
![Lyrics map](https://github.com/saganasaka/spotify-lyrics-clusters/blob/1957b5d3fb50095f18f366f479e0aecc059113ae/lyrics_map%202.png)

| Theme | Songs | Top words |
|---|---|---|
| Christmas | 57 | christmas, merry, tree, santa, mistletoe |
| Hip-hop (explicit) | 163 | money, ya, yo, and explicit slang |
| Night out / party | 113 | tonight, night, baby, fun, alright |
| Eternal love | 243 | love, true, forever, heart |
| Love & heartache | 672 | love, heart, away, believe, eyes |
| Flirty "baby" pop | 250 | baby, girl, good, want |
| Wanting & longing | 199 | want, need, tell, stay |
| Home & nostalgia | 254 | home, good, night, long, old |
| Life, loss & the world | 419 | world, life, gone, days, end |
| Mixed / general | 2,630 | away, day, man, said, little |

(Theme names are my own interpretation of the top words and example songs.)

**Findings**
- Some themes separate cleanly: **Christmas**, **hip-hop**, and **night parties**.
- Love is the dominant topic and splits across several clusters with different emphases (forever, heartache, flirting, longing).
- About half of the songs land in one large "mixed" cluster.

## Limitations
- The silhouette score is near zero (about 0.003), which means the clusters overlap heavily. Lyrics share a lot of common vocabulary.
- KMeans needs k chosen in advance and tends to create one large catch-all group.
- TF-IDF counts words, not meaning or context, so it can't tell "I love you" from "I love to hate you."
- Themes were named by hand, so they involve subjective judgment.

## Files
- `lyrics_clusters.ipynb`: full notebook with code and outputs
- `cluster_sizes.png`: songs per theme
- `lyrics_map.png`: 2D map of songs colored by cluster
- `songs_with_clusters.csv`: each song with its assigned cluster

## Author
Rei Eginova, 14 y.o from California.
