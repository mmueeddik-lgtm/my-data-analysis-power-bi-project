# my-data-analysis-power-bi-project
# YouTube Video Performance Analysis — Power BI Dashboard

An end-to-end data analytics project combining cleaned YouTube video datasets with an interactive Power BI dashboard to track views, engagement, publishing patterns, and content performance.

## Project Overview

This repository contains the cleaned YouTube video metadata/performance datasets and the Power BI report built on top of them. The goal is to turn raw video-level details into clear visual KPIs for comparing formats, identifying top-performing topics, and spotting audience engagement trends.

## Repository Contents

- `data/` — Cleaned YouTube video datasets (e.g., video IDs/titles, publish dates, views, likes, comments, duration, and category/tag fields).
- `dashboard/` — Power BI report file (`.pbix`) and exported dashboard screenshots/PDF previews.
- `README.md` — Project documentation, data notes, and setup instructions.

## Dashboard Highlights

- **Executive KPIs:** Total videos analyzed, total views, total likes/comments, average engagement rate, and average views per video.
- **Performance Over Time:** Trends across publish dates, months, or days of week to highlight upload consistency and breakout videos.
- **Content & Format Breakdown:** Comparisons across categories, durations, or title patterns to see what drives retention and interaction.
- **Interactive Filtering:** Slicers and cross-filtering by publish period, video category, or engagement tier.

## Dataset & Data Preparation Notes

- **Source & Scope:** YouTube video details dataset (replace with exact source, date range, and row count).
- **Cleaning Summary:** Standardized date/time formats, handled missing or null values, deduplicated records, normalized numeric metrics, and verified data types prior to modeling.
- **Data Model:** Star/flat schema configured in Power BI with calculated columns and DAX measures for rates and period comparisons (update with your exact measures).

## How to View the Dashboard

1. Download or clone this repository (`https://github.com/mmueeddik-lgtm/my-data-analysis-power-bi-project`).
2. Open the `.pbix` file in **Power BI Desktop** (Windows).
3. If Power BI prompts for the data source path, point it to the corresponding cleaned file inside the `data/` folder and click **Refresh**.
4. If you do not have Power BI Desktop installed, check the preview images in `dashboard/` (or a published Power BI service link if available).

## Key Findings (Add Your Results)

- *Top takeaway 1:* e.g., Videos in `[Category]` achieved the highest median engagement rate.
- *Top takeaway 2:* e.g., Publishing on `[Day]` correlated with stronger early view velocity.
- *Top takeaway 3:* e.g., A small subset of outliers accounted for `[X]%` of total views, so median metrics were used alongside averages.

## Limitations & Next Steps

- Point-in-time snapshot metrics (views/likes/comments) do not capture historical daily watch-time curves unless time-series logs are included.
- Future enhancements: add automated API/Python ingestion, sentiment analysis on comments, and cohort comparisons.

## Author

- **Muhammad Mueed Khan** — GitHub: `https://github.com/mmueeddik-lgtm`

