<h1>Khemistry for modders</h1>
The mod patches many things using the <code>:FINAL</code> patch order in ModuleManager. This means that Khemistry patches are nearly impossible to change as they overwrite everything they come across. If you still want to modify them in any way, use the FINAL patch order and a mod name that starts with a letter after K or just use Z to make sure it is ahead of it in patch ordering.

## Mod Support:
For mods whose author did not reach out for me to add support for their mod yet I see it as something that should have it, I add all of the patches and resources in my mod. For those who did, however, or asked me to, this is ideally what I'd want to do:
- All resources should be inside Khemistry.
  - Pretty much anything may be reused between mods so all resources should be inside Khemistry. This avoids having to define them twice and have recipe conflicts.
- All "non-procedural procedural" resources, like KerbinOilsands or similar, will need to be inside the mod being supported.
  - They are so specific they are locked to a singular celestial body, they won't be needed if that body isn't present. This also reduces clutter quite a lot.
- All processing recipes should be inside Khemistry.
  - These could be used for something else, and even though they use :NEEDS to not show up if the mod isn't installed, it's nice to keep all the recipes in the same place.
- Any body-specific parts should be in the mod being supported.
  - These aren't common, but having parts for completely different mods that only have one purpose just clutter Khemistry's Part folder is quite annoying. Obviously any parts for new kinds of recipes that are required by a mod will be in Khemistry and will always show up, even if that mod isn't installed.

If you want to add mod support to my mod yourself, you can commit whatever is needed or pull request from a fork if you don’t have push access.

## Resources:
Most Khemistry resources have a `density` of 0.001 to make each unit be equal to one kilogram. They also often have a `volume` of 1 to easier assign a specific amount of resources to tanks.

## Khemistry Engineering Interface
The Engineering Interface (KEI) loads all stock ISRU and resources automatically. (support for other kinds of ISRU modules will be added soon) If you want to add a description to a resource, add a khemistryDescription value to the resource.

## Khemistry Classes
You don't really need these for much, but I added descriptions for them here anyway:

### KhemistryDeposit
Shared data for KhemistryUDeposit and KhemistryGDeposit, it contains variables and functions used in both. Also, deposit generation does not save biomes as they aren't needed anywhere other than placing the deposit at the correct position.
Example deposit config:
```
KHEMISTRY_RESOURCE_DEPOSIT
{
    type = surface               // Can be surface (surface and underground deposit), surfaceOnly (only surface deposit), or underground (only underground deposit). Will fail to load if this is not defined.
    render = true                // Only checked for surface and surfaceOnly, this will render a model at where the deposit is if true. Defaults to false.
    maxAmount = 10               // Maximum amount of deposits allowed. Defaults to 10.
    minAmount = 5                // Minimum amount of deposits allowed. Defaults to 5.
    body = Kerbin                // What celestial body the deposit is located on. Will fail to load if this is not defined.
    biome = Shores               // If this is set, the deposit will only spawn in this biome.
    resource = H2O               // What resource is in this deposit. Will fail to load if this is not defined.
    resource2 = H2               // What resource is stored in the underground version of this deposit. This is only checked for surface deposits and the deposit will not load if it's not defined.
    depthSurface = 10            // For surface and surfaceOnly deposits, this is how deep the top layer of the deposit is in meters. Not checked for underground deposits. Defaults to 10.
    depthUndergroundStart = 100  // For underground deposits, this is the depth that the deposit starts at in meters. Not checked for surface and surfaceOnly deposits. Defaults to 100
    depthUnderground = 50        // How deep the underground part of the deposit is in meters. This is not checked for surfaceOnly. Defaults to 50
    minRadius = 10               // Minimum radius of the deposit in meters. Defaults to 10
    maxRadius = 20               // Maximum radius of the deposit in meters. Defaults to 20
}
```

### KhemistryUDeposit
The underground version of a KhemistryDeposit, created with deposit type `underground`. Has a start depth and a function to see if a depth is inside of it. One of these is also added as a pair to a `surface` type deposit.

### KhemistryGDeposit
The aboveground version of a KhemistryDeposit, created with deposit type `surface` and `surfaceOnly`. Has a function to see if a depth is inside of it, but it is different from the underground deposit as this one does not have a start depth. It also has a variable for a pair underground deposit used by a `surfaceOnly` type deposit.

