# Gameplay properties
## Money
- Money_SetRUB
- Money_SetUSD
- Money_GetRUB
- Money_GetUSD
- Money_AddRUB
- Money_AddUSD
## Date
- Date_GetCurrentDate_D365Y
- Date_GetCurrentDate_DMY
- Date_SetCurrentDate_D365Y
## Notifications
- Notification_CreateNewLangIDPic
- Notification_CreateNewStringPic
## Border permissions
- Permissions_BlueprintAllowUSD
- Permissions_BlueprintAllowRUB
- Permissions_ResourcesAllowPurchaseUSD
- Permissions_ResourcesAllowPurchaseRUB
- Permissions_ImmigrantAllowPurchaseUSD
- Permissions_ImmigrantAllowPurchaseRUB
- Permissions_ResourcesAllowSellUSD
- Permissions_ResourcesAllowSellRUB
- Permissions_VehicleAllowPurchaseUSD
- Permissions_VehicleAllowPurchaseRUB

# Map properties
- Terrain_GetHeight
- ScreenMark_Create
- ScreenMark_ClearAll

# Game window
- Window_OpenBuildingWindow
- Window_GetLastWindow
- Window_SetWindowPosition
- Window_ShowText
- GetScreenSize

# Coding utilities
- Random

# Script execution
- Script_StartNew
- Script_Exists
- Script_SetUpdateFrequency
- Script_GetUpdateFrequency
- Script_ResetUpdateTime
- Script_SetContinuous
- Script_DestroyByName
- Script_ExecutionEntireAtOnce
- Script_ExecutionEntireAtOnceCD
- Script_GetTime
- Script_EnterCriticalSection
- Script_LeaveCriticalSection
- Script_Sleep

# Objectives
- Objectives_CreateNewString
- Objectives_CreateNewLangID
- Objective_AddRequirement
- Objective_UpdateRequirement
- Objective_UpdateRequirementToTarget
- Objective_SetComplete
- Objective_Remove
- Objectives_ClearAll

# Buildings
defineStruct(Building, 100)


	- GetDataByIndex,  int 
	- GetDataByTag, string, int 
	- vec3, vPosition
	- int, nType			
	- int, nSubType			
	- int, nMineType		
	- float, fMineQualityOfSource
	- float, fFieldSeeding
	- float, fFieldGrowing
	- float, fFieldHarvesting
	- float, fPercFinished
	- char, bDemolated
	- float, fCurrentProduction
	- int, nWalkingBuildingNum
	- int, nParkingBuildingNum
	- int, nVehiclesWorkingNum
	- int, nWorkersNum
	- int, nWorkersSecondaryNum
	- char, bVisible
	- float, fVisibleCameraDistance
	- float, fPollution_AroundBuildingCurrent
	- float, fPollution_RadioactivityAroundBuildingCurrent
	- float, fHeating_CurrentTemperature
	- float, fHeating_WaterTankTemperatureCore
	- float, fHeating_WaterTankTemperatureDisplay
	- float, fHeating_WaterTankCapacity
	- float, fEletric_Voltage
	- float, fEletric_Wattage
	- float, fEletric_CurcuitBreakerCapacity



- Building_GetNumberOfBuildings
- Building_StartFire
- Building_SetTag
- Building_GetByTag
- Building_WalkingBuilding_GetID
- Building_WalkingBuilding_GetDistance
- Building_ParkingBuilding_GetID
- Building_ParkingBuilding_GetDistance
- Building_Workers_GetID
- Building_WorkersSecondary_GetID
- Building_VehiclesWorking_GetID
- Building_Demolish

