# Amazon Prime Video: Movies & TV Shows Analysis

An interactive, two-page Power BI report exploring the Prime Video content catalog and the people credited across its movies and TV shows. The project covers data preparation in Power Query, data modelling, calculated fields and measures, and dashboard-driven analysis.

## Dashboard Preview

### Page 1 - Movies & TV Shows Analysis

This page provides a catalog-level overview with KPI cards, release-year trends, content-type composition, IMDb rating distribution, leading genres, top titles by IMDb votes, and production-country analysis.

![Page 1 - Amazon Prime Video overview](assets/dashboard-page-1-overview.png)

### Page 2 - Talents & Credits

This page focuses on contributors, including actor and director rankings and a detailed table combining each contributor's role with their associated title counts and average IMDb score.

![Page 2 - Amazon Prime talents and credits](assets/dashboard-page-2-talents-credits.png)

## Project Details

| Item | Details |
|---|---|
| Project | Amazon Prime Video: Movies & TV Shows Analysis |
| BI tool | Microsoft Power BI Desktop |
| Data preparation | Power Query |
| Input datasets | `titles.csv` and `credits.csv` |
| Report pages | 2 |

## Dataset Overview

The project uses two related CSV files. `titles.csv` contains title-level attributes, while `credits.csv` contains people and roles associated with titles.

| Dataset | Initial rows | Rows after duplicate removal | Contents |
|---|---:|---:|---|
| `titles.csv` | 9,871 | 9,868 | Title, type, description, release year, runtime, genres, production countries, and IMDb/TMDB metadata |
| `credits.csv` | 124,235 | 124,179 | Person ID, title ID, name, character, and role |

## Data Preparation and Transformation

### 1. Correcting CSV import

During the initial import, commas inside title descriptions caused some values to shift into incorrect columns. The Power Query source was corrected to use `QuoteStyle.Csv`. After refreshing the query, the columns aligned correctly.

### 2. Cleaning

- Removed 3 exact duplicate rows from `titles.csv` (9,871 to 9,868 rows).
- Removed 56 exact duplicate rows from `credits.csv` (124,235 to 124,179 rows).
- Reviewed column validity and errors after correcting the import.
- Retained legitimate missing values instead of replacing them with zero.
- Retained blank season values where appropriate, since seasons apply to TV shows rather than movies.

### 3. Genre transformation

- Created a separate `Genres` table.
- Split multi-value genre fields into individual rows while retaining the title ID.
- Removed blank genres and duplicate title-genre combinations.

### 4. Production-country transformation

- Created a separate `Countries` table.
- Split multi-value production-country fields into individual rows while retaining the title ID.
- Standardized `United States of America` to `US`.
- Trimmed and cleaned country text.

## Data Model and Calculations

### Relationships

The documented model connects the title data to its related credits, genres, and countries:

- `titles[id]` to `credits[id]` - connects titles with actors, directors, and other contributors.
- `titles[id]` to `Genres[id]` - supports genre-level analysis.
- `titles[id]` to `Countries[id]` - supports production-country analysis.

The updated model allows title-level measures to respond to the people analysis.

### Calculated column

| Column | Logic |
|---|---|
| Rating Category | IMDb score below 5 = Poor; 5 to below 7 = Average; 7 to below 8.5 = Good; 8.5 and above = Excellent; missing score = Not Rated |

### Measures

| Measure | Purpose |
|---|---|
| Total Titles | Distinct count of titles |
| Total Movies | Distinct count of movie titles |
| Total TV Shows | Distinct count of TV show titles |
| Average IMDb Score | Average of available IMDb scores |
| Total IMDb Votes | Sum of available IMDb votes |
| Average Runtime | Average runtime across titles |
| Genre Titles | Distinct title count associated with each genre |
| Country Titles | Distinct title count associated with each production country |
| IMDb Votes Value | Title-level IMDb vote value used in the Top 10 Titles by IMDb Votes visual |

## Dashboard Pages

### Page 1 - Amazon Prime TV Shows and Movies Analysis

The first page focuses on the overall catalog. It includes six KPI cards, three slicers, and six analytical visuals.

**KPI cards**

| KPI | Displayed value |
|---|---:|
| Total Titles | 9,868 |
| Total Movies | 8,511 |
| Total TV Shows | 1,357 |
| Average IMDb Score | 5.98 |
| Total IMDb Votes | 75M |
| Average Runtime (mins) | 85.98 |

**Interactive slicers**

- Release Year - range slider.
- Content Type - `MOVIE` / `SHOW` selection.
- Production Countries - dropdown filter.

**Analytical visuals**

- Titles released over year.
- Movies vs. TV shows.
- IMDb rating distribution.
- Top 8 genres by number of titles.
- Top 10 titles by IMDb votes.
- Top 10 production countries by number of titles.

### Page 2 - Amazon Prime: Talents & Credits

The second page focuses on people associated with the catalog. It includes four KPI cards, interactive filters, actor and director rankings, and a contributor table.

**KPI cards**

| KPI | Displayed value |
|---|---:|
| Total Titles | 9,868 |
| Total Movies | 8,511 |
| Total TV Shows | 1,357 |
| Average IMDb Score | 5.98 |

**Filters and visuals**

- Release Year, Content Type, and Production Countries filters.
- Top 10 Actors by number of titles, using the `ACTOR` role filter.
- Top 10 Directors by number of titles, using the `DIRECTOR` role filter.
- Top 25 Contributors table with Name, Role, Total Titles, Total Movies, Total TV Shows, and Average IMDb Score.

## Key Findings

- The cleaned catalog contains 9,868 unique titles: 8,511 movies and 1,357 TV shows. Movies make up the larger share of the analyzed catalog.
- The release-year distribution rises sharply in the later years represented in the dataset.
- The Average IMDb rating category has the largest displayed count, followed by Good and Poor. Excellent accounts for a smaller group, while Not Rated represents titles without an available IMDb score.
- Drama is the largest genre association in the displayed Top 8, followed by Comedy.
- The US leads the displayed production-country ranking. India, the UK, Canada, and other countries are also represented.
- The Top 10 IMDb-vote visual highlights titles with high vote counts; the documented leaders include *Titanic* and *The Usual Suspects*.
- In the people analysis, the leading displayed actor is associated with approximately 49 titles, while the leading displayed director is associated with approximately 38 titles.
- The contributor table adds role-level detail and shows whether contributors are associated with movies, TV shows, or both.

## Interpretation Notes

- The release-year visual represents the year a title was released, not the date it was added to Prime Video.
- Genre totals are not mutually exclusive because a title can belong to more than one genre.
- Production-country totals are not mutually exclusive because a title can have more than one production country.
- IMDb vote counts are an external engagement indicator and should not be interpreted as Prime Video viewing counts.
- Missing values were retained where appropriate; they should not automatically be interpreted as zero.

## Project Links

- [Power BI Dashboard](https://drive.google.com/file/d/1uGSeZjYJv4qQu8C6h8oRYoWREuonc9jm/view?usp=sharing)
- [Video Walkthrough](https://drive.google.com/file/d/1wbVJpODVC8uk0Xv1nDe2ULLSSu7J6AcV/view?usp=sharing)

## Conclusion

This project demonstrates an end-to-end Power BI workflow: importing raw CSV data, diagnosing and resolving a parsing issue, removing duplicate records, transforming multi-value fields, creating model relationships and calculations, and presenting the results through a two-page interactive dashboard. The report combines catalog analysis with people and credits analysis to provide a structured view of the titles and contributors represented in the datasets.
