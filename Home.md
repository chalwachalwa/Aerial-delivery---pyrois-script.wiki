`Work in Progress !!!!`

`Current sources:`
`https://web.archive.org/web/20180709234014/http://colddarksoftware.eu/pyroisscript/documentation_pyrois/`
`https://store.steampowered.com/app/692170/Virtual_Robots__Robot_programming_simulator/`
`Scripts in workshop

`Part 1 - syntax`

`Comments:`
`// - comment line`

`Operatorts:`
`: - declaring type of argument in function`
`= - assign	`
`+ - add`
`- - substract`
`* - multiply`
`/ - divide`
`% - modulo`
`^ - power`
`& - logic AND`
`| - logic OR`
`! - logic NOT`
`< - greater `
`> - lower`
`? - equal`
`( ) - bracket for math operation priority`
`[ ] - value at index of array`
`{ } - inside of code structure`
`, - double type decimal part separator`
`; - end of line `
`. - struct value/function getter`

`Delimiters:`
`"" - string`
`'' - char`


`Definitions:`
`All definitions are global in scope of running script. `
`Before mentioning some entity in code it must be declared in lines before (up).`
`Parameter names in functions are colliding with names of variables do not use same names.`


`include - use all entities declared in this file`
	`include("include/SOVIETInstructions.txt");`

`defineVariable`
	`defineVariable(Building, _building); `
	`defineVariable(int, _vehicleIndex);`
	
`defineArray`
	`defineArray(Plane[20], _planes);`
	`defineArray(int[64], _numbers);`
	
`defineInstruction`
`defineStruct`
`defineFunction`
`defineStructVariable`
`defineStructArray`
`defineStructInstruction`

`if`
`elseif`
`else`
`for`
`while`
`return`
`returnVoid`
`main`


`types:`
`void`
`char`
`int`
`float`
`vec2`
`vec3`
`vec4`
`mat2x2`
`mat3x3`
`mat4x4`
`string`

`Part 2 - API`

`"C:\Program Files (x86)\Steam\steamapps\common\SovietRepublic\media_soviet\scripts\SOVIETInstructions.txt"`

`Part 3 - debugging and tricks`

`Notepad++ syntax coloring:`
`"C:\Program Files (x86)\Steam\steamapps\common\SovietRepublic\media_soviet\scripts\notepad++pyrois.xml"`

