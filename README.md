# CreatorMatch Pakistan: Dataset

Data for the KSBL *Fundamentals of Big Data Analytics* lab project **CreatorMatch Pakistan**
(Bilal Arshad and Maham Ranta).

All data was collected from the **official Instagram Graph API (Business Discovery, v27.0)**
between 20 and 23 November 2026. There was no scraping. Only public Business and Creator accounts are included.
Award data comes from the official Pakistan Influencer Awards 2026 pages.

## Contents

| Folder | What it is |
|---|---|
| `csv/` | Every table of the PostgreSQL database `creatormatch`, exported as CSV (UTF-8). |
| `analytics/creator_scores.csv` | Final output: one row per creator with metrics, component percentiles (`S_*`) and the Creator Performance Score (`cps`). |
| `curation/` | Category assignments and PIA 2026 award curation files. |
| `database/creatormatch.dump` | Full PostgreSQL 17 backup (custom format), taken 19 Dec 2026. |

### Tables (`csv/`)

| File | Rows | Meaning |
|---|---|---|
| `data_sources.csv` | 1 | The approved source (Instagram Graph API). |
| `collection_runs.csv` | 10 | Each collection run, with its status, parameters and counts. |
| `creator_categories.csv` | 9 | Beauty, Family, Fashion, Fitness, Food, Interior, Pet, Travel, Other. |
| `creators.csv` | 173 | One row per creator (descriptive attributes only). |
| `creator_metric_snapshots.csv` | 241 | Followers and media count per creator per run (time-stamped). |
| `posts.csv` | 28,722 | One row per post: caption, hashtags, type, date. |
| `post_metric_snapshots.csv` | 30,602 | Likes and comments per post per run (time-stamped). |

**Empty means unknown.** An empty cell means the value was not available, for example because the creator
hid their likes. It is never zero. A `0` means a real zero.

## Restoring the database

```
createdb creatormatch
pg_restore --no-owner -d creatormatch database/creatormatch.dump
```

The project code (collectors, cleaning, PostgreSQL loader, Pandas analytics, PySpark stage,
FastAPI and the Next.js website) is submitted separately as a zip file.
