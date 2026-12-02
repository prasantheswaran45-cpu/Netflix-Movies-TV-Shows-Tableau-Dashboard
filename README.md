# 🎬 Netflix Movies & TV Shows — Tableau Dashboard

An interactive Tableau dashboard exploring Netflix's content catalogue through **content type, ratings, release years, genres, and country distribution**. The goal is to turn a catalogue of titles into a clear visual story about what Netflix offers and how its library is distributed.

![Netflix Tableau Dashboard](images/netflix-dashboard-preview.webp)

## 📌 Project at a glance

| Item | Details |
|---|---|
| Project | Netflix Movies & TV Shows Analysis |
| Tool | Tableau |
| Dataset | `data/netflix_titles.csv` |
| Records | 6,234 titles |
| Fields | 12 columns |
| Content types | Movie and TV Show |
| Release-year range | 1925–2020 |

## 🎯 Project objectives

- Compare the number and share of Movies and TV Shows.
- Explore how titles are distributed across countries.
- Understand the distribution of content ratings.
- Identify the most common genre combinations.
- Examine how the catalogue changes by release year.
- Make it easy to inspect an individual title using dashboard filters.

## 📊 Dashboard walkthrough

The dashboard brings together these views:

1. **Title details and filters** — inspect a selected title and filter the dashboard by fields such as Type, Rating, Release Year, Duration, and Date Added.
2. **Country distribution map** — compare the geographic distribution of titles.
3. **Ratings** — see how titles are spread across audience-rating categories.
4. **Movies vs. TV Shows** — compare the catalogue split by content type.
5. **Top 10 genres** — identify the most frequent genre labels/combinations.
6. **Titles by year** — compare the yearly distribution of Movies and TV Shows.

## 🔍 Key observations from the dashboard

- Movies form the larger share of the catalogue in this dashboard.
- The country map highlights that the catalogue is distributed across multiple markets.
- The ratings chart shows a varied audience-rating mix, with TV-MA and TV-14 among the largest categories.
- Documentaries and Stand-Up Comedy appear prominently in the displayed top-genre view.
- The yearly chart shows a strong increase in titles around the late 2010s, followed by a drop in the final displayed year.

*These are visual observations from the supplied dashboard screenshot, not causal conclusions.*

## 🧰 Tools and skills demonstrated

- Tableau dashboard design and data visualization
- KPI and category comparison
- Geographic visualization
- Filters and interactive exploration
- Data interpretation and storytelling

## 📁 Repository structure

```text
netflix-tableau-dashboard/
├── data/
│   └── netflix_titles.csv
├── images/
│   └── netflix-dashboard-preview.webp
├── docs/
│   └── project-overview.md
├── .gitignore
├── LICENSE
└── README.md
```

## 🚀 How to explore the project

1. Clone or download this repository.
2. Open `data/netflix_titles.csv` in Tableau.
3. Check the data types and review missing values before building views.
4. Recreate or explore the charts listed in the Dashboard walkthrough.
5. Use the filters to inspect specific title categories and years.

> **Tableau workbook:** The dashboard screenshot and source CSV are included in this repository. The editable Tableau workbook (`.twb` or packaged `.twbx`) was not part of the supplied files. Add your workbook to a `tableau/` folder before publishing if you want visitors to open and interact with the actual workbook.

## 📚 Dataset fields

| Column | Description |
|---|---|
| `show_id` | Unique identifier for a title |
| `type` | Movie or TV Show |
| `title` | Title name |
| `director` | Director name(s), when available |
| `cast` | Cast members, when available |
| `country` | Country/countries associated with the title |
| `date_added` | Date the title was added to Netflix, when available |
| `release_year` | Original release year |
| `rating` | Content rating |
| `duration` | Movie runtime or TV Show season count |
| `listed_in` | Genre/category labels |
| `description` | Short title description |

## ⚠️ Data notes

- The supplied CSV contains **6,234 rows and 12 columns**.
- Some fields contain missing values. In particular, `director`, `cast`, `country`, `date_added`, and `rating` should be checked before analysis.
- `duration` contains different units for Movies and TV Shows (minutes vs. seasons); do not compare these values as if they were one common unit.
- `listed_in` and `country` can contain multiple comma-separated values in a single row. A country- or genre-level count may require splitting those values into separate records.
- The dataset represents the supplied snapshot; it should not be interpreted as Netflix's live catalogue.

## 👤 Author

**Prasanth E.**  
Aspiring Data Analyst | SQL • Python • Power BI • Tableau

- LinkedIn: [prasantheswaran](https://www.linkedin.com/in/prasantheswaran/)
- GitHub: [prasantheswaran45-cpu](https://github.com/prasantheswaran45-cpu)

---

⭐ If you find this project useful, feel free to star the repository.
