# Netflix Content Analytics Dashboard

An interactive Power BI dashboard analyzing Netflix content data across genres, countries, release years, and ratings. Built to demonstrate data transformation, DAX measures, and visual storytelling for analytical insights.

## Dashboard Preview

### Page 1 — Content Overview

<img width="1162" height="650" alt="image" src="https://github.com/user-attachments/assets/7e7e58a0-4029-49e9-acf8-08e27bdd4492" />



Key visuals:

- Movies vs TV Shows — Donut chart comparing content distribution
- Content by Release Year — Line chart showing growth trends
- Content by Country — Bar chart highlighting top producing countries
- Genre Distribution — Column chart of most common genres
- KPI Cards — Total Titles, Movies, and TV Shows
- Year & Country Slicers — Interactive filtering

### Page 2 — Ratings & Insights

<img width="1679" height="780" alt="image" src="https://github.com/user-attachments/assets/eba68dd2-fba3-48e4-943d-528bdd69d228" />




Key visuals:

- Ratings Distribution — Bar chart (TV-MA, TV-14, PG, etc.)
- Genre vs Type Analysis — Comparison between Movies and TV Shows
- Content Added Over Time — Trend visualization
- Detailed Content Table — Title-level breakdown
- Interactive Filters — Drill-down capability

## Data & Metrics

Metric | Value
-------|-------
Total Titles | 9000
Movies | 6000
TV Shows | 3000
Countries Covered | 94 (Top 10 Visualized)
Release Year Range | 1925 – 2021
Unique Genres | Top 10 (by frequency)
Ratings Categories | 14

## Features

- Interactive date and category slicers
- Cross-filtering between visuals
- DAX measures for totals and calculations
- Multi-page structured layout
- Clean KPI summary cards

## Tools & Techniques

- Power BI Desktop — Report design
- DAX (Data Analysis Expressions) — Custom measures
- Power Query — Data transformation
- Data Modeling — Table relationships


## How to Open

1. Download the `.pbix` file  
   (`Netflix Content Analytics Dashboard.pbix`)
2. Open with [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. Interact with slicers and visuals to explore the data

## Project Structure

```
├── README.md
├── Netflix Content Analytics Dashboard.pbix    # Power BI report file
├── Screenshot 2026-03-04 001016.png           # Dashboard Page 1
├── Screenshot 2026-03-04 001032.png           # Dashboard Page 2
```


## License

MIT
