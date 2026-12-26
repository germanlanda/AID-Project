# IMDb Data Warehouse

[![Tests](https://github.com/germanlanda/AID-Project/actions/workflows/tests.yml/badge.svg)](https://github.com/germanlanda/AID-Project/actions/workflows/tests.yml)

A dimensional data warehouse built from the public IMDb datasets with **Python and SQL**. It loads **11.5 million titles** and **44.7 million credits** into a validated SQLite database and answers 16 analytical queries about releases, ratings, genres, directors and series.

![Mean and median runtime by decade](media/1_runtime_evolution.png)

*One record explains the peak on the left: a single series listed at 3,692,080 minutes accounts for 76% of all known series runtime of the 2000s. The pipeline keeps the source value and reports the median next to the mean.*

## Highlights

- **Fact constellation**: three fact tables that share year, title type, audience and genre dimensions.
- **Many-to-many relationships** solved with bridge tables: title to genre, and title to person and role.
- **Low-memory ETL**: large files are read in streaming passes, including a source file with 103 million rows.
- **Safe publication**: data is loaded into a temporary database, validated, and only then replaces the previous one.
- **49 automated tests** covering transformations, constraints, queries and failure recovery, run by GitHub Actions on every change.

| Loaded data | Rows |
| --- | ---: |
| Titles | 11,518,166 |
| Rated titles | 1,737,766 |
| People | 3,747,742 |
| Director, writer and actor credits | 44,730,443 |
| Episodes linked to their series | 8,780,642 |

*IMDb files downloaded on 30 November 2026.*

## How it works

```mermaid
flowchart LR
    A[IMDb TSV files] --> B[ETL in Python<br/>clean, validate, normalise]
    B --> C[Refined CSV files]
    C --> D[(SQLite warehouse<br/>keys and constraints)]
    D --> E[16 SQL queries]
    E --> F[Figures and report]
```

The full schema is in [`sql/warehouse_schema.sql`](sql/warehouse_schema.sql), with a [model diagram](media/dimensional_model.svg).

## Some findings

- Only **15.1%** of titles have a rating. Coverage goes from 54.4% for movies to 10.2% for TV episodes.
- A minimum of 1,000 votes **raises** the average rating of movies from the 1960s (6.02 to 6.60) but **lowers** it for the 2010s (6.22 to 6.07).
- TV episodes made up **76%** of the recorded catalogue at the end of 2025.

![Movie ratings by release decade](media/8_movie_ratings_by_decade.png)

These results describe the titles recorded by IMDb, not all film and television production. All queries and their limitations are in [`docs/Data_Analysis.md`](docs/Data_Analysis.md).

## Run it

**Tests only** (no data needed). Requires Python 3.11+ and SQLite 3.37+:

```bash
python -m pip install matplotlib
python -m unittest discover -s tests
```

**Full pipeline.** It takes about 20 minutes and several gigabytes of disk space.

1. Download these files from [datasets.imdbws.com](https://datasets.imdbws.com/) and decompress them into `data/raw/`, so that each one is a file such as `data/raw/title.basics.tsv`:
   `title.basics`, `title.ratings`, `title.crew`, `title.episode`, `title.principals`, `name.basics`
2. Build and query the warehouse:

```bash
python -m scripts.refine_dataset
python -m scripts.build_warehouse
python -m scripts.run_queries
```

IMDb updates its files daily, so your figures will differ from the ones above. The ETL also records the download date of each source: set it with the `--download-date` options of `refine_dataset` (see `--help`).

## Project structure

| Path | Content |
| --- | --- |
| `scripts/` | ETL, warehouse loading, queries and figures |
| `sql/` | Database schema |
| `tests/` | Automated tests |
| `docs/` | Results and model source |
| `media/` | Figures and model diagram |
| `REPORT.md` | Full academic report: design decisions, data quality and discussion |

## Team and my contribution

Team project by four students for the Data Analysis and Integration course at the Faculty of Engineering of the University of Porto (FEUP), 2026: António Queirós, Germán Landa, Lucas Greco and Luís Fiunte.

**My part (Germán Landa):**

- ETL for directors, writers, top-billed cast, seasons and episodes, with their tests.
- Warehouse tables for people, credits and episodes.
- Queries on credits and series structure.
- Critical discussion and conclusion of the report.

## Data source

Information courtesy of IMDb (https://www.imdb.com). Used with permission.

The data comes from the [IMDb Non-Commercial Datasets](https://developer.imdb.com/non-commercial-datasets/) and is subject to their terms of use. The original files are not included in this repository.
