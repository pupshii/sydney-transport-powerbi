# Data

Put the CSVs the report was built from here: `fact_activity.csv`,
`dim_date.csv`, `dim_category.csv` and `dim_hour.csv`, exported from OzWatch
with `python -m app.export_powerbi`.

They hold hourly counts per category only (no vehicle, aircraft or personal
identifiers), so they are safe to publish. Column meanings are in OzWatch's
[docs/powerbi.md](https://github.com/pupshii/OzWatch/blob/main/docs/powerbi.md).
