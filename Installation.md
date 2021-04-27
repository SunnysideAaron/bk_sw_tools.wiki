## CORE
1. Install [Python](https://www.python.org/downloads/).
    - Version Requirements
        - Python 3.9.2 (As of 2021-02-23 bk_db_tools was written using)
        - Python 3.8 (tested on)
        - Python 3.7 (probably works)
        - Python 3.6 (does not work)
    - WINDOWS 
        1. Google it.
    - LINUX
        1. Probably already installed. Verify version and add a few packages.
        1. `sudo apt install python3-pip`
        1. `sudo apt-get install python3-venv`
1. [Download](https://github.com/SunnysideAaron/bk_sw_tools/releases) and install into your directory of choice.
1. Create and setup virtual environment
    - WINDOWS
        1. Open Command Prompt and navigate to the installed folder.
            1. `cd [install path]\bk_sw_tools-[version]`
        1. `py -m venv venv`
        1. `venv\Scripts\activate.bat`
        1. `pip install -r requirements.txt`
    - LINUX
        1. `python3 -m venv venv`
        1. `source venv/bin/activate`
        1. `pip install -r requirements.txt`
1. Verify installation
    1. WINDOWS: `python bk_sw_tools.py --help`
    1. LINUX: `python3 bk_sw_tools.py --help`

## SWEX
Most reports will need your SWEX data imported into the database. If you are already using the rune optimizer follow the same steps.

1. There are several different ways to get this file. Here are guides that you might find helpful:
    - [Reddit post about using BlueStacks to get SWEX](https://www.reddit.com/r/summonerswar/comments/lsiyr5/update_to_using_swex_with_bluestacks_to_get_json/)
        - [Update to BlueStacks post](https://www.reddit.com/r/summonerswar/comments/lsiyr5/update_to_using_swex_with_bluestacks_to_get_json/)
    - [Reddit post about SWEX](https://www.reddit.com/r/summonerswar/comments/cxwkav/summoners_war_exporter_swex_everything_you_need/)
    - [Seiishizo's guide to using NoxPlayer to get SWEX](https://www.youtube.com/watch?v=ATxsIAgQCj4&t=350s)
1. Place your SWEX file into the `bk_sw_tools-[version]\input` directory
1. `python bk_sw_tools.py --script input/import_swex.py`

Repeat this step when ever you want updated SWEX data. You should now have a database with all kinds of wonderful data to play with! Perhaps start with [[Raw SQL Reports|reports#raw-sql-reports]]

## Launching
You will need to activate the virtual environment any time you want to use bk_sw_tools. `venv\Scripts\activate.bat`