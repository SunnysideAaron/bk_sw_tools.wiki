Use this workbook to help manage your rune collection.

1. After updating your SWEX data
2. Run `python bk_sw_tools.py --script output/xlsx_reports/rune_management.py` to populate with your runes
3. Open `\bk_sw_tools-[version]\output\xlsx_reports\rune_management.xlsx`

Three sheets are included: [inventory](#inventory-sheet), [quality](#quality-sheet), and [gem grind](#gem-grind-sheet)

### inventory sheet
The inventory sheet is self explanatory. A quick little calculator can help you determine how many runes per slot, set, or set and slot to save. The other boxes will show you what kinds of runes you are using and where to either delete extras or focus on rolling more.

[[/images/rune_management_inventory_1.jpg]]

[[/images/rune_management_inventory_2.jpg]]

### quality sheet
The quality sheet is written around the ideas originally posted on Reddit "[Rune Upgrading](https://old.reddit.com/r/summonerswar/comments/dm4vow/rune_upgrading/)" by ArchonMal. His [flowchart](https://i.imgur.com/QX3o3of.png) will also be helpful.

1. Set your qualifiers at the top of the sheet. 
    - Efficiency has been added as an additional qualifier.
    - The qualifiers are _why_ you are keeping a rune. Any that don't meet at least 1 qualifier is trash.
2. The default sort order is by Efficiency. Improve runes from the top. Delete runes from the bottom.
3. When your inventory is too full, set your qualifiers higher. Then, delete more runes from the bottom of the list.

**Additional Notes**
- The "Legendary Reappraise" column marks any legendary runes that don't meet any qualifiers. Save them for reappraisal stones.
- The efficiency formula probably isn't "ideal". There are a few different ones in use by different applications and websites. I couldn't find any exact formulas and did my best. I realized the _exact_ formula doesn't matter. It's just a way to compare runes to each other. As long as it tells which runes to improve it will do the job. If you care to change it, the formula is stored in the swex_rune_efficiency view. The view is created in the import_swex.py file.

[[/images/rune_management_quality.jpg]]

### gem grind sheet
Helps you find which runes to gem and grind. 
1. Set your "Minimum Value To Keep"s at the top of the sheet. These values control which cells get highlighted below. The charts from [summonerswar.fandom.com](https://summonerswar.fandom.com/) can help you pick appropriate values. [Grindstone](https://summonerswar.fandom.com/wiki/Grindstone) and [Gems](https://summonerswar.fandom.com/wiki/Enchanted_Gem).
2. Any grindable sub effects that have no grinds are highlighted in red.
3. Any sub effect's grind that doesn't meet your "Minimum Value To Keep" is highlighted in yellow. Consider regrinding these.
4. Any sub effect's base value that doesn't meet your Gem "Minimum Value To Keep" is highlighted in yellow. This may be the effect to gem over. Or if already gemmed consider re-gemming.
5. The "Gem Count" column let's you know if a rune has been gemmed. filtering on this column can help you find runes that might need gemming
6. Like the quality sheet, runes are sorted by efficiency. Improve from the top and work your way down.

[[/images/rune_management_gem_grind.jpg]]