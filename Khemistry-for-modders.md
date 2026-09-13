# Khemistry for modders

## ModuleManager Patches
The mod patches many things using the <code>:FINAL</code> patch order in ModuleManager. This means that Khemistry patches are nearly impossible to change as they overwrite everything they come across. If you still want to modify them in any way, use the FINAL patch order and a mod name that starts with a letter after K or just use Z to make sure it is ahead of it in patch ordering.

## Mod Support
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

## Resources
Most Khemistry resources have a `density` of 0.001 to make each unit be equal to one kilogram. They also often have a `volume` of 1 to easier assign a specific amount of resources to tanks.

## Khemistry Engineering Interface
The Engineering Interface (KEI) loads all stock ISRU and resources automatically. (support for other kinds of ISRU modules will be added soon) If you want to add a description to a resource, add a khemistryDescription value to the resource.

## Khemistry Classes and Part Modules
This includes both part modules (some with configs) and internal classes. Not everything is described however, see the source for more information.

### KhemistryResourceInfo
A class that stores information about a resource for KEI. Only has variables.

### KhemistryRecipeIO
Consists of just two variables, resourceName and ratio. Used for inputs and outputs of a recipe in KEI.

### KhemistryRecipeInfo
Stores information about a recipe for KEI. Only has variables.

### KEILoader
Loads every recipe and resource in the game when in the main menu. These are then used by the KEI.

### KhemistryEngineeringInterface
The KEI window that shows up when clicking a button on the toolbar. Shows resources, recipes, and a bunch of data about them.

### KShared
Used for many GUI windows, it has a variety of static helper functions, and a lot of variables to store loaded data like deposits and recipes.

### KhemistryKerbal
Automatically added to a kerbal in StockPatches.cfg, it handles a lot of kerbal-related logic like fluid cells and EVA converters. Also allows to configure the fluid cells on the kerbal.

Here is the config for it:
```
MODULE
{
    name = KhemistryKerbal
    SUIT_CELL  // Configure the resource suit cell
    {
        maxAmount = 5.0  // Maximum total resource amount in resource units
        transferDistance = 2.0  // Maximum transfer distance in meters
        SUPPORTED_RESOURCES  // Supported resources by the cell
        {
            name = GSOre
            name = GSWaste1
            name = GSSortedOre
        }
    }
    MATERIAL_SUIT_CELL  // Configure the material suit cell
    {
        volume = 0.01  // Maximum stored volume in meters cubed
        transferDistance = 2.0  // Maximum transfer distance in meters
        ALLOWED_MATERIAL  // A supported material by the cell
        {
            name = Lodestone
            SUPPORTED_SHAPES  // The supported shapes of the material
            {
                name = Sphere
            }
        }
    }
}
```

### KhemistryISRU
The ISRU of all ISRUs, this module can do it all. Recipe loading, per-biome behavior, charging, maintenance issues, kerbal workers, EVA-based ISRU, and much more! This module is the result of combining all the previous Khemistry ISRU subtypes like KhemistryEVAAdvancedISRU, KhemistryRecipeISRU, KhemistryAdvancedISRU, and others into a single part module.

If recipeType is kerbalEVA, the converter runs on a kerbal and uses its suit fluid cell. It is loaded by a KhemistryISRU module with that same recipeType as a part module on the kerbal. This disables worker functionality and maintenance.

If recipeType is partEVA, the converter runs on an inventory part inside the kerbal's inventory. It can use the suit fluid cell and/or the fluid cell on that same part. This also disables worker functionality and maintenance.

Below is an example ISRU config:

