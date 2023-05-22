# Creating script mod
## Creating workshop item
- Open game 
- Workshop
- Your items
- (+) create new item
- select type: script
- select .png thumbnail image, name and description .txt file

## Mod sctructure
- Find your mod in C:\Program Files (x86)\Steam\steamapps\common\SovietRepublic\media_soviet\workshop_wip
- Paste "C:\Program Files (x86)\Steam\steamapps\common\SovietRepublic\media_soviet\scripts\SOVIETInstructions.txt" file to your mod folder\include
- Add script files with .txt extension to main folder. Eg: "myScript.txt", "myScriptCancel.txt". All script files must contain `main` function and reference sovietInstructions with:
```
include("include/SOVIETInstructions.txt");
```
- Optionally for each script add thumbnail image with same name as script: "myScript.png", "myScriptCancel.png"
- in workshopconfig.ini reference all scripts:
```
$OBJECT_SCRIPT myScript "My script in game tooltip description"
$OBJECT_SCRIPT myScriptCancel "My script cancel in game tooltip description"
```
- Change visibility of workshop item
- Save changes

# Tips
## Notepad++ highlights
- Download [notepad++](https://notepad-plus-plus.org/downloads/)
- Tab syntax/user defined/define language.../import
- select "C:\Program Files (x86)\Steam\steamapps\common\SovietRepublic\media_soviet\scripts\notepad++pyrois.xml" or
- "C:\Program Files (x86)\Steam\steamapps\common\SovietRepublic\media_soviet\scripts\notepad++pyrois_black.xml"
- tab syntax/Pyrois
- Enjoy colored syntax of your script
## Definitions files
You can move definitions of functions, structs and variables to different files to make them more readable. Keep in mind all files use same namespace so don't overwrite existing names.
Reference your file with:
```
include("include/declarations.txt");
```
## Game constants.
To use game constants included in SOVIETInstructions.txt you must explicitiely call function 
```
InitConstants();
```
Due to fact that this language doesn't support C-like constans, all of them are variables that need setup.
## User defined structs
When declaring custom struct you must declare struct index. Indexes from 100 to 105 are used but you can use indexes higher, starting from 106.
## Debugging
For this moment only method for debugging is adding Window_ShowText. You can sreamline your work a bit using fact that this language is interpreted so you don't have to close game. Just save .txt file and run script in game again.
## Licence
To avoid any frictions in community please add to your code permissive licence like MIT. Just copy this file and add to mod files [licence.txt](https://github.com/chalwachalwa/Aerial-delivery---pyrois-script/blob/master/license.txt) . Don't be cosmonaut ;P