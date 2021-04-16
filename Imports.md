Most imports are done pre release to give an initial db. Repeat any of these as needed to update specific data / tables.

## Table of Contents  
* [Lookup tables](#lookup-tables)
* [Other sql scripts](#Other-sql-scripts)
* [SWARFARM data](#SWARFARM-data)
* [SWEXdata](#SWEX-data)
* [User settings tables](#User-settings-tables)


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

## User settings tables
- `python bk_sw_tools.py --importxlsx input/settings/s_artifact.xlsx`
  - This one has a lot of data and takes awhile. Be patient.
- `python bk_sw_tools.py --importxlsx input/settings/s_other.xlsx`
- `python bk_sw_tools.py --importxlsx input/settings/s_tier_list.xlsx`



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


## xlsx Importer
Works very similar to the [csv Importer](#csv-Importer) except:
* works on .xlsx files
* table names come from sheet names
* sheets that end in "_ignore" are ignored and do not create a table.
* columns that end in "_ignore" are ignored and do not create a table column.

Example call:
 
`python bk_db_tools.py --importxlsx input/settings_other.xlsx`

## xlsx Data Replace
A special script that replaces data in specific cells of a .xlsx file of the same name. Useful to create workbooks with formulas formating etc and overwrite the data from the database as needed. **[Warning about openpyxl limitations](#Warning-about-openpyxl-limitations)**
* lastRow is optional. If excluded, any remaining cells in row with data is deleted before being overwritten.
* lastColumn is optional. If excluded, columns deleted is determined by select statement.
* multiple sheets can be updated from the same file.

example file:

    from src.xlsx_data_replace import XlsxDataReplace
    
    class RuneManagement(XlsxDataReplace):
        dataSets = [
            {
                'sheetName':'inventory',
                'firstColumn':1,
                'firstRow':10,
                'lastRow':15,
                'sql':"""
                select sxr.slot_no
                , count(sxr.rune_id) as 'count'
                from swex_runes sxr 
                where sxr.occupied_id = 0
                and sxr.upgrade_curr >= 3
                group by sxr.slot_no
                order by sxr.slot_no;
                """
            },
        ]

Example call:
 
`python bk_db_tools.py -s output/xlsx_reports/rune_management.py`

## xlsx Dump
Dumps tables and views data out to a data dump xlsx file as separate sheets. Useful if users just want all the data in spreadsheet form. It's not recommended that users edit the dump file directly. They can reference it from their own sheets. Or copy the data manually. **[Warning about openpyxl limitations](#Warning-about-openpyxl-limitations)**

Example calls:
 
`python bk_db_tools.py --xlsxdump lt_unit_style`
* Dumps the lt_unit_style table.

`python bk_db_tools.py --xlsxdump lt_%`
* Dumps all tables and views that start with "lt_".

`python bk_db_tools.py --xlsxdump %`
* Dumps all tables and views.

## Additional Tools / Examples
### Importing from an API
Example file: summoners_war_0_1_0/input/swex/import_swarfarm.py

### Importing a JSON File
Example file: summoners_war_0_1_0/input/swex/import_swex.py

### Creating a web page
Creating websites are at the moment outside the scope of bk_db_tools. Occasionally spreadsheets just might not be the right tool for the job. See (FILL IN LINK WHEN CREATED) as an example of creating a very basic site using [Bottle](https://bottlepy.org/docs/dev/).