#Vehicles
defineStruct(Vehicle, 101)

	- GetDataByIndex, 20000, int
	- GetDataByTag, 20001, string, int
	- vec3, vPosition
	- int, nVehicleType
	- int[3], nSkill	
	- int, nTransportType
	- float, fResourceCapacity
	- float, fType_EnginePower
	- char, bType_MovementElectric
	- float, fType_TakeOffDistance
	- float, fType_FuelCapacity
	- int, nPersonalCar_OwnerID
	- int, nTrain_ParentID
	- int, nTrain_VagonsNum
	- int, nTrain_EntireTrainWorkersNum
	- int, nWorkers
	- int, nBuilding_CurrentID
	- int, nBuilding_StationBuildingID
	- int, nBuilding_StationBuildingTargetID
	- int, nBuilding_HomeWorkplaceID
	- int, nBuilding_MovingInsideBuilding
	- char, bFuel_NoFuel
	- float, fFuel_Current
	- int, nCarry_OnOtherVehicleID
	- int, nCarry_OtherVehiclesNum
	- char, bCarry_MustBeLoadedToVehicle
	- char, bCarry_CanBeLoadedToVehicle
	- int, nSchedule_StationsGetNum
	- int, nSchedule_StationCurrent


- Vehicle_GetNumberOfVehicles
- Vehicle_SetTag
- Vehicle_GetByTag
- Vehicle_Schedule_StationGetBuildingID
- Vehicle_Schedule_StationIsWaypoint
- Vehicle_Schedule_AddNewStop
- Vehicle_Schedule_RemoveStop
- Vehicle_Sell
- Vehicle_Train_GetVagonID
- Vehicle_Train_GetEntireTrainWorkerID
- Vehicle_Workers_GetID
- Vehicle_Carry_GetVehicleID

# Citizens

defineStruct(Person, 102)

	- GetDataByIndex, 30000, int
	- GetDataByTag, 30001, string, int
	- float, fStatusHappiness
	- float, fStatusFood
	- float, fStatusHealth
	- float, fStatusSoviet
	- float, fStatusAlcohol
	- float, fStatusCulture
	- float, fStatusSport
	- float, fStatusReligion
	- float, fStatusClothing
	- float, fStatusElectronic
	- float, fStatusCrime
	- vec3, vPosition
	- int, nTouristFlag
	- float, fAge
	- float, fEducation
	- char, bIsHome
	- char, bIsUnemployed
	- char, bIsUnemployedDueKids


- Person_SetTag
- Person_GetByTag
- Person_SetStatus
- Person_SetAge
- Person_SetEducation

# Namepoints

- Namepoint
- GetDataByIndex
- GetDatabyTag
- vPosition
- nBuildingNum
- Namepoint_SetTag
- Namepoint_GetByTag

# Resources

defineStruct(Resources, 104)

	- float, workers);
	- float, eletric);
	- float, vehicles);
	- float, trains);
	- float, heat);
	- float, gravel);
	- float, rawgravel);
	- float, plants);
	- float, steel);
	- float, aluminium);
	- float, prefabpanels);
	- float, bricks);
	- float, wood);
	- float, oil);
	- float, chemicals);
	- float, coal);
	- float, rawcoal);
	- float, iron);
	- float, rawiron);
	- float, bauxite);
	- float, rawbauxite);
	- float, bitumen);
	- float, boards);
	- float, uranium);
	- float, yellowcake);
	- float, uf6);
	- float, nuclearfuel);
	- float, nuclearfuelburned);
	- float, fuel);
	- float, fabric);
	- float, alcohol);
	- float, cement);
	- float, alumina);
	- float, food);
	- float, clothes);
	- float, meat);
	- float, livestock);
	- float, asphalt);
	- float, concrete);
	- float, ecomponents);
	- float, mcomponents);
	- float, plastics);
	- float, eletronics);
	- float, _Resources_reserved_0_);
	- float, _Resources_reserved_1_);
	- float, _Resources_reserved_2_);
	- float, _Resources_reserved_3_);
	- float, _Resources_reserved_4_);
	- float, _Resources_reserved_5_);
	- float, _Resources_reserved_6_);
	- float, _Resources_reserved_7_);
	- float, _Resources_reserved_8_);
	- float, _Resources_reserved_9_);
	- float, _Resources_reserved_10_);
	- float, _Resources_reserved_11_);
	- float, _Resources_reserved_12_);
	- float, _Resources_reserved_13_);
	- float, _Resources_reserved_14_);
	- float, _Resources_reserved_15_);
	- float, _Resources_reserved_16_);
	- float, _Resources_reserved_17_);
	- float, _Resources_reserved_18_);
	- float, _Resources_reserved_19_);
	- GetFromBuilding, 50000, int);
	- GetFromVehicle, 50001, int);
	- AddFromBuilding, 50002, int);
	- AddFromVehicle, 50003, int);
	- GetCapacityFromBuilding, 50009, int);
	- AddCapacityFromBuilding, 50010, int);
	- GetProductionFromBuilding, 50013, int);
	- GetConsumptionFromBuilding, 50014, int);
	- GetFromBuildingByTag, 50005, string, int);
	- GetFromVehicleByTag, 50006, string, int);
	- AddFromBuildingByTag, 50007, string, int);
	- AddFromVehicleByTag, 50008, string, int);
	- GetCapacityFromBuildingByTag, 50011, string, int);
	- AddCapacityFromBuildingByTag, 50012, string, int);
	- GetProductionFromBuildingByTag, 50015, string, int);
	- GetConsumptionFromBuildingByTag, 50016, string, int);
	- ResetAmounts, 50004);


