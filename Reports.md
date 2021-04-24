## Table of Contents  
* [[Artifact Management|Artifact-Management]]
* [Raw SQL Reports](#Raw-SQL-Reports)
* [[Rune Management|Rune-Management]]
* [[Speed Charts|Speed-Charts]]
* [[Synergies|#Synergies]]
* [Tier Lists](#Tier-Lists)
* [[Unit Combat Speeds|Unit-Combat-Speeds]]

## Raw SQL Reports
The fastest way to get custom data pulls out of the database. Write a sql query, run a command, then get a spreadsheet file. 

* `python bk_sw_tools.py --executesql output/sql/broken_sets.sql`
    - Run 1 report.
* `python bk_sw_tools.py --executesql output/sql/`
    - Run all reports. Wait till you've set your initial [[settings|settings]] to run this.

Don't worry if you don't know how to write sql. Several have already been written:
* broken_sets.sql
* built_nat_3s_needing_skillups.sql
* missing_runes_and_artifacts.sql
* rune_inventory_by_set.sql
* rune_inventory_by_set_and_slot.sql
* rune_inventory_by_slot.sql
* rune_usage_trends_by_set.sql
* rune_usage_trends_by_slot_246.sql
* and others!

## Synergies
These reports help show synergies between different units in your box. Listings for leader skills, buffers and damage dealers.
- `python bk_sw_tools.py --script output/xlsx_reports/synergies_atk.py`
- `python bk_sw_tools.py --script output/xlsx_reports/synergies_def.py`
- `python bk_sw_tools.py --script output/xlsx_reports/synergies_spd.py`
- `python bk_sw_tools.py --script output/xlsx_reports/synergies_cri_rate.py`

## Tier Lists
Have you ever wanted to compare a tier list against your own unit box? A couple of tier lists have already been added. 
- [Guild PVP Tier List! by Xennial Gaming](https://www.youtube.com/watch?app=desktop&v=j8pk-kRZ21k)
- [RTA TIERLIST! Season 16 by Seiishizo](https://www.youtube.com/watch?v=HZ2P_oOrXHk)

Run `python bk_sw_tools.py --executesql output/sql/tier_list_monster_box.sql` to generate report: `\bk_sw_tools-[version]\output\settings\tier_list_monster_box.xlsx`

Adding new tier lists is easy and works similar to other [[settings|settings]].
1. In `\bk_sw_tools-[version]\input\settings\s_tier_list.xlsx`
    - Set up the the new tier list on sheets: s_tier_list, s_tier_list_content, and s_tier_list_ranks.
    - Set the load_units column to 1 in s_tier_list.
2. Save the spreadsheet and load into the database.
    - `python bk_sw_tools.py --importxlsx input/settings/s_tier_list.xlsx`
3. Close the s_tier_list.xlsx workbook.
4. Load units into the workbook for the new tier list.
    - `python bk_sw_tools.py --script input/settings/s_tier_list.py`
5. In s_tier_list.xlsx edit the s_tier_list_units sheet as appropriate for the list.
6. Turn off load_units column in s_tier_list.
7. Save your data back to the database.
    - `python bk_sw_tools.py --importxlsx input/settings/s_tier_list.xlsx`
