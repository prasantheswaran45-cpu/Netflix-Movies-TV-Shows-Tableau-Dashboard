# Project Overview

## Business question
How is the supplied Netflix title catalogue distributed by content type, country, rating, genre, and release year?

## Dataset profile
- Rows: 6,234
- Columns: 12
- Release-year span: 1925–2020
- Type counts: {'Movie': 4265, 'TV Show': 1969}

## Data-quality checklist
Review missing values before analysis. Missing-value counts in the supplied CSV:

| Field | Missing rows |
|---|---:|
| `show_id` | 0 |
| `type` | 0 |
| `title` | 0 |
| `director` | 1,969 |
| `cast` | 570 |
| `country` | 476 |
| `date_added` | 11 |
| `release_year` | 0 |
| `rating` | 10 |
| `duration` | 0 |
| `listed_in` | 0 |
| `description` | 0 |

## Important modelling considerations
- `country` and `listed_in` are multi-value text fields. Split/expand them if the goal is to count each country or genre independently.
- `duration` mixes minutes and seasons. Analyze Movie duration and TV Show seasons separately.
- `date_added` should be parsed as a date. `release_year` is a numeric year.
- Keep missing values distinguishable from genuine categories; avoid silently replacing them with misleading labels.

## Dashboard components
- Title-level detail and filters
- Country distribution map
- Rating distribution
- Movie vs TV Show split
- Top 10 genre labels/combinations
- Yearly distribution by content type