```
MODULE
{
	name = KhemistryISRU

    // Load recipes with these parameters
	recipeType = cooling  // Load with this recipeType. Can also be kerbalEVA or partEVA. Optional
    recipeSubtype = big  // Load with this recipeSubtype. Optional
    recipeSubsubtype = highHeat  // Load with this recipeSubsubtype. Optional
    RECIPE_NAMES  // Load recipes with these names. Ignores all recipe conditions. Optional
    {
        name = Cool Neutronium
    }

    // Recipe multipliers
    recipeMultiplier = 10   // Multiplies all inputs and outputs by this value. Defaults to 1
    RECIPE_MULTIPLIERS  // For each recipe in RECIPE_NAMES, multiply that recipe’s inputs and outputs by the decimal. Each value corresponds with the resource with the exact same order. Length mismatch will cause an error. Optional
    {
        amount = 0.01
    }

    // Any KHEMISTRYISRU_RECIPE values/nodes to override/merge/add. Most nodes are added unless they are incompatible (same resource name resource input will override), and all values that can't be defined multiple times are always overridden.

    // Recipes added locally to this part, in addition to any recipes loaded by recipeTypes and RECIPE_NAMES.
    // These are just KHEMISTRYISRU_RECIPE nodes without recipeType, recipeSubtype, and recipeSubsubtype
	RECIPE
	{
            ...
	}

	// Fields below will error out when set if the ISRU is kerbalEVA or partEVA
	maxInteractionDistance = 2  // Meters. Defaults to 7. Controls how far away the ISRU can be interacted with.
	maxDisplayDistance = 2  // Meters. Defaults to 10. Controls how far away the ISRU will show its display fields like recipe progress.
    workersCrewSamePart = false  // If workersType is CREW or EVA+CREW, this will only check those that are on the same part as the ISRU. Defaults to false
}
```

### KhemistryISRUBiomeConfig
Stores data from the BIOME_CONFIG node used in the config of a KhemistryISRU recipe.

### KhemistryISRURecipe
Recipe used and loaded by KhemistryISRU. Here is the config it uses:

