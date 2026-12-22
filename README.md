# Airbnb NYC: end-to-end Microsoft Fabric project

An end-to-end data engineering project on Microsoft Fabric. It ingests the Inside Airbnb New York City snapshot, cleans it through a medallion architecture, models it as a star schema, and serves it through a Direct Lake semantic model and a Power BI report. A single pipeline orchestrates every step and stops if a data quality check fails.

![Report preview](docs/images/report_home.png)
<!-- TODO: add a screenshot of the report landing page -->

## At a glance

| | |
|---|---|
| Source | Inside Airbnb, New York City, snapshot of 14 Sep 2026 |
| Volume | 29,918 listings, 16,148 hosts, about 11M calendar rows, about 983K reviews |
| Platform | Microsoft Fabric: Lakehouse, Dataflow Gen2, Data Pipeline, Notebook, Direct Lake semantic model |
| Report | 4 analytical pages [TODO: add "plus a landing page" if built] |
| Full pipeline run | [TODO: total duration from the Monitor hub] |

## Architecture

```mermaid
flowchart LR
  A[Inside Airbnb files] --> B[Copy job]
  B --> C[(Bronze tables)]
  C --> D[Dataflow Gen2: Bronze_to_Silver]
  D --> E[(Silver tables)]
  E --> F[7 Dataflow Gen2: dimensions and facts]
  F --> G[(Gold star schema)]
  G --> H[Data quality notebook]
  H --> I[Direct Lake semantic model]
  I --> J[Power BI report]
```

| Layer | What happens | Fabric item |
|---|---|---|
| Bronze | Raw files copied to tables unchanged, with `scrape_date` and `source_file` audit columns. Everything stays as text. | Copy job |
| Silver | Types fixed, prices parsed, whitespace and text cleaned, "Unknown" placeholders for missing text. | Dataflow Gen2 (`Bronze_to_Silver`) |
| Gold | Star schema, one Dataflow Gen2 per table (7 in total). | `df_dim_*`, `df_fact_*` |
| Quality gate | Validation checks across every Gold table. A failure stops the pipeline before the model refresh. | Notebook (`nb_dq_gold_checks`) |
| Serving | Direct Lake semantic model with a dedicated `_Measures` table. | `airbnb_semantic_model` |

## Pipeline

`pl_airbnb_nyc_end_to_end` runs the whole chain:

1. Copy job loads the files into the Bronze tables.
2. `Bronze_to_Silver` cleans the four tables.
3. Dimension dataflows run, and `df_dim_listing` waits for `df_dim_neighbourhood`.
4. Fact dataflows start only after every dimension has succeeded.
5. The data quality notebook runs its checks. Failures raise an error, and the semantic model refresh is skipped.
6. The semantic model refresh reframes the model onto the new Gold data.

![Pipeline](docs/images/pipeline.png)
<!-- TODO: screenshot of the pipeline canvas -->
![Monitor run](docs/images/pipeline_run.png)
<!-- TODO: screenshot of a successful run in the Monitor hub, with durations -->

## Data model

```mermaid
erDiagram
  dim_host ||--o{ dim_listing : host_id
  dim_neighbourhood ||--o{ dim_listing : neighbourhood_key
  dim_listing ||--o{ fact_listing : listing_id
  dim_listing ||--o{ fact_calendar : listing_id
  dim_listing ||--o{ fact_reviews : listing_id
  dim_date ||--o{ fact_calendar : date_key
  dim_date ||--o{ fact_reviews : date_key
```

| Table | Grain |
|---|---|
| `fact_calendar` | one row per listing per day |
| `fact_reviews` | one row per review |
| `fact_listing` | one row per listing per scrape (snapshot measures such as price, rating, revenue estimate) |
| `dim_listing`, `dim_host`, `dim_neighbourhood`, `dim_date` | one row per listing, host, borough + neighbourhood pair, and day |

## Design decisions

- **Surrogate key on neighbourhoods.** Neighbourhood names repeat across boroughs, so the key is the borough + neighbourhood pair.
- **Hosts deduplicated into one row.** Host attributes repeat on every listing a host owns.
- **Snapshot measures kept out of `dim_listing`.** Price, rating and review counts live in `fact_listing`, so a second snapshot needs no redesign.
- **Large IDs handled as 64-bit integers.** Review IDs have 19 digits and would lose precision as decimals.
- **Bronze stays raw.** Multiline review text is read with quote and escape handling, and all type conversion happens in Silver.
- **Availability is a 1/0 flag, and the report calls it "unavailable rate".** The source cannot separate booked nights from nights blocked by the host, so it is not presented as occupancy.
- **Direct Lake over Gold.** No data copy into the model. The refresh activity reframes it.
- **Measures in one `_Measures` table**, grouped into display folders (listings, hosts, pricing, revenue, stay rules, availability, reviews, time intelligence).

## Data quality

`nb_dq_gold_checks` runs 30+ checks: empty tables, duplicate and null keys, date gaps, fact grain, orphaned relationships, and value ranges. Checks are either FAIL (stops the pipeline) or WARN (logged). Each run is appended to `dbo.dq_results` as an audit trail.

[TODO: list 2-3 real issues the checks or your own investigation found, and how you handled each. Examples to verify first: extreme nightly prices pulling the average ($310) far above the median ($182), hosts with $0 estimated revenue, host names shared by different hosts.]

## Report

| Page | Question it answers |
|---|---|
| Market Overview | How big is the market, and where is it concentrated? |
| Pricing & Revenue | What do guests pay, and what do listings earn? |
| Hosts & Supply | Who manages the listings, and how professional is the market? |
| Availability & Reviews | When are nights taken, and how is guest activity changing? |

![Market Overview](docs/images/page1.png)
<!-- TODO: add one screenshot per page -->

## Limitations

- One snapshot only, so there is no history of price or availability.
- The calendar covers the next 12 months, so availability is forward-looking.
- Review dates are posting dates, not stay dates, and only cover listings that are still active.
- Estimated revenue is Inside Airbnb's model estimate, not actual bookings.

## Possible next steps

- Load a second snapshot to add incremental loading and SCD Type 2 on listings and hosts.
- Move the heaviest transformation (`fact_calendar`) to a PySpark notebook.
- Deploy through Fabric deployment pipelines with dev and prod workspaces.

## Repository layout

[TODO: paste the top-level folders that Fabric creates after the Git sync, for example `Airbnb_LH.Lakehouse`, `pl_airbnb_nyc_end_to_end.DataPipeline`, `airbnb_semantic_model.SemanticModel`.]

## Data source and credit

Data from [Inside Airbnb](https://insideairbnb.com/get-the-data/), New York City, scraped 14 September 2026. Used under Inside Airbnb's published data license; attribution is required. Check the current terms on their data policies page.

## Author

Mohamed Ashraf, Data Engineer. [TODO: LinkedIn and email]
