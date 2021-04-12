1. Install Python.
    - As of 2021-02-23 bk_db_tools was written using Python 3.9.2. Other versions of 3.x probably work fine but haven't yet been tested.
1. [Download](https://github.com/SunnysideAaron/bk_sw_tools/releases) and install into your directory of choice.
1. Create and setup virtual environment
    1. Open Command Prompt and navigate to the installed folder.
        1. `cd INSTALL_PATH\bk_sw_tools`
    1. `py -m venv venv`
    1. `venv\Scripts\activate.bat`
    1. `pip install -r requirements.txt`



1. [Download](https://github.com/SunnysideAaron/bkdt_summoners_war/releases)
2. Load initial data into the db.
    - `python bk_db_tools.py --`
3. Load your [SWEX](https://github.com/Xzandro/sw-exporter) data into the database
    1. There are several different ways to get this file. Here are guides that you might find helpful:
        - [Reddit post about using BlueStacks to get SWEX](https://www.reddit.com/r/summonerswar/comments/lsiyr5/update_to_using_swex_with_bluestacks_to_get_json/)
            - [Update to BlueStacks post](https://www.reddit.com/r/summonerswar/comments/lsiyr5/update_to_using_swex_with_bluestacks_to_get_json/)
        - [Reddit post about SWEX](https://www.reddit.com/r/summonerswar/comments/cxwkav/summoners_war_exporter_swex_everything_you_need/)
        - [Seiishizo's guide to using NoxPlayer to get SWEX](https://www.youtube.com/watch?v=ATxsIAgQCj4&t=350s)
    2. Place your SWEX file into the `bk_db_tools-[version]\bkdt_summoners_war\input` directory
    3. `python bk_db_tools.py --script input/import_swex.py`
    4. Repeat this step when ever you want updated SWEX data.
4. You should now have a database with all kinds of wonderful data to play with! Different reports / functions are available. Perhaps start with [[Raw SQL Reports|SummoneRs-War:-Reports#raw-sql-reports]]



BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB



1. Install Python
    - As of 2021-02-23 bk_db_tools was written using Python 3.9.2. Other versions of 3.x probably work fine but haven't yet been tested.
2. Unzip bk_db_tools to your directory of choice.
    - Windows example: C:\Program Files\bk_db_tools-[version]
    - Mac example: ?
    - Linux example: ?
3. Install dependencies
    1. Open your command prompt
    2. Run command: ````pip install openpyxl````
        - used for reading and writing .xlsx files from python.
    3. Run command: ````pip install bottle````
        - optional, may be used as a website framework.
4. In your command prompt navigate to the directory you installed bk_db_tools
5. Verify installation.
    - Run command: ````C:\path\to\bk_db_tools-[version]>python bk_db_tools.py --help````

## Additional Tools
1. A spreadsheet tool is required. Some options:
    - Microsoft Excel
    - [OpenOffice](https://www.openoffice.org/)
    - Google Sheets is not recommended. Google Sheets is awesome but gives up the ghost on large data sets.
2. If you are a developer then you'll want a SQL editor. Personally I like [DB Browser for SQLite](https://sqlitebrowser.org/)
    - As of 2021-03 bk_db_tools is setup to work with SQLite but could be easily setup to work with any db. 