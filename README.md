# TikTok Engagement Analysis
## Project Overview

This project analyses **1,200 popular TikTok videos** to investigate how creator characteristics and content features are associated with two different dimensions of video performance:

* **Reach** — measured using video play count
* **Engagement** — measured using audience interactions relative to video exposure

The analysis focuses on understanding whether creator size, verification status, video duration, caption length, and hashtag usage are associated with differences in reach or audience engagement.

A key objective of the project is to distinguish **visibility from engagement**, rather than assuming that videos or creators with the largest audiences necessarily generate the strongest audience interaction.

---

## Research Questions

The project investigates the following questions:

1. How is creator follower count associated with video reach?
2. Do verified creators achieve greater reach or stronger engagement than non-verified creators?
3. How does creator audience size relate to engagement rate?
4. Is video duration associated with differences in reach?
5. Are written caption length and hashtag quantity associated with audience engagement?

---

## Dataset

The dataset contains **1,200 popular TikTok videos** with information about:

* Creator follower counts
* Creator verification status
* Video play counts
* Likes, comments, and shares
* Video duration
* Caption text
* Hashtags
* Other creator and video metadata

The original dataset contained **52 attributes**.

Data preparation included:

* Missing-value assessment
* Removal of highly sparse attributes
* Data-quality checks
* Creation of engagement-related features
* Creator-size categorisation
* Extraction of written caption length
* Hashtag-count feature engineering

Hashtags were removed before measuring written caption length so that caption content and hashtag usage could be analysed separately.

> **Dataset limitation:** The dataset contains popular TikTok videos rather than a representative sample of all TikTok content. The findings therefore describe patterns among already-popular videos and should not be interpreted as causal factors determining whether a video will become viral.

---

## Technologies & Methods

### Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* Scikit-posthocs
* Jupyter Notebook

### Analytical Methods

The analysis combines exploratory data analysis with statistical testing, including:

* Descriptive statistics
* Distribution analysis
* Pearson correlation
* Spearman rank correlation
* Mann–Whitney U test
* Kruskal–Wallis test
* Dunn's post-hoc test with Bonferroni correction

Non-parametric statistical methods were used where distributions were strongly skewed or normality assumptions were inappropriate.

---

## Key Findings

### 1. Larger audiences are associated with greater reach

Creator follower count showed a positive association with video play count.

* Pearson correlation: **r = 0.432**
* Spearman correlation: **ρ = 0.572**

Creators with larger follower bases generally achieved greater reach. However, considerable variation remained among creators with similar audience sizes, indicating that follower count alone does not determine video performance.

---

### 2. Verification is associated with reach, but not stronger engagement

Verified creators achieved substantially greater median reach than non-verified creators:

* Verified creators: approximately **62.5M median plays**
* Non-verified creators: approximately **30.7M median plays**

However, non-verified creators showed a higher median engagement rate:

* Non-verified: **14.4%**
* Verified: **12.4%**

The difference in engagement-rate distributions was statistically significant.

This suggests that **greater visibility does not necessarily translate into stronger relative audience interaction**.

---

### 3. Smaller creators can generate stronger relative engagement

Engagement-rate distributions differed significantly across creator-size groups:

**Kruskal–Wallis H = 37.30, p < 0.001**

Although large creators provide substantially greater potential reach, smaller creators demonstrated stronger audience interaction relative to their exposure.

For campaigns prioritising engagement rather than maximum visibility, follower count alone may therefore be an insufficient creator-selection criterion.

---

### 4. Video duration is associated with differences in reach

Play-count distributions differed significantly across video-duration groups:

**Kruskal–Wallis H = 15.615, p = 0.0014**

Videos longer than 60 seconds showed significantly different reach from videos under 15 seconds and videos lasting 15–30 seconds in post-hoc comparisons.

However, the relationship was not monotonic, meaning the results do not support a simple conclusion that shorter videos always perform better.

---

### 5. Caption length shows little relationship with engagement

After hashtags were removed from the text field, the median written caption length was approximately **25 characters**.

Spearman correlation between written caption length and engagement rate was:

**ρ = 0.045, p = 0.121**

No statistically significant relationship was identified.

This suggests that writing longer or shorter captions alone is unlikely to meaningfully explain engagement differences among the popular videos analysed.

---

### 6. Hashtag quantity has very limited practical association with engagement

Hashtag count showed a statistically significant but extremely weak positive association with engagement:

**ρ = 0.057, p = 0.047**

Although the result reached statistical significance, the effect size was very small.

Therefore, increasing hashtag quantity alone is unlikely to meaningfully improve audience engagement.

---

## Main Takeaway

The strongest overall finding is that:

> **Reach and engagement represent different dimensions of TikTok performance.**

Larger and verified creators generally achieve greater visibility, while smaller and non-verified creators can generate stronger engagement relative to their exposure.

Simple content-format decisions such as caption length and hashtag quantity showed limited practical association with engagement.

For brands and marketers, creator selection should therefore depend on campaign objectives rather than follower count or verification status alone.

---

## Repository Structure

```text
tiktok-user-engagement-analysis/
│
├── README.md
├── tiktok_virality.ipynb
├── .gitignore
│
└── data/
    ├── README.md
    └── dataset_free-tiktok-scraper_2022-07-27_21-44-20-266.xlsx
```

---

## How to Run

Clone the repository:

```bash
git clone <repository-url>
cd tiktok-engagement-analysis
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook notebooks/tiktok_engagement_analysis.ipynb
```

---

## Future Improvements

Future work could extend the analysis by:

* Analysing a broader and more representative sample of TikTok videos
* Incorporating posting time and temporal trends
* Examining hashtag topics rather than hashtag quantity alone
* Analysing caption semantics using NLP techniques
* Comparing performance patterns across content categories

These extensions would help distinguish characteristics associated with popularity from characteristics observed specifically among already-popular videos.

                    TikTok Performance
                          │
             ┌────────────┴────────────┐
             ↓                         ↓
           Reach                   Engagement
             │                         │
      ┌──────┴──────┐          ┌──────┴─────────┐
   Followers    Verification   Creator Size   Content
                                               │
                                  ┌────────────┼─────────┐
                               Duration     Caption    Hashtags


                               
