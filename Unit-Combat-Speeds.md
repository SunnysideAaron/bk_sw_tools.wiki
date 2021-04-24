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

[[/images/unit_combat_speeds.jpg]]