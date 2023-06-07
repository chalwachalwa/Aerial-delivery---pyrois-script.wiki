API ( Application Programming Interface ) is a set of instructions, predefined structs and constants that are essential to communicate with game. They are the only game features exposed by developers to be manipulated by modders scripts. Most instructions are self explanatary, some needs comments about arguments usage, some needs further investigation and consulting with developers, marked as ??.
For explaining variables I will use C# methods named arguments style notation:  `meaningfullName:dataType` or just `dataType`
`bool` type means it is either 0 or 1 `int` type.
Keep in mind get instructions overwrite variable specified as instruction argument (they don't return value for `=` assignment).
# Gameplay properties

## Money
```
Money_SetRUB(int)
Money_SetUSD(int)
Money_GetRUB(int)
Money_GetUSD(int)
Money_AddRUB(int)
Money_AddUSD(int)
```
## Date
```
Date_GetCurrentDate_D365Y(day:int, year:int) // day from 0-364
Date_GetCurrentDate_DMY(day:int, month:int, year:int)
Date_SetCurrentDate_D365Y(day:int, year:int) // day from 0-364
```
## Notifications
```
Notification_CreateNewStringPic(caption:string, text:string, imageFileName: string, , positionInWorld: vec3) // imageFileName - relative path to .png notification thumbnail image
Notification_CreateNewLangIDPic(langId:int, textLangId:int, imageFileName:string, positionInWorld: vec3) // ?? it seems to have ability to use localised strings
```
## Border permissions
```
Permissions_BlueprintAllowUSD(allowBlueprintPurchase:bool, allowUseOfPurchasedBlueprints:bool, blueprintPurchasePriceMultiplier:float)
Permissions_BlueprintAllowRUB(allowBlueprintPurchase:bool, allowUseOfPurchasedBlueprints:bool, blueprintPurchasePriceMultiplier:float)
Permissions_ResourcesAllowPurchaseUSD(allowAutoBuy:bool, allowOnBorderBuy:bool, purchsePriceMultipplier:float)
Permissions_ResourcesAllowPurchaseRUB(allowAutoBuy:bool, allowOnBorderBuy:bool, purchsePriceMultipplier:float)
Permissions_ImmigrantAllowPurchaseUSD(allowImmigration:bool, immigranCostMultiplier:float)
Permissions_ImmigrantAllowPurchaseRUB(allowImmigration:bool, immigranCostMultiplier:float)
Permissions_ResourcesAllowSellUSD(allowSellingOnBorder:bool, allowSellingNewVehicles:bool, receiveMoneyWhenTrashing:bool ); // ?? receiveMoneyWhenTrashing - might be obsolete with trash update
Permissions_ResourcesAllowSellRUB(allowSellingOnBorder:bool, allowSellingNewVehicles:bool, receiveMoneyWhenTrashing:bool ); // ?? receiveMoneyWhenTrashing - might be obsolete with trash update
Permissions_VehicleAllowPurchaseUSD(road:bool, rail:bool, ships:bool,  airplanes+heli:bool, cabins:bool)
Permissions_VehicleAllowPurchaseRUB
```
# Map properties
```
Terrain_GetHeight(height:float, inputPosition:vec3) 
ScreenMark_Create(vec3) // creates small box indicating something on map
ScreenMark_ClearAll()
```
# Game window
```
Window_OpenBuildingWindow(buildingId:int)
Window_GetLastWindow(windowId:int) // get index of topmost window, or -1 if no windows are open
Window_SetWindowPosition(windowId:int, x:float, y:float)
Window_ShowText(string)
GetScreenSize(x:int, y:int)
```
# Coding utilities
```
inc(int) // increment by one - i++ statement 
dec(int) // increment - i-- statement 
value = sin(angleInRadians); 
value = cos(angleInRadians); 

Random(int) // get random int number from 0 to 2^15 (32768), use with `%` operator to get number from specified range 
```
# Script execution
```
scriptName argument must reference other script file in format `otherScriptName.txt`
Script_StartNew(scriptName:string)
Script_Exists(scriptName:string, char exists) // returns 0 or 1
Script_SetUpdateFrequency(instructionsPerSecond:int) // how many script instructions are executed per second <1, 10000>
Script_GetUpdateFrequency(instructionsPerSecond:int)
Script_ResetUpdateTime() // ?? in case of in-game performance heavy functions, you can use this instruction to reset the update time and execute these functions only once per frame. \\ Most likely waites with more processing for next frame.
Script_SetContinuous(bool) // scripts are by default not continuous, meaning they are deleted once they reach the last line. by setting this to 1, your script will reset after it reaches the last line
Script_DestroyByName(scriptName:string)
Script_ExecutionEntireAtOnce(bool) // like Script_SetContinuous but guarantee whole script will be executed every frame once.
Script_ExecutionEntireAtOnceCD(seconds:float) // like Script_SetContinuous but guarantee whole script will be executed every specified seconds
Script_GetTime(seconds:time) // get number of ingame seconds since start, (pause) stops and (2x) double counting 
Script_EnterCriticalSection() // critical section guarantee instructions will be executed in same frame, could be useful for reading and writing to properties that can be changed during execution of script by other game systems
Script_LeaveCriticalSection()
Script_Sleep(seconds: float) // pause script execution for x seconds. does nothing if Script_ExecutionEntireAtOnce is 1 or if inside Script_EnterCriticalSection
```
# Objectives
Objectives are shared beetween all running scripts it's important to understand this interference that can decouple scripts running at the same time.
Each objective , having unique ID, mean one row containing caption and requirements. Requirement is a graphic(eg. resource) with two numbers in format x/y meaning current/required 
```
Objectives_CreateNewString(objectiveId:string,caption:string)
Objectives_CreateNewLangID(objectiveId:string,langId:int) // ?? localization
Objective_AddRequirement(objectiveId:string, required:float, imageFileName: string)
Objective_UpdateRequirement(objectiveId:string, index:int, value: float) // index mean number from 0, depends on the order of _AddRequirement definitions, differentiate exact requirements of objective
Objective_UpdateRequirementToTarget(objectiveId:string, index:float) // set requirement at max to avoid overflow
Objective_SetComplete(objectiveId:string) // select objective with green color
Objective_Remove(objectiveId:string)
Objectives_ClearAll() // clear all requirements of all scripts, makes your script incompatible with any other mod using objectives
```
# Buildings

## Building struct
```
GetDataByIndex(buildingId:int) // set struct with data from building with specified id
GetDataByTag(string, int) // ??
vec3, vPosition
int, nType //check constants - BUILDINGTYPE
int, nSubType	//check constants - BUILDINGSUBTYPE
int, nMineType //check constants - SOVIET_MINE_RESOURCE
float, fMineQualityOfSource
float, fFieldSeeding
float, fFieldGrowing
float, fFieldHarvesting
float, fPercFinished // construction progress from 0.0 to 1.0. Build buildings have value 1.0. 
char, bDemolated
float, fCurrentProduction // industry: production, services: clients, housing: max number of residents
int, nWalkingBuildingNum // number of buildings in walkable distance, use to limit iteration through Building_WalkingBuilding_GetID
int, nParkingBuildingNum
int, nVehiclesWorkingNum
int, nWorkersNum // all number of workers (both low and high educated)
int, nWorkersSecondaryNum // current number of clients/prisoners/orphans
char, bVisible
float, fVisibleCameraDistance
float, fPollution_AroundBuildingCurrent
float, fPollution_RadioactivityAroundBuildingCurrent
float, fHeating_CurrentTemperature
float, fHeating_WaterTankTemperatureCore
float, fHeating_WaterTankTemperatureDisplay
float, fHeating_WaterTankCapacity
float, fEletric_Voltage // voltage from 0.0 to 1.0
float, fEletric_Wattage
float, fEletric_CurcuitBreakerCapacity
```
## Building instructions
```
Building_GetNumberOfBuildings(buildingsCount:int)
Building_StartFire(buildingId:int)
Building_SetTag(string, int)  // ??
Building_GetByTag(string, int) // ??
Building_WalkingBuilding_GetID(buildingId:int, index:int, WalkableRangeBuilding:int) // get id of buildings in walkable range
//example:
  defineVariable(Building, building);
  defineVariable(int, i);
  defineVariable(int, j);
  defineVariable(int, k);

  i = 50;
  building.GetDataByIndex(i);
  for(j = 0, j < building.nWalkingBuildingNum, j = j + 1)
  {
  	Building_WalkingBuilding_GetID(i, j, k);
  	Building_StartFire(k);
  }
//
Building_WalkingBuilding_GetDistance(buildingId:int, index:int, distance:float)
Building_ParkingBuilding_GetID(buildingId:int, index:int, DrivableRangeBuilding:int)
Building_ParkingBuilding_GetDistance(buildingId:int, index:int, distance:float)
Building_Workers_GetID(buildingId:int, index:int, personId:int) 
Building_WorkersSecondary_GetID(ibuildingId:int, index:int, personId:int) 
Building_VehiclesWorking_GetID(buildingId:int, index:int, vehicleId:int) // assigned vehicles like ambulances
Building_Demolish(buildingId:int)
```
#Vehicles
## Vehicle struct
```
GetDataByIndex(vehicleId:int) // set struct with data from vehicle with specified id
GetDataByTag(string, int) // ??
vec3, vPosition
int, nVehicleType  //check constants - VEHICLETYPE
int[3], nSkill	//check constants -  VEHICLESKILL
int, nTransportType //check constants - RESOURCE_TRANSPORT_TYPE
float, fResourceCapacity
float, fType_EnginePower
char, bType_MovementElectric
float, fType_TakeOffDistance
float, fType_FuelCapacity
int, nPersonalCar_OwnerID
int, nTrain_ParentID
int, nTrain_VagonsNum
int, nTrain_EntireTrainWorkersNum
int, nWorkers
int, nBuilding_CurrentID // ??
int, nBuilding_StationBuildingID // ??
int, nBuilding_StationBuildingTargetID // ??
int, nBuilding_HomeWorkplaceID // ??
int, nBuilding_MovingInsideBuilding // ??
char, bFuel_NoFuel
float, fFuel_Current
int, nCarry_OnOtherVehicleID
int, nCarry_OtherVehiclesNum
char, bCarry_MustBeLoadedToVehicle
char, bCarry_CanBeLoadedToVehicle
int, nSchedule_StationsGetNum
int, nSchedule_StationCurrent
```
## Vehicle instructions
```
Vehicle_GetNumberOfVehicles(vehiclesCount:int)
Vehicle_SetTag(string, int) // ??
Vehicle_GetByTag(string, int) // ??
Vehicle_Schedule_StationGetBuildingID // ??
Vehicle_Schedule_StationIsWaypoint // ??
Vehicle_Schedule_AddNewStop(vehicleId:int, buildingId:int, stopNumberInSchedule:int) // stopNumberInSchedule range depending on number of stops (0,1,2...) 
Vehicle_Schedule_RemoveStop // ??
Vehicle_Sell(int, int, int) // ??
Vehicle_Train_GetVagonID(int, int, int) // ??
Vehicle_Train_GetEntireTrainWorkerID(int, int, int) // ??
Vehicle_Workers_GetID(int, int, int) // ??
Vehicle_Carry_GetVehicleID(int, int, int) // ??
```
# Citizens
## Person struct
```
GetDataByIndex(personId:int) // set struct with data from person with specified id
GetDataByTag(string, int) // ??
float, fStatusHappiness
float, fStatusFood
float, fStatusHealth
float, fStatusSoviet
float, fStatusAlcohol
float, fStatusCulture
float, fStatusSport
float, fStatusReligion
float, fStatusClothing
float, fStatusElectronic
float, fStatusCrime
vec3, vPosition
int, nTouristFlag
float, fAge
float, fEducation
char, bIsHome
char, bIsUnemployed
char, bIsUnemployedDueKids
```
## citizens instructions
```
Person_SetTag(string, int) // ??
Person_GetByTag(string, int) // ??
Person_SetStatus(personId:int, statusIndex:int, value:float) // value 0.0-1.0, status index starts with fStatusHappiness at 0, fStatusFood at 1, ...
Person_SetAge(personId:int, age:float)
Person_SetEducation(personId:int, education:float) // // education 0.0-3.0; <0, 1) no education; <1, 2) basic education; <2, 3) high education
```
# Namepoints
## Namepoint struct
```
GetDataByIndex(int)
GetDatabyTag(string, int)
vec3, vPosition
int nBuildingNum
```
## Namepoint instructions
```
Namepoint_SetTag(string, int)
Namepoint_GetByTag(string, int)
```
# Resources struct
```
float, workers
float, eletric
float, vehicles
float, trains
float, heat
float, gravel
float, rawgravel
float, plants
float, steel
float, aluminium
float, prefabpanels
float, bricks
float, wood
float, oil
float, chemicals
float, coal
float, rawcoal
float, iron
float, rawiron
float, bauxite
float, rawbauxite
float, bitumen
float, boards
float, uranium
float, yellowcake
float, uf6
float, nuclearfuel
float, nuclearfuelburned
float, fuel
float, fabric
float, alcohol
float, cement
float, alumina
float, food
float, clothes
float, meat
float, livestock
float, asphalt
float, concrete
float, ecomponents
float, mcomponents
float, plastics
float, eletronics
float, _Resources_reserved_0_
float, _Resources_reserved_1_
float, _Resources_reserved_2_
float, _Resources_reserved_3_
float, _Resources_reserved_4_
float, _Resources_reserved_5_
float, _Resources_reserved_6_
float, _Resources_reserved_7_
float, _Resources_reserved_8_
float, _Resources_reserved_9_
float, _Resources_reserved_10_
float, _Resources_reserved_11_
float, _Resources_reserved_12_
float, _Resources_reserved_13_
float, _Resources_reserved_14_
float, _Resources_reserved_15_
float, _Resources_reserved_16_
float, _Resources_reserved_17_
float, _Resources_reserved_18_
float, _Resources_reserved_19_
GetFromBuilding(int)
GetFromVehicle(int)
AddFromBuilding(int)
AddFromVehicle(int)
GetCapacityFromBuilding(int)
AddCapacityFromBuilding(int)
GetProductionFromBuilding(int)
GetConsumptionFromBuilding(int)
GetFromBuildingByTag(string, int)
GetFromVehicleByTag(string, int)
AddFromBuildingByTag(string, int)
AddFromVehicleByTag(string, int)
GetCapacityFromBuildingByTag(string, int)
AddCapacityFromBuildingByTag(string, int)
GetProductionFromBuildingByTag(string, int)
GetConsumptionFromBuildingByTag(string, int)
ResetAmounts()
```

# StatRecord struct

```
Resources, ImportTonsRUB
Resources, ImportValueRUB
Resources, ImportTonsUSD
Resources, ImportValueUSD
Resources, ExportTonsRUB
Resources, ExportValueRUB
Resources, ExportTonsUSD
Resources, ExportValueUSD
Resources, SpendConstruction
Resources, SpendFactories
Resources, SpendShops
Resources, SpendVehicles
Resources, ResourcesProduced
float, Vehicles_ImportUSD
float, Vehicles_ImportRUB
float, Vehicles_ExportUSD
float, Vehicles_ExportRUB
int, Citizens_Born
int, Citizens_Dead
int, Citizens_Escaped
int, Citizens_ImigrantSoviet
int, Citizens_ImigrantAfrica
int, Tourism_ToursitGeneratedUSD
int, Tourism_ToursitGeneratedRUB
int, Tourism_ToursitEnteredUSD
int, Tourism_ToursitEnteredRUB
int, Tourism_ToursitEndedUSD
int, Tourism_ToursitEndedRUB
int, Tourism_ToursitReturnedUSD
int, Tourism_ToursitReturnedRUB
int, Tourism_ToursitDiedUSD
int, Tourism_ToursitDiedRUB
float, Tourism_ToursitScoreUSD
float, Tourism_ToursitScoreRUB
float[16], Tourism_SpendUSD
float[16], Tourism_SpendRUB
float, Tourism_SpendShopsUSD
float, Tourism_SpendShopsRUB
float, Tourism_SpendPubsUSD
float, Tourism_SpendPubsRUB
float, Tourism_SpendCinemasUSD
float, Tourism_SpendCinemasRUB
float, Tourism_SpendSportUSD
float, Tourism_SpendSportRUB
float, Tourism_SpendHotelsUSD
float, Tourism_SpendHotelsRUB
float, Tourism_SpendRidesUSD
float, Tourism_SpendRidesRUB

GetPresent() // set struct with current statistics
GetFromPresentToDate_DMY(day:int, month:int, year:int)
GetFromPresentToDate_D365Y(day:int, year:int)
GetFromDateToDate_DMY, 60003(int, int, int, int, int, int)
GetFromDateToDate_D365Y, 60004(int, int, int, int)
```

# CONSTANTS
```
    //BUILDINGTYPE
	BUILDINGTYPE_CARGO_STATION = 0;
	BUILDINGTYPE_PASSANGER_STATION = 1;

	BUILDINGTYPE_LIVING = 2; 
	BUILDINGTYPE_SHOP = 3;     
	BUILDINGTYPE_SCHOOL = 4;  
	BUILDINGTYPE_UNIVERSITY = 27;  
	BUILDINGTYPE_MONUMENT = 33;  

	BUILDINGTYPE_STORAGE = 5;  
	BUILDINGTYPE_FACTORY = 6;
	BUILDINGTYPE_MINE = 7;
	BUILDINGTYPE_FIELD = 8;
	BUILDINGTYPE_FARM = 9;
 
	BUILDINGTYPE_KINDERGARTEN = 10;  

	BUILDINGTYPE_ENGINE = 11;
	
	BUILDINGTYPE_CONSTRUCTION_OFFICE = 12;
	BUILDINGTYPE_CONSTRUCTION_OFFICE_RAIL = 28;
	
	BUILDINGTYPE_TEMP = 13;

	BUILDINGTYPE_ROADDEPO = 14;
	BUILDINGTYPE_RAILDEPO = 15;

	BUILDINGTYPE_POWERPLANT = 17;
	BUILDINGTYPE_SUBSTATION = 18;
	BUILDINGTYPE_TRANSFORMATOR = 19;

	BUILDINGTYPE_CUSTOMHOUSE = 20;
	BUILDINGTYPE_CHURCH = 21;
	
	BUILDINGTYPE_ELETRIC_EXPORT = 31;
	BUILDINGTYPE_ELETRIC_IMPORT = 32;
	
	BUILDINGTYPE_GAS_STATION = 34;  
	BUILDINGTYPE_RAIL_TRAFO = 35;  

	BUILDINGTYPE_POLLUTION_METER = 36;  

	BUILDINGTYPE_BROADCAST = 37;

	BUILDINGTYPE_PARKING = 38;

	BUILDINGTYPE_KINO = 22;
	BUILDINGTYPE_PUB = 23;
	BUILDINGTYPE_SPORT = 24;

	BUILDINGTYPE_HOSPITAL = 25;
	BUILDINGTYPE_FIRESTATION = 26;

	BUILDINGTYPE_CITYHALL = 39;

	BUILDINGTYPE_PRODUCTION_LINE = 40;
	BUILDINGTYPE_CAR_DEALER = 41;

	BUILDINGTYPE_SHIP_DOCK = 42;

	BUILDINGTYPE_DISTRIBUTION_OFFICE = 43;
	BUILDINGTYPE_CONTAINER_FACILITY = 44;

	BUILDINGTYPE_FORKLIFT_GARAGE = 45;

	BUILDINGTYPE_AIRPLANE_GATE = 46;
	BUILDINGTYPE_AIRPLANE_PARKING = 47;
	BUILDINGTYPE_AIRPLANE_TOWER = 48;
	
	BUILDINGTYPE_COOLING_TOWER = 60;

	BUILDINGTYPE_HEATING_PLANT = 70;
	BUILDINGTYPE_HEATING_SUBSTATION = 71;
	BUILDINGTYPE_HEATING_SWITCH = 72;

	BUILDINGTYPE_POLICE_STATION = 73;
	BUILDINGTYPE_ORPHANAGE = 74;
	BUILDINGTYPE_COURT_HOUSE = 75;
	BUILDINGTYPE_PRISON = 76;
	BUILDINGTYPE_SECRET_POLICE = 77;

	BUILDINGTYPE_UNKNOWN = 30;

	BUILDINGTYPE_SNOWPLOW_OFFICE = 49;

	BUILDINGTYPE_HOTEL = 50;
	BUILDINGTYPE_ATTRACTION = 51;

	BUILDINGTYPE_PEDESTRIAN_BRIDGE = 80;


	//BUILDINGSUBTYPE
	BUILDINGSUBTYPE_HOSTEL = 1;

	BUILDINGSUBTYPE_MEDICAL = 20;
	BUILDINGSUBTYPE_TECHNICAL = 21;
	BUILDINGSUBTYPE_SOVIET = 22;

	BUILDINGSUBTYPE_RADIO = 23;
	BUILDINGSUBTYPE_TELEVISION = 24;

	BUILDINGSUBTYPE_ROAD = 25;
	BUILDINGSUBTYPE_RAIL = 26;
	BUILDINGSUBTYPE_TROLLEYBUS = 27;
	BUILDINGSUBTYPE_SHIP = 19;

	BUILDINGSUBTYPE_SPACE_FOR_VEHICLES = 29;

	BUILDINGSUBTYPE_AIRCUSTOM = 31;

	BUILDINGSUBTYPE_CABLEWAY = 32;

	BUILDINGSUBTYPE_AIRPLANE = 33;

	BUILDINGSUBTYPE_RESTAURANT = 34;

	BUILDINGSUBTYPE_UNKNOWN = 30;




	//SOVIET_MINE_RESOURCE
	SOVIET_MINE_RESOURCE_OIL = 0;
	SOVIET_MINE_RESOURCE_IRON = 1;
	SOVIET_MINE_RESOURCE_COAL = 2;
	SOVIET_MINE_RESOURCE_GRAVEL = 3;   
	SOVIET_MINE_RESOURCE_WOOD = 4;  
	SOVIET_MINE_RESOURCE_UNKNOWN = 5;
	SOVIET_MINE_RESOURCE_URANIUM = 6;
	SOVIET_MINE_RESOURCE_BAUXITE = 7;
	
	
	
	
	//VEHICLESKILL
	VEHICLESKILL_HARVESTING = 0;
	VEHICLESKILL_SEEDING = 1;
	VEHICLESKILL_WOODCARRING = 2;
	VEHICLESKILL_GRAVELMINING = 3;
	VEHICLESKILL_CONSTRUCTION_CRANE = 21;
	VEHICLESKILL_CONSTRUCTION_RAIL_CRANE = 22;
	VEHICLESKILL_CONSTRUCTION_RAIL_TRACK_LAYER = 26;
	VEHICLESKILL_CONSTRUCTION_BULLDOZER = 23;
	VEHICLESKILL_CONSTRUCTION_ASPHALT_LAYING = 24;
	VEHICLESKILL_CONSTRUCTION_ROLLING = 25;
	VEHICLESKILL_CONSTRUCTION_GROUNDWORKS = 19;
	VEHICLESKILL_AMBULANCE = 30;
	VEHICLESKILL_FIRETRUCK = 31;
	VEHICLESKILL_FIRELADDER = 32;
	VEHICLESKILL_PERSONAL = 33;
	VEHICLESKILL_FORKLIFT = 34;
	VEHICLESKILL_SNOWPLOW = 35;
	VEHICLESKILL_POLICE = 36;
	VEHICLESKILL_POLICEBUS = 37;
	
	
	
	//VEHICLETYPE
	VEHICLETYPE_NOTSPECIFIED = 0;
	VEHICLETYPE_ROAD = 1;
	VEHICLETYPE_ROAD_SERVICE = 2;
	VEHICLETYPE_RAIL_VAGON = 3;
	VEHICLETYPE_RAIL_LOCOMOTIVE = 4;
	VEHICLETYPE_RAIL_SERVICE = 5;
	VEHICLETYPE_SHIP = 6;
	VEHICLETYPE_CABIN = 7;
	VEHICLETYPE_AIRPLANE = 8;
	VEHICLETYPE_CONTAINER = 9;
	VEHICLETYPE_HELICOPTER = 10;
	VEHICLETYPE_NUM = 11;
	
	
	
	//RESOURCE_TRANSPORT_TYPE
	RESOURCE_TRANSPORT_COVERED = 0;
	RESOURCE_TRANSPORT_OPEN = 1;
	RESOURCE_TRANSPORT_GRAVEL = 2;
	RESOURCE_TRANSPORT_OIL = 3;
	RESOURCE_TRANSPORT_CEMENT = 4;
	RESOURCE_TRANSPORT_COOLER = 5;
	RESOURCE_TRANSPORT_LIVESTOCK = 6;
	RESOURCE_TRANSPORT_PASSANGER = 7;
	RESOURCE_TRANSPORT_CONCRETE = 8;
	RESOURCE_TRANSPORT_ELETRIC = 9;
	RESOURCE_TRANSPORT_VEHICLES = 10;
	RESOURCE_TRANSPORT_GENERAL = 11;
	RESOURCE_TRANSPORT_NUCLEAR1 = 12;
	RESOURCE_TRANSPORT_NUCLEAR2 = 13;
	RESOURCE_TRANSPORT_HEATING = 14;
	RESOURCE_TRANSPORT_NUM = 15;
	
	
	PERSON_STATUS_HAPPINESS = 0;
	PERSON_STATUS_FOOD = 1;
	PERSON_STATUS_HEALTH = 2;
	PERSON_STATUS_SOVIET = 3;
	PERSON_STATUS_ALCOHOL = 4;
	PERSON_STATUS_CULTURE = 5;
	PERSON_STATUS_SPORT = 6;
	PERSON_STATUS_RELIGION = 7;
	PERSON_STATUS_CLOTHING = 8;
	PERSON_STATUS_ELECTRONIC = 9;
	PERSON_STATUS_CRIME = 10;
```