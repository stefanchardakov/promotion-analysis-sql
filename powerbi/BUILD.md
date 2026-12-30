# Building the report in Power BI Desktop (Windows)

## Open the saved report
`project/promo.pbip` holds the model, measures and three report pages. It contains no data.
1. Run `python src/run.py`.
2. Open `project/promo.pbip`, then Transform data > Edit parameters and set `DataFolder` to your `data/processed/powerbi/` folder, ending with a backslash.
3. Click Refresh.

## Or build it yourself
1. Run `python src/run.py`. The four model tables appear in `data/processed/powerbi/`.
2. Get data > Text/CSV, load all four. Check that upc and store_id are whole numbers and dates are dates.
3. Model view: relate fact_sales to dim_store (store_id), dim_product (upc), dim_date (week_end_date). One-to-many, single direction.
4. Add the measures from `measures.dax` and format the percentages.
5. Page 1 "Overview": Revenue, Unit Uplift %, Revenue Change % cards; clustered column by category and promo_type.
6. Page 2 "Products": table of description, discount, Unit Uplift %, Revenue Change %, filtered to Price cut only.
7. Page 3 "Stores": matrix of store_name by promo_type, sliced by segment.
8. Check: with no filters, figures must match the `outputs/uplift_by_type.csv` your own run produces for the same category and type.
9. Save screenshots to `images/`. Do not commit the .pbix with imported data unless the data terms allow it.
