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
- Paste "C:\Program Files (x86)\Steam\steamapps\common\SovietRepublic\media_soviet\scripts\SOVIETInstructions.txt" file to your mod folder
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