### KSharedMainMenu
Like KShared but loads all deposit definitions, materials, recipes, and other data that can be accessed after the entire game loads.

### KShared
Used for many GUI windows, has a variety of static helper functions, and a lot of variables to store loaded data like deposits and recipes.

### KhemistryResourceInfo
A class that stores information about a resource for KEI. Only has variables.

### KhemistryRecipeIO
Consists of just two variables, resourceName and ratio. Used for inputs and outputs of a recipe in KEI.

### KhemistryRecipeInfo
Stores information about a recipe for KEI. Only has variables.

### KhemistryLibraryLoader
Loads every recipe and resource in the game when in the main menu. These are then used by the KEI.

### KhemistryEngineeringInterface
The KEI window that shows up when clicking a button on the toolbar. Shows resources, recipes, and a bunch of data about them.

## Khemistry Part Modules
Khemistry has many part modules and they all have a large comment above their class in the source. These often describe how to use them in configs and what exactly they do. If there isn't, look at the notes at the top of the source file. You can see the source in the Source folder of the main repo folder. I'll still explain some below:

### KhemistryFluidCell
Used to create a part that can carry specific resources. Should only be used for EVA-related items.

- `ResourceMaxAmount`, default 100.0: Maximum amount of resources in `volume` units the cell can carry.
- `TransferDistance`, default 10.0: Maximum distance in meters from the kerbal the cell can transfer resources to.
- `ALLOWED_RESOURCES`: A node with all of the allowed resources, represented by `name` values. This is the internal `name` value of a RESOURCE_DEFINITION that the cell is able to carry. Not setting this will make the part carry anything.

### KhemistryDegradingBattery
A battery that degrades over time and reduces its maximum capacity to 0. Can work with any resource.

**WARNING**: This module will soon be merged into KhemistryAdvancedStorage and KhemistryFluidCell and removed.

### KhemistryAdvancedStorage
A RESOURCE node that can store one resource only, have multiple variants like a B9 part switch module, or store multiple things at once using the same volume. Has a filter on what resources it supports, ability to charge, ability to consume resources passively, results when either of the previous conditions are not satisfied, and maximum input/output rates, however the latter is not yet implemented. Note that it will void things if they are not allowed to come in/out.

