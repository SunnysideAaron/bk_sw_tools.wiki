These should be covered by the installation. Repeat any of these as needed to update specific data / tables.

## lookup tables
- all
  - `py bk_sw_tools.py --ic input/csv/lookup_tables`
- 1 file example
  - `py bk_sw_tools.py --ic input/csv/lookup_tables/lt_artifacts.csv`

## other sql scripts
`python bk_db_tools.py --executesql input/sql`

## [SWARFARM](https://swarfarm.com/) data
- `python bk_db_tools.py --script input/import_swarfarm.py`
- Repeat this step when ever SummoneRs War changes units. etc. After [SWARFARM](https://swarfarm.com/) has been updated.

## user settings tables
- `python bk_db_tools.py --importxlsx input/settings/s_artifact.xlsx`
  - This one has a lot of data and takes awhile. Be patient.
- `python bk_db_tools.py --importxlsx input/settings/s_other.xlsx`
- `python bk_db_tools.py --importxlsx input/settings/s_tier_list.xlsx`

## [SWEX](https://github.com/Xzandro/sw-exporter) data
See [[Installation|SummoneRs-War:-Installation]] for how to update.

## BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB

## Script Execution
Loads a python file/class and calls the run_script() method. Useful to reuse code / connections already included with bk_db_tools.

Example call:
 
`python bk_db_tools.py --script input/swex/import_swex.py`



## SqlFileExecuter class
loads a .sql file and runs the statements on the database. End statements with ";" to include multiple statements in the same file. SELECT statements export results to a xlsx (default) or csv file.

Example calls:
 
`python bk_db_tools.py --executesql input/sql/bdt_unit_priority.sql`

`python bk_db_tools.py --executesql output/sql/broken_sets.sql`

`python bk_db_tools.py --executesql output/sql/broken_sets.sql csv`