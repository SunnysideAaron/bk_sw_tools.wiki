The artifact management tool is built around an idea. It is easier to find the right monster for a given artifact than it is to find the right artifact for a monster. I first got this idea from [Xennial Gaming](https://www.youtube.com/channel/UCRQroT_bbEmWhFI3_JVI7OQ) (Sorry I don't recall which exact video).

The artifact management tool is a little different than the other tools because it's built as some web pages instead of spreadsheets.

1. Set the priorities of your units. [[settings|settings]]
2. Launch the web server
    - `python bk_sw_tools.py -s website/server.py`
3. [http://localhost:8080/artifact_filter](http://localhost:8080/artifact_filter)
4. Use the filters to narrow down the list of artifacts or just click the "list" button for all
5. The "artifact management: list" page shows your artifacts sorted by the highest efficiency of it's sub effects. The sub effects of each artifact is also sorted by the sub effects efficiency.
6. Click "find units" for any artifact.
7. The "artifact management: units for an artifact" page:
    - lists all your units > 35 that can equip the artifact. 
    - Sorted by power-up level then unit priority. Priority is a sum of all the use_for_x columns in s_player_unit in s_other.xlsx
    - Skill formulas and descriptions are listed for each unit.
    - The artifact on the left is the one you are trying to find a placement for.
    - The artifact on the right is the currently equipped artifact.
8. Work down the list of units until you find a unit the artifact is an upgrade for.

[[/images/artifact_management_list.jpg]]

[[/images/artifact_management_units_for_an_artifact.jpg]]

There are three different artifact tier lists. They are set by managing \bk_sw_tools-[version]\input\settings\s_artifacts.xlsx. Similar to [[settings|settings]] and [Tier Lists](#Tier-Lists). A first pass has been attempted but they are sometimes incomplete or need work and should be adjusted per the users taste.

- s_artifact_sub
    - Tries to determine generally which sub effects are more useful than others. Of course each unit build is unique. Use your own judgment.
    - This is what is listed on the "artifact management: list" page
    - Originally from a video by [Seiishizo](https://www.youtube.com/channel/UCU1mNoQ2Uy3xH2r8du_-Gvg). The video is from from when artifacts first came out. Perhaps should be updated now that we've had some time to use them. By the way Seiishizo has a great [playlist all about artifacts](https://www.youtube.com/playlist?list=PLxl7iip-h8FGcjAUryw-VV5EFTaqqYf7H). You should check it out.
- s_artifact_pri_unit
    - Tries to determine how useful a primary effect (ATK, HP, DEF) might be for a unit. Again this is very broad. Use your own judgement.
    - This is listed on the "artifact management: units for an artifact" page next to the primary effect.
    - compare this to the skills and formulas to determine usefulness. Again, Every build is different.
- s_artifact_sub_unit
    - Tries to determine how useful a sub effect might be for a particular unit.
    - This is listed on the "artifact management: units for an artifact" page next to the sub effects efficiency

The original s_artifact_pri_unit and s_artifact_sub_unit data came from a spreadsheet I found on reddit. For the life of me I can't find it again. The name of the file was "SW Artifacts v2.0.xlsm" if anyone can find the source please let me know.