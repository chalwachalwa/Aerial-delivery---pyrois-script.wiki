# Pyrois script programming guide
** Work in Progress !!!! **


### Current sources:
- [Archived documentation page](https://web.archive.org/web/20180709234014/http://colddarksoftware.eu/pyroisscript/documentation_pyrois/)
- [Author's game using this scripts](https://store.steampowered.com/app/692170/Virtual_Robots__Robot_programming_simulator/)
### Scripts in workshop:
- [citizen's workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2707931810&searchtext=)
- [chalwa github](https://github.com/chalwachalwa)
- [robs github](https://github.com/robs74)

## Part 1 - Syntax

### Comments:
Comments may break lines of code between `)` of instruction and `{` of body. Try using comments in line above instructions like `if` or `while`.
- `//` - comment line

### Operatorts:
- `:` - declaring type of argument in function
- `=` -  assign. Can be used to implicitly parse eg. double to int
- `+` -  add
- `-` -  substract
- `*` -  multiply
- `/` -  divide
- `%` -  modulo
- `^` -  power
- `&` -  logic AND
- `|` -  logic OR
- `!` -  logic NOT
- `<` -  greater 
- `>` -  lower
- `?` -  equal
- `()` -  bracket for math operation priority
- `[]` - value at index of array
- `{}` -  inside of code structure
- `,` -  arguments separator
- `;` -  end of line 
- `.` -  struct value/function getter or float type decimal part separator

Examples:
- `if(_vehicleType ? VEHICLETYPE_SHIP)` - if vehicleType is ship
- `if(!(_buildingType ? BUILDINGTYPE_UNIVERSITY))` - if buildingType is NOT a university
- `result = (2 + 3) * 10;` - result will be 50
- `result = 31 % 5;` - result will be 1
- `percent = (29.0/100.0);` - result will be about 0.29

### Delimiters:
- `""` - string
- `''` - char

### Definitions:
All definitions are global in scope of running script. 
Before mentioning some entity in code it must be declared in lines before (up).
Parameter names in functions are colliding with names of variables do not use same names.

- `include` - use all entities declared in this file
    - `include("include/SOVIETInstructions.txt");`

- `defineVariable`
    - `defineVariable(Building, _building);` 
    - `defineVariable(int, _vehicleIndex);`
    
- `defineArray`
    - definition examples:
        - `defineArray(Plane[20], _planes);`
        - `defineArray(int[64], _numbers);`
    - invocation examples:
        - `_currentPlane = _planes[i];`
    
- `defineInstruction` - functions working as indirect reference to code in game ( API exposed by devs). They are not returning any value but they can pass value as reference arguments.
    - definition examples:
        - `defineInstruction(ScreenMark_ClearAll, 1015);` - arguments: name, ID
        - `defineInstruction(Window_OpenBuildingWindow, 1007, int);` - arguments: name, ID, argument 1 type
        - `defineInstruction(Objectives_CreateNewString, 1020, string, string);` - arguments: name, ID, argument 1 type, argument 2 type
    - invocation examples:
        - `ScreenMark_ClearAll();`
        - `Window_OpenBuildingWindow(_selectedBuilding);`
        - `Objectives_CreateNewString("Test window", "your test text");`
        
- `defineFunction` - subroutines or functions returning value. First argument is a Name of function, second returned type, then invocation arguments names prefixed with `type :`. Note that arguments names are in fact declared variables (global!) and they are colliding variables namespace.
    - definition examples:
        ```
        defineFunction(ResourcesGetFromEventType, float, int: typeOfEvent)
        {
            if(typeOfEvent ? 0)
            {
                _returnValue = _resources.eletronics;
            }
            elseif(typeOfEvent ? 1)
            {
                _returnValue = _resources.mcomponents;
            }
            //...
            return(_returnValue);
        }
        
        defineFunction(InitScriptConstants, void)
        {
            UNKNOWN = 0;
            HEADING_BORDER = 1;
            HEADING_AIRPORT = 2;
            //...
            returnVoid();
        }
        ```
    - invocation examples:
        - `_resources = ResourcesGetFromEventType(_eventTypeId);`
        - `InitScriptConstants()`

- `defineStruct` - user defined type - basically container for data and related instructions. Fixed ID is a problematic "feature" of this language. I'm concerned if it will cause conficts between working scripts or updates of API.
    - definition examples:
        ```
        defineStruct(Resources, 104)
        {
            defineStructVariable(Resources, float, workers);
            defineStructVariable(Resources, float, eletric);
            defineStructVariable(Resources, float, vehicles);
            //...
            defineStructInstruction(Resources, GetFromBuilding, 50000, int);
        };
        defineStruct(StatRecord, 105)
        {
            //...
            defineStructArray(StatRecord, float[16], Tourism_SpendUSD);
            defineStructInstruction(StatRecord, GetPresent, 60000);
            defineStructInstruction(StatRecord, GetFromPresentToDate_DMY, 60001, int, int, int);
        };
        ```
    - invocation examples:
        ```
        _resources.GetFromBuilding(_buildingID);
        _workersInBuidling = _resources.workers;
        
        _record.GetPresent();
        _touristDollars = _record.Tourism_SpendUSD[0]; 
        ```

- `defineStructVariable` - same as defineStruct but inside struct. Arguments: struct name, type, name. Examples above.
- `defineStructArray` - same as defineArray but inside struct. Arguments: struct name, array type, name. Examples above.
- `defineStructInstruction` - same as defineInstruction but inside struct. Arguments: struct name, naem, ID, arg1 type, arg2 type... . Examples above.

### Statements
- `if`
- `elseif`
- `else`
- `for`
- `while`
- `return`
- `returnVoid`
- `main`

### types
- `void`
- `char`
- `int`
- `float`
- `vec2`
- `vec3`
- `vec4`
- `mat2x2`
- `mat3x3`
- `mat4x4`
- `string` - this is constant literal cannot be edited

## Part 2 - API
Soon

- "C:\Program Files (x86)\Steam\steamapps\common\SovietRepublic\media_soviet\scripts\SOVIETInstructions.txt"

## Part 3 - debugging and tricks
Soon

Notepad++ syntax coloring:
- "C:\Program Files (x86)\Steam\steamapps\common\SovietRepublic\media_soviet\scripts\notepad++pyrois.xml"

