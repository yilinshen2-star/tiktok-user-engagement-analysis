# Dataset

## Overview

This folder contains the dataset used in the TikTok Engagement Analysis project.

The dataset contains metadata from **1,200 popular TikTok videos**, including
video performance metrics, creator characteristics, captions, hashtags,
music metadata, and other video-related information.

The original dataset contains **52 attributes**.

---

## Data Source

**Dataset:** TikTok Viral  
**Author:** Abdullah El Gendy  
**Platform:** Kaggle  

The dataset was downloaded from Kaggle and contains publicly available
TikTok video and creator metadata.

Original dataset:
https://www.kaggle.com/datasets/muhammadanasmahmood/tiktok-dataset

The dataset appears to have been collected using a TikTok scraping tool, based on the structure and naming of the original data file.

---

## Raw Data File

`dataset_free-tiktok-scraper_2022-07-27_21-44-20-266.xlsx`

Key variables used in this project include:

- `playCount` — number of video plays
- `diggCount` — number of likes
- `commentCount` — number of comments
- `shareCount` — number of shares
- `authorMeta/fans` — creator follower count
- `authorMeta/verified` — creator verification status
- `videoMeta/duration` — video duration
- `text` — video caption and hashtag text

---

## Feature Engineering

Several analytical features were created during the analysis:

- Engagement rate
- Creator-size categories
- Video-duration categories
- Written caption length excluding hashtags
- Hashtag count

These derived features are generated in the Jupyter Notebook and are not included in the original dataset.

---

## Data Scope & Limitation

This dataset contains popular TikTok videos rather than a representative sample of all TikTok content.

Therefore, the findings in this project describe patterns among already-popular videos and should not be interpreted as identifying causal factors that make a TikTok video become viral.