```
KHEMISTRYISRU_RECIPE
{
    name = Cooling Recipe Name  // Required recipe name. Shows up in the recipe selector

    recipeType = cooling  // Defaults to NONE
    recipeSubtype = big  // Defaults to NONE
    recipeSubsubtype = highHeat  // Defaults to NONE
    // Multiple recipeType, recipeSubtype, and recipeSubsubtype can be included

    // Charging
    // The length of CHARGE_CON_NAMES and CHARGE_CON_AMOUNTS must match
	CHARGE_CON_NAMES  // If not included, the part will not have charging.
	{
		name = LVEnergy  // Each value is a resource to consume while charging
	}
	CHARGE_CON_AMOUNTS  // If not included, the part will not have charging.
	{
		amount = 1  // Each value is how many untis to consume of that resource every charging seconds
	}
	chargeRate = 50  // Percent per second to increase the charge by. If not included, the part will not have charging.
	chargeDecay = 70  // Percent per second to decrease the charge by if no resources to charge with. If not included, the part will not have charging.

    // Per-planet and per-biome configuration.
    // name can be a planet and a biome, but ALL sets the parameters for all planets and biomes.
    // If a planet or biome is specified, it overrides ALL completely.
    // Not having a PLANET_CONFIG will override it with an empty name = ALL config. Same for BIOME_CONFIG
	PLANET_CONFIG
	{
		name = Kerbin  // Defaults to ALL, name of the planet to apply the BIOME_CONFIG to
		BIOME_CONFIG
		{
			name = Grasslands  // Defaults to ALL, name of the biome to apply the conditions to

            // All of the following are optional
			maxAltitude = 9  // Decimal meters for the maximum survivable altitude
			minAltitude = 0  // Decimal meters for the minimum survivable altitude 
			maxOperatingAltitude = 9  // Decimal meters for the maximum operable altitude
			minOperatingAltitude = 0  // Decimal meters for the minimum operable altitude
			minG = 0  // Decimal G forces for the minimum survivable acceleration (cannot be less than 0)
			maxG = 3  // Decimal G forces for the maximum survivable acceleration
			minOperatingG = 0  // Decimal G forces for the minimum operable acceleration (cannot be less than 0)
			maxOperatingG = 3  // Decimal G forces for the maximum operable acceleration
			// Situations are: Landed, SplashedDown, FlyingLow, FlyingHigh, SpaceLow, SpaceHigh, Suborbital
			situationOperating = Landed  // Situation that the ISRU is allowed to operate in. Multiple values are allowed. No situationOperating values will make the ISRU operate in any situation
			situationDestructive = SpaceLow  // Situation that the ISRU will be destroyed in. Multiple values are allowed
			minTemperature = 100C  // Decimal minimum tolerable temperature. After the decimal, the letter can be either C, F, or K, choosing the temperature unit to use.
			maxTemperature = 99999C  // Decimal maximum tolerable temperature. After the decimal, the letter can be either C, F, or K, choosing the temperature unit to use.
			minOperatingTemperature = 1000C  // Decimal minimum operating temperature. After the decimal, the letter can be either C, F, or K, choosing the temperature unit to use.
			maxOperatingTemperature = 9999C  // Decimal maximum operating temperature. After the decimal, the letter can be either C, F, or K, choosing the temperature unit to use.
            // Kerbin's atmosphere at sea level is 101.325 kPa
			maxPressure = 1000  // Decimal maximum kPa tolerable pressure
			minPressure = 1  // Decimal minimum kPa tolerable pressure. Cannot be negative
			maxOperatingPressure = 200  // Decimal maximum kPa operating pressure
			minOperatingPressure = 1  // Decimal minimum kPa operating pressure. Cannot be negative

            // All of the following are optional and default to 1.0
			passiveMul = 1.0  // Multiplies PINPUT_RESOURCE resource amount
			inMul = 1.0  // Multiplies input resource amount
			outMul = 1.0  // Multiplies output resource amount
			speedMul = 1.0  // Multiplies recipeTime
			chargeRateMul = 1.0  // Multiplies chargeRate
			chargeDecayMul = 1.0  // Multiplies chargeDecayRate
			chargeConMul = 1.0  // Multiplies charge consumption resource amount
			passivePeriodMul = 1.0  // Multiplies the period in all PINPUT_RESOURCE
			workersEngineersMul = 1.0  // Multiplies workersEngineers
			workersPilotsMul = 1.0  // Multiplies workersPilots
			workersScientistsMul = 1.0  // Multiplies workersScientists
            maxInteractionDistanceMul = 1.0  // Multiplies maxInteractionDistance
            maxDisplayDistanceMul = 1.0  // Multiplies maxDisplayDistance

			// This can also include input and output nodes to add to the recipe
		}
	}
    // No INPUT_RESOURCE nodes means the converter makes things out of nothing
    INPUT_RESOURCE
    {
        name = KerbinBadlandsSoil  // Required, resource name to consume every recipe
        amount = 1  // Resource units to consume every recipe. Required
        flowmode = STAGE_PRIORITY_FLOW  // Defaults to STAGE_PRIORITY_FLOW, often not needed
    }
    // Material(s) to consume as an input
    INPUT_MATERIAL
    {
        name = Water  // Required, name of the material to use
        shape = Fluid  // Required, the required shape of the material to accept
        size = 1  // Required, the exact size of the material to accept
        amount = 2  // Defaults to 1, the amount of the material to consume, must be >0

        PARAM_REQUIREMENTS  // Optional, any parameter requirements are here
        {
            // Value is the parameter to add a requirement for
            param = test  // Exact string-based match
            // The following will error out if the parameter is not numeric
            // The number to compare with is parsed as a double (no expressions)
            param = M1.0  // More than
            param = L-2.0  // Less than
            param = EM0.0  // More than or equal to
            param = EL-12411  // Less than or equal to
        }
    }

	PINPUT_RESOURCE
	{
		name = KerbinAir  // Resource to consume every period seconds
		amount = 0.043  // Amount of the resource in resource units to consume every period seconds
		period = 1  // Consume the resource every period seconds. Defaults to 1
		powerfail = VOID  // Can be PAUSE (pauses the converter until PINPUT_RESOURCE resources can be consumed again), STOP (PAUSE but resets the recipe progress, refunding any INPUT_RESOURCE consumed), VOID (PAUSE but resets the recipe progress and doesn’t refund anything), MAINT (VOID but requires an Engineer kerbal to press a button to start running), or EXPLODE,n,t (the part explodes, where n is the range in meters, t is the temperature at the center)
        ignorePowerfail = false  // This resource will not powerfail at all, meaning when this resource runs out the converter will keep running
	}
    // There must be at least one OUTPUT_RESOURCE or OUTPUT_RESOURCE_MATERIAL node
    OUTPUT_RESOURCE
    {
        name = HeavyOil  // Resource outputted at the end of each recipe. Required
        amount = 0.1  // Resource units outputted at the end of each recipe. Resource units. Required
        dumpExcess = false  // Defaults to false, usually not even used unless the part has a waste output and can choose to store it instead
    }
	OUTPUT_MATERIAL
	{
		name = Raw Bloom Iron  // Name of the material to output
		shape = Bloom  // Shape of the material to output
		size = 0.25x0.20x0.12  // Size of the material to output (usually meters are used for most things, depends on what size format the material suggests)
		amount = 2  // The output amount (duplicates) of the material, defaults to 1
		PARAMS  // Required parameters of the material (unless the material has none)
		{
			source = SLaterite  // Each parameter is parameter = value
			derivedParam = DERIVE  // Derive the derivedParam parameter at this moment. If this isn't done, it is derived at the end.
			var = derivedParam*5  // Parameters can use KMathExpr expressions
			// All parameters are derived/assigned/calculated from top to down
		}
		outVolume = 0.006  // Output volume of the material, essentially a manually calculated size. Must be in meters cubed
	}

    // Other variables
    recipeTime = 100  // Seconds to complete one recipe. Required
    useSuitCell = true  // Only used by the partEVA type, this will let the converter use the suit cell.
    controlRules = EVA+PAW  // EVA, PAW, or EVA+PAW. Controls where the control buttons will show up. Defaults to PAW
    workersEngineers = 2  // Engineer Kerbals to operate the ISRU. Defaults to 0
    workersPilots = 2  // Pilot Kerbals to operate the ISRU.  Defaults to 0
    workersScientists = 1  // Scientist Kerbals to operate the ISRU.  Defaults to 0
    workersType = EVA+CREW  // EVA, CREW, or EVA+CREW. Controls where the workers are detected and used. Defaults to EVA
}
```

