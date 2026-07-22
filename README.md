# Retail Sales Performance Power BI Report

Power BI report package for a retail sales analytics model. This folder contains model-ready CSV files, recommended relationships, DAX measures, a report specification, and a Power BI theme.

## Included Files

- `data/`: CSV files ready to import into Power BI
- `model/measures.dax`: DAX measures for core KPIs
- `model/model-notes.md`: relationship and modeling guidance
- `docs/report-spec.md`: report page layout and visual plan
- `theme.json`: report theme configuration

## Build In Power BI Desktop

1. Import the CSV files from `data/`.
2. Create relationships from `fact_orders` to `dim_customers` and `dim_products`.
3. Add the measures from `model/measures.dax`.
4. Import `theme.json`.
5. Build the pages described in `docs/report-spec.md`.

## Note

This repository contains the report assets and model design. A `.pbix` file should be created in Power BI Desktop from these files.