### KhemistryISRU
The ISRU of all ISRUs, this module can do it all. Recipe loading, per-biome behavior, charging, maintenance issues, kerbal workers, EVA-based ISRU, and much more! This module is the result of combining all the previous Khemistry ISRU subtypes like KhemistryEVAAdvancedISRU, KhemistryRecipeISRU, KhemistryAdvancedISRU, and others into a single part module. Below are the recipe and ISRU configs:
```
KHEMISTRYISRU_RECIPE
{
    name = Cooling Recipe Name  // Required

    recipeType = cooling  // Defaults to NONE
    recipeSubtype = big  // Defaults to NONE
    recipeSubsubtype = highHeat  // Defaults to NONE
    // Multiple recipeType, recipeSubtype, and recipeSubsubtype can be included

    // Everything else is the same as in RECIPE nodes inside KhemistryISRU

    // Charging
    // The length of CHARGE_CON_NAMES and CHARGE_CON_AMOUNTS must match
	CHARGE_CON_NAMES  // If not included, the part will not have charging.
	{
		name = LVEnergy
	}
	CHARGE_CON_AMOUNTS  // If not included, the part will not have charging.
	{
		amount = 1
	}
	chargeRate = 50  // Percent per second. If not included, the part will not have charging.
	chargeDecay = 70  // Percent per second. If not included, the part will not have charging.

    // Per-planet and per-biome configuration.
    // name can be a planet and a biome, but ALL sets the parameters for all planets and biomes.
    // If a planet or biome is specified, it overrides ALL completely.
    // At least one ALL PLANET_CONFIG is required
	PLANET_CONFIG
	{
		name = Kerbin  // Defaults to ALL
        // At least one ALL BIOME_CONFIG is required for each PLANET_CONFIG
		BIOME_CONFIG
		{
			name = Grasslands  // Defaults to ALL

            // All of the following are optional
			maxAltitude = 9  // Meters
			minAltitude = 0  // Meters
			maxOperatingAltitude = 9  // Meters
			minOperatingAltitude = 0  // Meters
			minG = 0
			maxG = 3
			minOperatingG = 0
			maxOperatingG = 3
			situationOperating = Landed
			situationDestructive = SpaceLow
			minTemperature = 1000C  // Celsius
			maxTemperature = 9999C  // Celsius
			minOperatingTemperature = 1000C  // Celsius
			maxOperatingTemperature = 9999C  // Celsius
            // Kerbin's atmosphere at sea level is 101.325 kPa
			maxPressure = 7  // kPa
			minPressure = 1  // kPa
			maxOperatingPressure = 7  // kPa
			minOperatingPressure = 1  // kPa

            // All of the following are optional and default to 1.0
			passiveMul = 1.0
			inMul = 1.0
			outMul = 1.0
			speedMul = 1.0
			chargeRateMul = 1.0
			chargeDecayMul = 1.0
			chargeConMul = 1.0
			passivePeriodMul = 1.0
			workersEngineersMul = 1.0
			workersPilotsMul = 1.0
			workersScientistsMul = 1.0
            maxInteractionDistanceMul = 1.0
            maxDisplayDistanceMul = 1.0
		}
	}
    // No INPUT_RESOURCE nodes means the converter makes things out of nothing
    INPUT_RESOURCE
    {
        name = KerbinBadlandsSoil  // Required
        amount = 1  // Resource units. Required
        flowmode = STAGE_PRIORITY_FLOW  // Defaults to STAGE_PRIORITY_FLOW
    }
	PINPUT_RESOURCE
	{
		name = KerbinAir  // Resource to consume
		amount = 0.043  // Amount in units
		period = 1  // Consume every period seconds. Defaults to 1
		powerfail = VOID  // Can be PAUSE, STOP, VOID, MAINT, or EXPLODE,n,t (n is the range in meters, t is the temperature at the center)
        ignorePowerfail = false  // This resource will not powerfail at all
	}
    // There must be at least one OUTPUT_RESOURCE or OUTPUT_RESOURCE_MATERIAL node
    OUTPUT_RESOURCE
    {
        name = HeavyOil  // Required
        amount = 0.1  // Resource units. Required
        dumpExcess = false  // Defaults to false
    }
	OUTPUT_RESOURCE_MATERIAL
	{
		name = Raw Bloom Iron
		shape = Bloom
		size = 0.25x0.20x0.12
		PARAMS
		{
			source = SLaterite
		}
		outVolume = 0.006
	}

    // Other variables
	recipeTime = 100  // Seconds. Required
    controlRules = EVA+PAW  // EVA, PAW, or EVA+PAW. Defaults to PAW
    workersEngineers = 2  // Defaults to 0
    workersPilots = 2  // Defaults to 0
    workersScientists = 1  // Defaults to 0
    workersType = EVA+CREW  // EVA, CREW, or EVA+CREW. Defaults to EVA
}
```
```
MODULE
{
	name = KhemistryISRU

    // Load recipes with these parameters
	recipeType = cooling  // Load with this recipeType. Optional
    recipeSubtype = big  // Load with thus recipeSubtype. Optional
    recipeSubsubtype = highHeat  // Load with thus recipeSubsubtype. Optional
    RECIPE_NAMES  // Load recipes wih these names. Ignores all recipe conditions. Optional
    {
        name = Cool Neutronium
    }

    // Recipe multipliers
    recipeMultiplier = 10   // Multiplies all inputs and outputs by this value. Defaults to 1
    RECIPE_MULTIPLIERS  // For each recipe in RECIPE_NAMES, multiply that recipe by a number. Optional
    {
        name = 0.01
    }

    // Recipes added locally to this part, in addition to any recipes loaded by recipeTypes.
	RECIPE
	{
        // Charging
        // The length of CHARGE_CON_NAMES and CHARGE_CON_AMOUNTS must match
		CHARGE_CON_NAMES  // If not included, the part will not have charging.
		{
			name = LVEnergy
		}
		CHARGE_CON_AMOUNTS  // If not included, the part will not have charging.
		{
			amount = 1
		}
		chargeRate = 50  // Percent per second. If not included, the part will not have charging.
		chargeDecay = 70  // Percent per second. If not included, the part will not have charging.

        // Per-planet and per-biome configuration.
        // name can be a planet and a biome, but ALL sets the parameters for all planets and biomes.
        // If a planet or biome is specified, it overrides ALL completely.
        // At least one ALL PLANET_CONFIG is required
		PLANET_CONFIG
		{
			name = ALL  // Defaults to ALL
            // At least one ALL BIOME_CONFIG is required for each PLANET_CONFIG
			BIOME_CONFIG
			{
				name = ALL  // Defaults to ALL

                // All of the following are optional
				maxAltitude = 9  // Meters
				minAltitude = 0  // Meters
				maxOperatingAltitude = 9  // Meters
				minOperatingAltitude = 0  // Meters
				minG = 0
				maxG = 3
				minOperatingG = 0
				maxOperatingG = 3
				situationOperating = Landed
				situationDestructive = SpaceLow
				minTemperature = 1000C  // Celsius
				maxTemperature = 9999C  // Celsius
				minOperatingTemperature = 1000C  // Celsius
				maxOperatingTemperature = 9999C  // Celsius
                // Kerbin's atmosphere at sea level is 101.325 kPa
				maxPressure = 7  // kPa
				minPressure = 1  // kPa
				maxOperatingPressure = 7  // kPa
				minOperatingPressure = 1  // kPa

                // All of the following are optional and default to 1.0
				passiveMul = 1.0
				inMul = 1.0
				outMul = 1.0
				speedMul = 1.0
				chargeRateMul = 1.0
				chargeDecayMul = 1.0
				chargeConMul = 1.0
				passivePeriodMul = 1.0
				workersEngineersMul = 1.0
				workersPilotsMul = 1.0
				workersScientistsMul = 1.0
                maxInteractionDistanceMul = 1.0
                maxDisplayDistanceMul = 1.0
			}
		}
        // No INPUT_RESOURCE nodes means the converter makes things out of nothing
        INPUT_RESOURCE
        {
            name = KerbinBadlandsSoil  // Required
            amount = 1  // Resource units. Required
            flowmode = STAGE_PRIORITY_FLOW  // Defaults to STAGE_PRIORITY_FLOW
        }
	    PINPUT_RESOURCE
	    {
		    name = KerbinAir  // Resource to consume
		    amount = 0.043  // Amount in units
		    period = 1  // Consume every period seconds. Defaults to 1
		    powerfail = VOID  // Can be PAUSE, STOP, VOID, MAINT, or EXPLODE,n,t (n is the range in meters, t is the temperature at the center)
            ignorePowerfail = false  // This resource will not powerfail at all
	    }
        // There must be at least one OUTPUT_RESOURCE or OUTPUT_RESOURCE_MATERIAL node
        OUTPUT_RESOURCE
        {
            name = HeavyOil  // Required
            amount = 0.1  // Resource units. Required
            dumpExcess = false  // Defaults to false
        }
		OUTPUT_RESOURCE_MATERIAL
		{
			name = Raw Bloom Iron
			shape = Bloom
			size = 0.25x0.20x0.12
			PARAMS
			{
				source = SLaterite
			}
			outVolume = 0.006
		}

        // Other variables
		recipeTime = 100  // Seconds. Required
        controlRules = EVA+PAW  // EVA, PAW, or EVA+PAW. Defaults to PAW
        workersEngineers = 2  // Defaults to 0
        workersPilots = 2  // Defaults to 0
        workersScientists = 1  // Defaults to 0
        workersType = EVA+CREW  // EVA, CREW, or EVA+CREW. Defaults to EVA
	}
	maxInteractionDistance = 2  // Meters. Defaults to 7. Controls how far away the ISRU can be interacted with.
	maxDisplayDistance = 2  // Meters. Defaults to 10. Controls how far away the ISRU will show its display fields.
    workersCrewSamePart = false  // If workersType is CREW or EVA+CREW, this will only check those that are on the same part as the converter. Defaults to false
}
```

### KhemistryKerbal
Automatically added to a kerbal in StockPatches.cfg, it handles a lot of kerbal-related logic like fluid cells and EVA converters. Also allows to configure the fluid cells on the kerbal.

### KhemistryEVACombinedProcessor
KhemistryEVAAdvancedISRU but also has a fluid cell to store resources to use for converting.

**WARNING**: The module is planned to be merged into KhemistryISRU at some point.