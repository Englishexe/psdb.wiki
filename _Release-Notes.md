On this page:
- [Release Notes](#release-notes)
    - [Latest release note](#v014-alpha)
- [Table](#table)

# Release Notes:
Once major version 1 releases these will be removed and organised
#### <u>V0.1-alpha</u>
```diff
+ Initialisation
+ Networking 
+ Basic scripting
```
#### <u>V0.1.2-alpha</u>
```diff
--- Following SEMVER
-   Removed 'rawurl'
+   Added copyright to 3-5
+   Added module sys
-   Removed copyright box
--- Moved copyright
+   Main.py runs when pythondatabase.py is run incorrectly
--- Fixed version checking
+   Prefixes added
---- Removed random comments
-   Removed PSDB.settings
```
#### <u>V0.1.3-alpha</u>
```diff
-   Removed random comments
--- Improved documentation
+   Added PSDBargs function
--- Cleaned header of pythondatabase.py
-   Removed .gitignore
```
#### <u>V0.1.4-alpha</u>
```diff
--- Fixed formatting error in docs (old)
-   Removed automatic main.py execution
-   Removed dir (not used)
+   Added "wrong execution" detection
+   Added psdbnet function (Deals with network requests)
-   Omitted prefixes (Still see some? Report it in issues)
--- Terminal simplified
--- Transitioned to using psdbnet
-   Omitted networking setting, maybe a future update
--- bypassconfirmation --> NoInput (Removes input dialogs)
+   dbcreate function
+   The great declutter, unlike my room I have removed everything useless
-   Remove most prints (Uses psdbp)
+   Added HideNetworking
--- debugging --> debug
-   Removed exampledatabase.psdb, useless + more clutter
-   Removed psdbargs
-   Removed sys
+   Added heavy optimization resulting in faster speeds
+   Added Dump, outputs advanced information on an error
+   Error Codes (Scroll up)
-   Deprecated createdb() - create()
```
#### <u>V0.1.5-alpha</u>
```diff
-   Removed createdb
--- Renamed functions to python standard (word1_word2)

```
# Table
| Version | Notes | Main Features | More |
| ------------- | ------------- | ------------- | ------------- |
| 0.1-a | `Not Stable` | PSDB start up | -
| 0.1.2-a | `Not Working` | SEMVER | -
| 0.1.3-a | `Not Working` | Clean up | -
| 0.1.4-a | `Not Working` | Multiple features | -
| 0.1.5-a | `Working` | Major database work | Last release