### KhemistryAdvancedStorage
A RESOURCE node that can store one resource only, have multiple variants like a B9 part switch module, or store multiple things at once using the same volume. Has a filter on what resources it supports, ability to charge, ability to consume resources passively, results when either of the previous conditions are not satisfied, and maximum input/output rates, however the latter is not yet implemented. Note that it will void things if they are not allowed to come in/out.

Here is an example config:

```
MODULE
{
	name = KhemistryAdvancedStorage
    storageType = multiShared  // Can be type or storageType. "single" stores one resource, "multi" stores multiple and can be configured, "multiShared" stores multiple all at the same time
	maximumResources = 1000.0  // Maximum resources it can hold in total. This will be shared for multiShare types but per-resource for others.
	chargingRequired = true    // Does the container need to be charged to be used
	passiveConsumption = true  // Does the container have a passive consumption
	maxInputRate = 10.0        // Maximum transfer rate to the container. Do not include if you want it to be unlimited
	maxOutputRate = 10.0       // Maximum transfer rate from the container. Do not include if you want it to be unlimited
	chargeRate = 50.0          // Percent per second to fill charge (50 = 2 seconds to full). Not required if charging is disabled
	chargeDecayRate = 5.0      // Percent per second to lose charge when storage can no longer charge. Not required if charging is disabled
    filledUnpoweredResult = boiloff,1         // What will happen if the storage is not on but has a resource. Possible options are listed below
    passiveUnsatisfiedResult = destroy,500    // What will happen if the storage cannot consume resources as part of passive consumption. Possible options are listed below
                                              // off = The container will turn off
                                              // void = All resources will be voided
                                              // destroy,50 = The part will blow up with the specified power
                                              // boiloff,1 = All resources will slowly (or not) disappear at the specified amount per second.
                                              // Note that boiloff can only be applied to filledUnpoweredResult because passiveUnsatisfiedResult is only checked once and the container turns off.
                                              // Also the fields can have double quotes (") around them but that is not recommended to do.

	SUPPORTED_RESOURCES        // Resource the container supports and can hold at the same time.
	{                          // More than one entry with single type will error out and remove all after the first one.
		name = LiquidFuel      // If it isn't present, the part will error out and the storage will not show up.
		name = Oxidizer
		name = MonoPropellant
	}

	PASSIVE_CON_NAMES          // Resources used for passive consumption. Not required if passive consumption is disabled
	{
		name = ElectricCharge
	}
	PASSIVE_CON_AMOUNTS        // Amount of each resource used for passive consumption (per second). Not required if passive consumption is disabled
	{
		amount = 0.5
	}

	CHARGE_CON_NAMES           // Resources used for charge consumption. Not required if charging is disabled
	{
		name = ElectricCharge
	}
	CHARGE_CON_AMOUNTS         // Amount of each resource used for charge consumption (per second). Not required if charging is disabled
	{
		amount = 5.0
	}
}
```