# StatRecord

defineStruct(StatRecord, 105)

	- Resources, ImportTonsRUB);
	- Resources, ImportValueRUB);
	- Resources, ImportTonsUSD);
	- Resources, ImportValueUSD);
	- Resources, ExportTonsRUB);
	- Resources, ExportValueRUB);
	- Resources, ExportTonsUSD);
	- Resources, ExportValueUSD);
	- Resources, SpendConstruction);
	- Resources, SpendFactories);
	- Resources, SpendShops);
	- Resources, SpendVehicles);
	- Resources, ResourcesProduced);
	- float, Vehicles_ImportUSD);
	- float, Vehicles_ImportRUB);
	- float, Vehicles_ExportUSD);
	- float, Vehicles_ExportRUB);
	- int, Citizens_Born);
	- int, Citizens_Dead);
	- int, Citizens_Escaped);
	- int, Citizens_ImigrantSoviet);
	- int, Citizens_ImigrantAfrica);
	- int, Tourism_ToursitGeneratedUSD);
	- int, Tourism_ToursitGeneratedRUB);
	- int, Tourism_ToursitEnteredUSD);
	- int, Tourism_ToursitEnteredRUB);
	- int, Tourism_ToursitEndedUSD);
	- int, Tourism_ToursitEndedRUB);
	- int, Tourism_ToursitReturnedUSD);
	- int, Tourism_ToursitReturnedRUB);
	- int, Tourism_ToursitDiedUSD);
	- int, Tourism_ToursitDiedRUB);
	- float, Tourism_ToursitScoreUSD);
	- float, Tourism_ToursitScoreRUB);
	- float[16], Tourism_SpendUSD);
	- float[16], Tourism_SpendRUB);
	- float, Tourism_SpendShopsUSD);
	- float, Tourism_SpendShopsRUB);
	- float, Tourism_SpendPubsUSD);
	- float, Tourism_SpendPubsRUB);
	- float, Tourism_SpendCinemasUSD);
	- float, Tourism_SpendCinemasRUB);
	- float, Tourism_SpendSportUSD);
	- float, Tourism_SpendSportRUB);
	- float, Tourism_SpendHotelsUSD);
	- float, Tourism_SpendHotelsRUB);
	- float, Tourism_SpendRidesUSD);
	- float, Tourism_SpendRidesRUB);
    - GetPresent, 60000);
	- GetFromPresentToDate_DMY, 60001, int, int, int);
	- GetFromPresentToDate_D365Y, 60002, int, int);
	- GetFromDateToDate_DMY, 60003, int, int, int, int, int, int);
	- GetFromDateToDate_D365Y, 60004, int, int, int, int);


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