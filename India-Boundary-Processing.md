This should be enough to get doing, and keep you right but feel free to edit and annotate as required. 

# Setup

## Python

setup a virtual env

`pip install fiona`

`pip install requests`

## QGIS

### Adding a custom function to fix ID strings
All the layers that reference
- Add a layer
- Right click and select `Open Attribute Table`
- Click on the `Field Calculator` - an abacus in top row of buttons.
- Select Function Editor Tab
- Click `New file` and give it a name.
- C&P the following:
```
"""
Fix India IDs
"""

from qgis.core import *
from qgis.gui import *


@qgsfunction(args='auto', group='Custom')
def fix_india_id(id, feature, parent):
    """
    Fix "MS_FB" and "MS_FB_PARE fields in India
    """
    fixes = {
        'country:in/state:ct': 'country:in/state:cs',
        'country:in/state:ts': 'country:in/state:tg',
        'country:in/state:uk': 'country:in/state:ut',
        'country:in/state:od': 'country:in/state:or',
        'union-territory': 'territory'
    }
    for old, new in fixes.items():
        id = id.replace(old, new)

    return id
```
- Click `Load`
- Done.

## Git

Sticking `**/*-reconciled.csv` and `**/*-ur.*` in you .gitignore will make `git status` skip the processing files. 
 


# Workflow

### Create a new branch
`git checkout -b <state>-assembly`

Add it to column A here: https://docs.google.com/spreadsheets/d/1JCMZ2LSaLd92Yj2uQQzeHtIfTimd3f0hOpE-CgRmQao/edit#gid=0


### Grab the boundaries

`git checkout reconciling -- boundaries/build/<state>-ac`

`git reset HEAD .`

### Rename them so they're suffixed -ur
`rename -n 's/\./-ur\./' boundaries/build/<state>-ac/<state>-ac.*`

`rename 's/\./-ur\./' boundaries/build/<state>-ac/<state>-ac.*`

Or

`mv boundaries/build/delhi-ac/delhi-ac{,-ur}.cpg` for all file endings

### Fix the MS_FB/MS_FB_ID if *needed*
This will be for the Union Territories, Telangana, Uttarakhand, Odisha
- Open `boundaries/build/<state>-ac/<state>-ac-reconciled.csv` and `boundaries/build/<state>-ac/<state>-ur-ac.shp` in QGIS.
- In each Attibute table each:
    - Select: update field "MS_FB_PARE"
        `fix_india_ids("MS_FB_PARE")`
    - Select: update field "MS_FB"
        `fix_india_ids("MS_FB")`

### Get local names

cd boundaries/scripts

Run from within your venv:

`./add-hindi-names ../build/<state>/<state>-reconciled.csv ../build/<state>/<state>-ac.csv`

Get all missing local names in.

### Join local names and WIKIDATA ids to the Shapefile

`./join-csv-to-shp -d ../build/<state>/`


### Commits

There should be four commits for each set of boundaries:

|Commit Message|Commit files|
|--------------|------------|
|`Add csv for <state> assembly constituencies.`| `boundaries/build/<state>/<state>-ac.csv` |
|`Add shp for <state> assembly constituencies.`| `boundaries/build/<state>/<state>-ac.shp` `boundaries/build/<state>/<state>-ac.dbf` `boundaries/build/<state>/<state>-ac.shx` `boundaries/build/<state>/<state>-ac.cpg` `boundaries/build/<state>/<state>-ac.prj` etc etc etc|
|`Add licence for <state> assembly constituencies.`| `boundaries/build/<state>/<state>-ac-COPYRIGHT` |
|`Add metadata for <state> assembly constituencies.`| `boundaries/build/index.json` |


### Fix Geometries -> Don't worry about this! 

[commons boundaries rep](https://github.com/everypolitician/commons-boundaries)

use `$ ./check-shp path/to/shp` in `bin` to check validity.