### KhemistryFluidCell
Used to create a part that can carry specific resources. Should only be used for EVA-related items.

- `ResourceMaxAmount`, default 100.0: Maximum amount of resources in `volume` units the cell can carry.
- `TransferDistance`, default 10.0: Maximum distance in meters from the kerbal the cell can transfer resources to.
- `SUPPORTED_RESOURCES`: A node with the allowed resources, represented by `name` values. This is the internal `name` value of a RESOURCE_DEFINITION that the cell is able to carry. Having multiple will make the cell only support certain groups of resources, for example if the groups are A, B and A, C, adding B will make the fluid cell disallow C and only allow A.
- `SUPPORTED_RESOURCES_SINGULAR`: `SUPPORTED_RESOURCES` but every resource inside is its own group.

### KhemistryMaterialStorage
Stores material instances like KhemistryAdvancedStorage, but lacks many of its features.

### KhemistryDegradingBattery
A battery that degrades over time and reduces its maximum capacity to 0. Can work with any resource.

**WARNING**: This module will soon be merged into KhemistryAdvancedStorage and KhemistryFluidCell and removed.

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
    model = Mod/coolModel.mu     // The model to use for the deposit. Have a parent DepositRoot object for the center-bottom point of the deposit and put the mesh object as its child.
}
```

### KhemistryUDeposit
The underground version of a KhemistryDeposit, created with deposit type `underground`. Has a start depth and a function to see if a depth is inside of it. One of these is also added as a pair to a `surface` type deposit.

### KhemistryGDeposit
The aboveground version of a KhemistryDeposit, created with deposit type `surface` and `surfaceOnly`. Has a function to see if a depth is inside of it, but it is different from the underground deposit as this one does not have a start depth. It also has a variable for a pair underground deposit used by a `surfaceOnly` type deposit.

### KMathExpr
A static class that parses and verifies mathematical expressions used in various places.

### KSharedMainMenu
Like KShared but loads all deposit definitions, materials, recipes, and other data that can be accessed after the entire game loads.

### KhemistryMaterial
A material definition containing its name, allowed shapes, and parameters. Here is a config with a top-level node defining one:
```
KHEMISTRY_MATERIAL
{
    name = Raw Bloom Iron  // Unique name of the material, used in displays and identification
    SHAPES
    {
        name = Bloom  // List of allowed shapes for the material
        name = Ingot
    }
    PARAMS  // List of the material's parameters and their default values
    {
        slag = 18.1  // Parameters can be numbers or strings
        porosity = 20
        source = none

        carbon = 0.1
        phosphorus = 0.05
        sulfur = 0.03
        nickel = 0
        copper = 0

        // Adding DER to the start of a parameter makes it a derived parameter
        // It is calculated with the KMathExpr after DER before any parameter accessing
        // They cannot be set but can optionally use "param = DERIVE" to be forcefully derived
        // Parameters are parsed from top to down so this could make it possible to use
        //a derived parameter when setting another (all derivable parameters are re-derived
        //after all assigning is complete)
        metal = DER100-slag
        ironMetal = DER100-carbon-phosphorus-sulfur-nickel-copper
        metallicIron = DERmetal*ironMetal/100
    }
    
    // Parameter merging equations for contaminated MaterialStorage material merges
    PARAM_MERGING
    {
        copper = copper*2+copperO+amountO  // Parameters, amount, and volume of the other material can be accessed with an O at the end
        metal = DERIVE  // Forcefully derive a parameter at this point
        // No merging equation defaults to averaging
        // ((param*amount)+(paramO*amountO))/(amount+amountO)
    }
}
```

### KhemistryMaterialInstance
An instance of a KhemistryMaterial that has set parameters, size, volume, amount, and a specific shape. It can be stored in KhemistryMaterialStorage.

### KhemistryRuntimeData
A class containing various runtime data for KhemistryISRU's conditions.