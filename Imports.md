Most imports are done pre release for convenience to users during installation. Repeat any of these as needed to update specific data / tables.

## Table of Contents  
* [Lookup tables](#lookup-tables)
* [Other sql scripts](#Other-sql-scripts)
* [SWARFARM data](#SWARFARM-data)
* [SWEX data](#SWEX-data)

## Lookup tables
- all
  - `py bk_sw_tools.py --ic input/csv/lookup_tables`
- 1 file example
  - `py bk_sw_tools.py --ic input/csv/lookup_tables/lt_artifacts.csv`

## Other sql scripts
`python bk_sw_tools.py --executesql input/sql`

## [SWARFARM](https://swarfarm.com/) data
- `python bk_sw_tools.py --script input/import_swarfarm.py`
- Repeat this step when ever SummoneRs War changes units. etc. After [SWARFARM](https://swarfarm.com/) has been updated.

## [SWEX](https://github.com/Xzandro/sw-exporter) data
See [[Installation|Installation]] for how to update.