# 📰 Reddit Posts Analysis

A complete end-to-end data analysis project on Reddit posts data
using Python and Power BI.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python (Pandas, Matplotlib) | Data cleaning & visualisation |
| Microsoft Power BI | Interactive dashboard |
| Jupyter Notebook | Analysis environment |

---

## 📁 Dataset

| Detail | Info |
|--------|------|
| Source | Reddit Posts JSON Dataset |
| Records | 1,193 posts |
| Key Features | Title, Subreddit, Score, Comments, Date, Sort Type |

---

## 📊 Project Steps

1. **Data Loading** — Imported JSON dataset into Pandas, explored shape and dtypes
2. **Data Cleaning** — Filled 234 missing values, fixed column types, stripped whitespace
3. **Filtering & Analysis** — Filtered high-score posts (> 1,000) and viral posts (> 200 comments)
4. **Categorisation** — Created `score_category` column with 5 labels for visual grouping
5. **Power BI** — Built interactive dashboard with slicers and KPI cards

---

## 🔍 What I Analyzed

- Top subreddits by average score
- High-score and viral post filtering
- Score distribution across all posts
- Relationship between score and number of comments
- Post share by subreddit

---

## 💡 Key Findings

- **Most posts have low scores** — only a small percentage go viral
- **Score and comments** show a positive correlation in high-performing posts
- **A few subreddits** dominate the post share in this dataset

---

## 📁 Files

| File | Description |
|------|-------------|
| `reddit_posts.json` | Raw dataset |
| `reddit_posts.ipynb` | Python analysis notebook |
| `reddit_posts_export.csv` | Cleaned data export |
| `reddit_dashboard.pbix` | Power BI dashboard file |

---

## 👤 Author

**Meet Patel** — Aspiring Data Analyst

---

## 📌 Status

✅ Completed — Second Data Analysis Project
