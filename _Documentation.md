On this page:
- [Introduction](#introduction-to-psdb)
    - [Modules](#modules)
    - [Database Layout](#database-layout)
- [Using PSDB](#using-psdb)
    - [Customising PSDB](#customising-psdb)
    - [PSDB Databases](#psdb-databases)
    - [Debugging & Error Codes](#0-debugging--error-codes)

# Introduction to PSDB
Python Simple Database is a Python module that allows data to be stored safely without complication, it requires no knowledge except basic Python skills, PSDB does all the heavy lifting while keeping it human-readable.

### <u>Modules:</u>
Modules marked with * are pre-installed
```
os*
time*
requests
```
To install a module run `pip install requests` or use your corrisponding package manager.
### <u>Database layout:</u>
This is the basic format PSDB follows when creating a database.\
⚠️ This is due to change ⚠️
```
database description,type(s),creator,v,cv,
{object_name
varible_name varible_value
}
```
| Name | About | Can be blank? | More |
| ------------- | ------------- | ------------- | ------------- |
| database description | (Optional) Description for databases | `True` |  |
|'type(s)' | Not used | `True` |  |
|'creator' | (Optional) Database creator | `True` |
| v | Version number | `False` |  |
| cv | Current version number | `False` | Not used |
| object_name | Object name | `False` |  |
| variable_name | Variable name | `False` |  |
| variable_value | Variable Value | `False` |  |

# Using PSDB
Initializing PSDB is most likely the simplest thing you will do when using PSDB, to properly initialise you need 3 lines of code, it is best to do this before your main script starts as it may take a few seconds to initialise.
```py
import pythondatabase
pythondatabase.settings(True, True)
pythondatabase.start()
```
| Full Command | About | Arguments | Required? |
| ------------- | ------------- | ------------- | ------------- |
| `import pythonsimpledatabase` | Load pythonsimpledatabase into your global NS | | `True` |
| `pythondatabase.settings(True, True)` | Configure PSDB to your needs | [More](#customising-psdb) | `False` |
| `pythondatabase.start()` | Initalises PSDB fully | None | `True` |


### <u>Customising PSDB</u>
When creating PSDB I decided to keep the settings minimal, meaning there are 3 settings you can control, these are output, hide networking and debug. To change the first two settings use `pythonsimpledatabase.settings()` and pass in two arguments. Argument 0 is `HideNetworking` if `True` no networking alerts will appear looking nicer on small windows and keeping the terminal clear, if `False` (providing output is `True`) networking alerts will appear. Argument 1 is `output` this is a major setting as it controls all outputs to the terminal (depending on the type of output), if `True` an output will be printed to the terminal containing simple but important information, if `False` no output is printed excluding errors.
```py
import pythonsimpledatabase
pythonsimpledatabase.settings(True, True)
```
For more advanced users you can use `pythonsimpledatabase.debug()` to have extra information. This is useful for debugging yourself and checking what is happening in PSDB. `Warning: your terminal does become a lot more cluttered and PSDB slows.`
```py
import pythonsimpledatabase
pythonsimpledatabase.setdebug(True)
```
| Position(0-1) | Setting | Description |
| ------------- | ------------- | ------------- |
| 0 | HideNetworking  | If `True` no networking URLs will appear |
| 1 | Output  | Disable and enable output |

| Position(0) | Setting | Description |
| ------------- | ------------- | ------------- |
| 0 | debug  | Disables and enables debugging |
### <u>PSDB Databases:</u>
Note: Added in 0.1.5-alpha
| Function | Description | Arguments |
| ------------- | ------------- | ------------- |
|.create()|Creates a database file|`name`, `creator`|
|.createdb()| Deprecated - ^ | `name`, `type(s)`, `creator` |
|.delete()|Deletes a database file|`name`, `force`|
|.add()|Adds an object in the specified database|`name`, `objectname`|
|.change()|Changes an object value in the specified database|`name`, `objectname`, `newobjectname`
|.addvalue()|Adds a value in the specified database|`name`, `valuename`, `value`
|.remove()|Removes an object from the specified database|`name`, `objectname`|
|.
<u>Functions used:</u>
```py
import pythonsimpledatabase
# *Initalisation here*
pythonsimpledatabase.create()
pythonsimpledatabase.delete()
pythonsimpledatabase.add()
pythonsimpledatabase.change()
pythonsimpledatabase.remove()
```
### 0. Debugging & Error Codes
[Issues page](https://github.com/Englishexe/psdb/issues)

### <u>Error Table:</u>
Whenever experiencing an error make an issue report to improve PSDB, and make sure to include the dump!
| Error # | severity (L/H) | Reason | Fix |
| ------------- | ------------- | ------------- | ------------- |
| 0 |  | Unknown error |  |
| 1 | HIGH | Failed to import modules | Read [The Basics](#1-the-basics) |
| 2 | LOW | Network did not return `200` | Reinstall PSDB |
| 3 | HIGH | Database directory not found | Make an [issue](https://github.com/Englishexe/psdb/issues) report |
| 4 | LOW | PSDB is not started properly | [How to use PSDB](#2-using-psdb) |
| 5 | LOW | Networking failed | Check internet connection or make a report |

**Dump:**\
When an error happens a long line of text is outputted below, this allows us to debug your error a lot faster as it contains vital information usually hidden from the user. This contains information from the version number to the CWD. When submitting an error please paste this text in (~ to ~) to speed up the debug process.
### <u>Dump table</u>
Table in order of output, other symbols are used to show the difference between sections
| Display | Name | Description |
| ------------- | ------------- | ------------- |
|0.1.4-alpha| v | Version number |
|`Long Link`| rawurl | The base URL for PSDB resources |
|True| HideNetworking | Setting (`True`/`False`) |
|True| output | Setting (`True`/`False`) |
|1| len(databases) | Number count of databases in memory |
|[`db1name`]| databases | A list of databases in memory |
|True| started | Setting (`True`/`False`) |
|True| debug | Setting (`True`/`False`) |
|C:\PSDB| maindir | Contains the home directory of PSDB |
|C:\PSDB\databases| os.getcwd() | The CWD |
|#1| num | Error code number |
|12|tm_hour|Time|
|0|tm_min|Time|
|0|tm_sec|Time|
|1|tm_mday|Date|
|9|tm_mon|Date|
|2023|tm_year|Date|
|<s>user</s>|<s>os.getlogin()</s>|<s>current signed-in user for directory checking</s>|
|200|.status_code|The response code of [google](https://www.google.com)|


[Home](_home)