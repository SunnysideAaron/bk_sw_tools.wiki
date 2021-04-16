If you aren't comfortable working with python / sql you can dump tables and views out to a .xlsx (spreadsheet) file. `\bk_sw_tools\output\data_dump.xlsx` A data dump is not necessary for other tools to work.

* All tables and views 
    * `python bk_sw_tools.py --xlsxdump %`
* All tables and views starting with "lt_"
    * `python bk_sw_tools.py --xlsxdump lt_%`
* A specific table named "s_player_unit"
    * `python bk_sw_tools.py --xlsxdump s_player_unit`