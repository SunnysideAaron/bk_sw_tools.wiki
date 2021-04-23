## Table of Contents  
* [Raw SQL Reports](#Raw-SQL-Reports)
* [[Rune Management|Rune-Management]]
* [[Speed Charts|Speed-Charts]]
* [Speed Charts](#Speed-Charts)
* [[Unit Combat Speeds|Unit-Combat-Speeds]]
* [Unit Combat Speeds](#Unit-Combat-Speeds)
* [Tier Lists](#Tier-Lists)
* [[Artifact Management|Artifact-Management]]
* [Artifact Management](#Artifact-Management)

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

## Speed Charts
If you want a deeper understanding of pvp speed tuning then you owe it to yourself to watch [How to Speed Tune + What are Ticks?](https://www.youtube.com/watch?v=4Tier_Tujwc&t=269s) by Xennial Gaming. Then check out the spreadsheet \bk_sw_tools-[version]\output\xlsx_reports\speed_charts.xlsx

**Section 1: Combat speed formula**

Lists some common attack bar boosters and a few other example units. Use the white cells to play around with values and see how it affects combat speed. See how the same runes on different units results in different combat speeds. Notice how speed lead and speed totem effect units differently based on their base speed. Then notice the changes in ticks in section 2.

**Section 2: Atk bar % @ tick**

Highlights which tick the unit will reach 100% attack bar and how much overflow it has when it does.

**Section 3: Atk bar % @ tick for a given combat speed**

A handy chart that highlights attack bar % at different speeds for different ticks. Common attack bar booster needs of 100%, 80%, 75%, 70%, and 50% are marked off. Very handy to tell you what speeds to target based on the ticks you want to play in.

**Section 4: Rune speed needed for a combat speed**

A simple calculator for working backwards from combat speed.

## Unit Combat Speeds
Will help speed tune your entire unit box. It is based on the premise that you will usually want to speed tune in the following order: Absolute max speed (Triton, Triana, etc.) > Atk Bar Boosters > Buffers > Strippers > Debuffers > Damage Dealers. Of course every unit, rune build, and team is unique. Use your own strategy and judgement.
1. **Optional** Set your [[settings|settings]] for your units. Don't forget to save the data to the database. In \bk_sw_tools-[version]/input/settings/s_other.xlsx. The s_player_unit sheet.  columns:
    - use_for_gwo
    - use_for_gwd
    - use_for_rta
    - spd_tune_max
    - spd_tune_atk_bar
    - spd_tune_buffer
    - spd_tune_strip
    - spd_tune_debuff
    - spd_tune_dmg
2. Update unit_combat_speeds with your units and settings
    - `python bk_sw_tools.py --script output/xlsx_reports/unit_combat_speeds.py`
    - Pulls in all monsters >= 35. 
    - Default sort is base_spd + rune_spd. You might notice it's not sorted 100% by combat speed. 
3. Open the spreadsheet
    - \bk_sw_tools-[version]\output\xlsx_reports\unit_combat_speeds.xlsx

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

## Artifact Management
