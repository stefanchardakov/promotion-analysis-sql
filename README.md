# Did the promotion work? Grocery promotion effectiveness

**Question:** how much do price cuts, displays and features add to sales, and which price cuts cost revenue?

This repository holds the method and code. Results and charts are not published here; run the code on your own copy of the data to produce them.

## Method
1. SQL (DuckDB) builds a star schema and labels each store-product-week with a promotion type.
2. **Baseline** = average units in non-promoted weeks over the previous 13 weeks, same store and product, at least 4 such weeks.
3. **Uplift** = total units / total baseline units - 1.
4. 95% intervals come from resampling stores 2,000 times.

A check in `sql/05_checks.sql` applies the baseline to non-promoted weeks, to show how far it is from actual sales when nothing is promoted.

## Limits
- This is association, not proof. Retailers choose when to promote, often around expected demand.
- No cost data, so nothing here is about profit.
- Stockpiling (sales borrowed from later weeks) and switching from other products are not measured.
- "Display only" and "Feature only" weeks often carry a price reduction too, so their uplift is not from visibility alone.
- Stock-outs cannot be seen. The data is old and from the United States.

## Run it
The data is not included. Download "Breakfast at the Frat" from [dunnhumby Source Files](https://www.dunnhumby.com/source-files/) and unzip it.

```
pip install -r requirements.txt
python src/prepare.py "path/to/dunnhumby - Breakfast at the Frat.xlsx"
python src/run.py
python -m pytest
```

## Layout
`sql/` model, baseline, analysis and checks · `src/` run scripts · `tests/` baseline tests · `outputs/` and `images/` are created when you run it · `powerbi/` measures and build steps · `docs/` data dictionary · [`decisions.md`](decisions.md) choices made

## Data and licence
Source: dunnhumby, Breakfast at the Frat, © dunnhumby. All rights in the data remain with dunnhumby. No data or results are included here.
The MIT licence covers the code only.
