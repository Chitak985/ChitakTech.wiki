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

## Khemistry Live Debug Tool for Codex

This development tool connects Codex to the KSP test instance at
`C:\Users\name\Desktop\v1 test`. It consists of two deliberately separate programs:

- `Khemistry.DebugBridge.dll` runs inside KSP and accesses KSP, Unity, Khemistry, and
  Parallax on Unity's main thread.
- `KhemistryDebugMcp.exe` is a local MCP server used by the `khemistry-debug` Codex
  plugin. It never loads KSP assemblies itself.

The programs communicate through a per-process Windows named pipe. On startup, the
bridge writes a discovery file containing a random 256-bit session token to
`%TEMP%\khemistry-debug-session.json`. The pipe accepts only the current session's
token. The discovery file is removed when the bridge shuts down normally and stale
files are safely rejected when no matching pipe exists.

The bridge is a separate development DLL under `Khemistry\Debug\Plugins`. That folder
is ignored by the repository's normal `Debug/` ignore rule, so the bridge is present in
the symlinked test GameData but is not included in ordinary source commits or release
packages. Remove that folder to disable all in-game debug access.

### Build and update

Run from PowerShell:

```powershell
& .\Tools\Install-KhemistryDebugTool.ps1
```

The script builds the regular Khemistry DLL, builds and installs the bridge into the
symlinked mod, builds the MCP server, and updates the already-scaffolded personal plugin
at `%USERPROFILE%\plugins\khemistry-debug`.

After changing the MCP tool definitions or plugin files, reinstall the plugin and start
a new Codex task so the new server definition is loaded. Changes confined to the KSP
bridge require restarting KSP because Unity does not unload assemblies.

### Available operations

- Check/launch the configured KSP instance and read its current scene.
- List loaded parts and stable part flight IDs/module indexes.
- Inspect stock resources plus AdvancedStorage, fluid cells, material storage, kerbal
  suit cells, and Khemistry converters.
- Select a recipe and turn on/start/stop a converter.
- Run a bounded converter observation that captures state before and after plus recent
  Khemistry log messages.
- Enumerate nearest active Parallax collider instances, including exact scatter name,
  generated scale, position index, quad ID, distance, and collider state.
- Read recent KSP logs and request screenshots.

All KSP object access is queued and executed by `Update()` on Unity's main thread. A
command times out after 30 seconds if the game is frozen or the main thread is blocked.
Individual converter tests are capped at three minutes.

### Recommended workflow

1. Use `status`; use `launch_ksp` if necessary.
2. Load a dedicated test save and flight. Main-menu inspection correctly reports that
   no active vessel exists.
3. Use `list_parts`, then pass its `flightId` and module `index` to inspection or action
   tools.
4. Inspect before invoking a state-changing tool.
5. Use `run_converter_test` for repeatable converter checks, then inspect storage and
   logs. Capture a screenshot when visual state matters.

The bridge does not currently click stock UI, load a save from the main menu, teleport
vessels, edit arbitrary fields, execute arbitrary C#, or shut down KSP. Those omissions
keep the first version bounded and prevent accidental damage to normal saves. Full
flight setup can be added later as named, allowlisted test scenarios rather than as a
general remote console.

### Troubleshooting

- If `status` reports no bridge, confirm
  `GameData\Khemistry\Debug\Plugins\Khemistry.DebugBridge.dll` exists and restart KSP.
- If KSP exits while loading, inspect `KSP.log` for `[Khemistry Debug]` or assembly-loader
  errors and verify that the bridge was built against the same test instance.
- If Codex does not show the tools, reinstall `khemistry-debug@personal` and start a new
  task. MCP tools are discovered when the task starts.
- A stale `%TEMP%\khemistry-debug-session.json` can be deleted while KSP is closed; the
  next launch recreates it.

## Khemistry Config Nodes
This includes every config used by Khemistry with every supported value. Some important things to know:
- **KMathExpr Expressions**: This is supported by some values and allows you to do mathematical expressions with a variety of variables. You can see every function and constant at the top of the [KMathExpr.cfg source file](https://github.com/Chitak985/khemistry/blob/main/KhemistryDLLs/Khemistry/KMathExpr.cs).
- **General Expressions**: These expressions are used in most places. They are simple strings but anything in square brackets is parsed as a KMathExpr expression. Below are some examples:
```
param = string[2*2+param]
amount = [inputAmount*2]
size = Radius-[radius*2]
outVolume = [PI*Pow(radius,2)*height]
derivedParam = DER[amount*volume]
mergeParam = [(mergeParam*amount)+(mergeParamO*amountO)]
radius = [(INMAT:main:radius)*2]
```
- **Parameter Comparison Equations**: Equations used for comparing the value of a parameter for things like parameter requirements. They are always set as a value of a parameter config value. The comparisons compare with a constant `double` type number and do not use KMathExpr expressions. Here are the options:
  - `param = test`: Exact string-based match. Only comparison that doesn't require the parameter to be numeric.
  - `param = M1.0`: More than
  - `param = L-2.0`: Less than
  - `param = EM0.0`: More than or equal to
  - `param = EL-12411`: Less than or equal to
- **General Charging Logic**: Charging format and logic that is common across Khemistry part modules. Here is how it is defined in a config:
```
// The length of CHARGE_CON_NAMES and CHARGE_CON_AMOUNTS must match
CHARGE_CON_NAMES  // If not included, the part will not have charging.
{
    name = LVEnergy  // Each value is a resource to consume while charging
}
CHARGE_CON_AMOUNTS  // If not included, the part will not have charging.
{
    amount = 1  // Each value is how many units to consume of that resource every charging seconds
}
chargeRate = 50  // Percent per second to increase the charge by. Defaults to 0, making it impossible to charge.
chargeDecay = 70  // Percent per second to decrease the charge by if there are no resources to charge with. Defaults to 0, making it impossible to lose any charge.
```

### Kerbal Logic (PartModule)
Adds Kerbal-side functionality like fluid cells and EVA ISRU. Added by a patch so you shouldn't really need to add/modify this.
```
MODULE
{
    name = KhemistryKerbal
    SUIT_CELL  // Configure the resource suit cell
    {
        maxAmount = 5.0  // Maximum total resource amount in resource units, defaults to 0
        transferDistance = 2.0  // Maximum transfer distance in meters, defaults to 10

        // Supported resources by the cell
        // Multiple nodes can create resource groups
        // Empty nodes are ignored
        SUPPORTED_RESOURCES
        {
            name = GSOre
            name = GSWaste1
            name = GSSortedOre
        }
    }
    MATERIAL_SUIT_CELL  // Configure the material suit cell
    {
        volume = 0.01  // Maximum stored volume in meters cubed, defaults to 0
        transferDistance = 2.0  // Maximum transfer distance in meters, defaults to 2
        ALLOWED_MATERIAL  // A supported material by the cell
        {
            name = Lodestone  // Required, name of the allowed material
            SUPPORTED_SHAPES  // The supported shapes of the material
            {  // Empty nodes are skipped
                name = Sphere
            }
            PARAM_REQUIREMENTS  // Parameter requirements of the material, optional
            {  // Empty nodes are skipped
                param = EM1.0  // Parameter Comparison Equations are used
            }
        }
    }
}
```

### ISRU (PartModule)
KhemistryISRU is the ISRU of all ISRUs, this module can do it all. Recipe loading, per-biome behavior, charging, maintenance issues, kerbal workers, EVA-based ISRU, and much more! This module is the result of combining all the previous Khemistry ISRU subtypes like KhemistryEVAAdvancedISRU, KhemistryRecipeISRU, KhemistryAdvancedISRU, and others into a single part module.

If recipeType is kerbalEVA, the converter runs on a kerbal and uses its suit fluid cell. It is loaded by a KhemistryISRU module with that same recipeType as a part module on the kerbal. This disables worker functionality and maintenance.

If recipeType is partEVA, the converter runs on an inventory part inside the kerbal's inventory. It can use the suit fluid cell and/or the fluid cell on that same part. This also disables worker functionality and maintenance.

```
MODULE
{
	name = KhemistryISRU

    ConverterName = Cooler  // Name of the converter. Defaults to Converter or Kerbal if type is kerbalEVA
    StartActionName = Start Cooler  // Name of the converter start button. Defaults to Start working
    StopActionName = Stop Cooler  // Name of the converter stop button. Defaults to Stop working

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

	useSuitCell = true  // Only used by the partEVA type, this will let the converter use the suit cell. Defaults to false.
	// Fields below will error out when set if the ISRU is kerbalEVA or partEVA
	maxInteractionDistance = 2  // Meters. Defaults to 7. Controls how far away the ISRU can be interacted with.
	maxDisplayDistance = 2  // Meters. Defaults to 10. Controls how far away the ISRU will show its display fields like recipe progress.
    workersCrewSamePart = false  // If workersType is CREW or EVA+CREW, this will only check those that are on the same part as the ISRU. Defaults to false
}
```

### ISRU Recipe (Top Level Node)
Recipe used and loaded by KhemistryISRU.

```
KHEMISTRYISRU_RECIPE
{
    name = Cooling Recipe Name  // Required recipe name. Shows up in the recipe selector

    recipeType = cooling  // Defaults to NONE
    recipeSubtype = big  // Defaults to NONE
    recipeSubsubtype = highHeat  // Defaults to NONE
    // Multiple recipeType, recipeSubtype, and recipeSubsubtype can be included

    // Charging
    // Uses General Charging Logic

    // ParallaxContinued-related things
    PARALLAX_SCATTER  // Multiple nodes are more options of scatters to destroy
    {
        name = OakTree  // Name of the scatter required to destroy when using the recipe. This config key can also be named scatter
    }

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
        id = mat1  // The unique ID of the node. Used to access variables from it. Not defining this will make the input material hidden.
        name = Water  // Required, name of the material to use
        shape = Fluid  // Required, the required shape of the material to accept
        size = 1  // Required, the exact size of the material to accept
        amount = 2  // Defaults to 1, the amount of the material to consume, must be >0

        PARAM_REQUIREMENTS  // Optional, any parameter requirements are here
        {
            param = EM1.0  // Parameter Comparison Equations are used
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
		id = mat1  // The unique ID of the node. Used to access variables from it. Not defining this will make the output material hidden.
		name = Raw Bloom Iron  // Name of the material to output
		shape = Bloom  // Shape of the material to output
		size = 0.25x0.20x0.12  // Size of the material to output (usually meters are used for most things, depends on what size format the material suggests)
		amount = 2  // The output amount (duplicates) of the material, defaults to 1
		PARAMS  // Required parameters of the material (unless the material has none)
		{
			source = SLaterite  // Each parameter is parameter = value
			derivedParam = DERIVE  // Derive the derivedParam parameter at this moment. If this isn't done, it is derived at the end.
			var = derivedParam*5  // Parameters can use KMathExpr expressions
			cool = (INMAT:mat1:amount)*2  // This accesses a variable "amount" from INPUT_MATERIAL with id "mat1"
			cool = (OUTMAT:mat1:amount)*2  // This accesses a variable "amount" from OUTPUT_MATERIAL with id "mat1"
			// All parameters are derived/assigned/calculated from top to down
		}
		outVolume = 0.006  // Output volume of the material, essentially a manually calculated size. Must be in meters cubed
	}

    // Other variables

    // Seconds to complete one recipe. Required
    // This is actually a General Expression with no variables other than the
    // INMAT and OUTMAT variable import syntax
    recipeTime = [100+(INMAT:mat1:amount)*2]

    useSuitCell = true  // Only used by the partEVA type, this will let the converter use the suit cell.
    controlRules = EVA+PAW  // EVA, PAW, or EVA+PAW. Controls where the control buttons will show up. Defaults to PAW
    workersEngineers = 2  // Engineer Kerbals to operate the ISRU. Defaults to 0
    workersPilots = 2  // Pilot Kerbals to operate the ISRU.  Defaults to 0
    workersScientists = 1  // Scientist Kerbals to operate the ISRU.  Defaults to 0
    workersType = EVA+CREW  // EVA, CREW, or EVA+CREW. Controls where the workers are detected and used. Defaults to EVA
}
```

### AdvancedStorage (PartModule)
A RESOURCE node that can store one resource only, have multiple variants like a B9 part switch module, or store multiple things at once using the same volume. Has a filter on what resources it supports, ability to charge, ability to consume resources passively, and results when either of the previous conditions are not satisfied.

Rates `maxInputRate` and `maxOutputRate` are aggregate units per second across all resource names and callers, evaluated per physics tick; a negative rate means unlimited.

Do not combine with RESOURCE nodes adding a storage-supported resource as the module will treat them as its legacy version and error out a lot trying to load it. Unrelated tanks remain unchanged and are perfectly fine.

**Code-related information:**

`KhemistryAdvancedStorage` stores contents in a private resource-name/amount dictionary.
It does not create `PartResource` tanks or stock resource bars. Its existing Contents
display remains available; mass and cost include the stored resources.

KhemistryISRU vessel transfers and AdvancedStorage charging/passive consumption use
the internal network, with ordinary KSP tanks as fallback. Suit and fluid-cell nearby
selectors can directly transfer to/from AdvancedStorage. EVA converters retain their
existing suit/held-cell routing; this does not grant automatic access to nearby vessels.

Module API:

- `GetStoredResources()` returns a copy of the dictionary.
- `GetStoredAmount(name)` reads actual contents, even when blocked.
- `GetAvailableAmount(name)` and `GetAvailableSpace(name, fillAmount = 1)` include
  current state, rates and capacity restrictions.
- `TakeResource(name, amount)` and `PutResource(name, amount)` return positive units moved.
- `RequestStoredResource(name, signedAmount)` follows KSP's sign convention: positive
  consumes, negative produces; its return has the same sign as the actual transfer.

For vessel-wide access use
`KhemistryResourceNetwork.Request(part, name, signedAmount, flowMode)`. It checks
same-vessel connectivity, NO_FLOW/crossfeed restrictions, visits internal containers
in resource-priority order, then lets KSP handle any remainder in ordinary tanks.
Callers needing an immediate all-or-nothing transaction may supply a
`List<KhemistryResourceNetwork.Transfer>` and call `Rollback(list)` on failure.
Rollback returns each transfer to its exact source and refunds its rate allowance.
Do not retain rollback lists across frames or roll back a successful transaction.

A flight addon wraps the default `IResourceBroker` used by stock `BaseConverter` /
`ResourceConverter`. Their normal recipe input and output operations can then read,
consume, and fill internal AdvancedStorage, subject to the same access restrictions.
No placeholder, hidden, or temporary stock tanks are created. Normal stock tanks
continue to work through the original broker.

Shared capacity/rate quotas are reserved across a converter's resource names to keep
one output from taking another's promised space. This is conservative: uneven
multi-output recipes may run more slowly than an optimally allocated container.

This is **not** a global patch of `Part.RequestResource`. Engines, stock transfer UI,
stock catalyst/requirement checks that read tank totals directly, unloaded/background
simulation, and mods using their own brokers are not automatically integrated. Other
mods can explicitly use the public APIs above. The bridge leaves custom brokers alone
and logs an error if the expected KSP broker fields are unavailable.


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

	STORED_RESOURCE  // A preloaded resource set after spawning the part
	{
		name = O2
		amount = 1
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

### FluidCell (PartModule)
Used to create a part that can carry specific resources. Should only be used for EVA-related items.

```
MODULE
{
    name = KhemistryFluidCell
    ResourceMaxAmount = 75.0  // Default is 100.0. Maximum amount of resources in volume units the cell can carry.
    TransferDistance = 5.0  // Default is 10.0. Maximum distance in meters from the kerbal the cell can transfer resources to.
    // A node with the allowed resources, represented by name values. This is the internal name value of a RESOURCE_DEFINITION that the cell is able to carry. Having multiple will make the cell only support certain groups of resources, for example if the groups are A, B and A, C, adding B will make the fluid cell disallow C and only allow A.
    SUPPORTED_RESOURCES
    {
        name = Uranium238
        name = Uranium235
    }
    SUPPORTED_RESOURCES_SINGULAR  // Every resource in this is its own SUPPORTED_RESOURCES group
    {
        name = UltradenseXenonGas
    }
}
```

### MaterialStorage (PartModule)
Stores material instances like KhemistryAdvancedStorage, but lacks many of its features.

```
MODULE
{
	name = KhemistryMaterialStorage
	volume = 0.21  // Volume often in meters cubed, taken up by the outVolume outputs from ISRU
	SUPPORTED_NAMES  // Supported material names for storage, required and can only be one of them
	{  // Empty will record no material names and error out
		name = Raw Bloom Iron
		name = Iron-Nickel-Copper Alloy
	}
	SUPPORTED_SHAPES  // Supported material shapes for storage, required and can only be one of them
	{  // Empty will record no material shapes and error out
		name = Bloom
	}
	PARAM_REQUIREMENTS  // Parameter requirements of the material, optional
	{  // Empty node will error out
		param = EM1.0  // Parameter Comparison Equations are used
	}
}
```

### DegradingBattery (PartModule)
A battery that degrades over time and reduces its maximum capacity to 0. Can work with any resource.

**WARNING**: This module will soon be merged into KhemistryAdvancedStorage and KhemistryFluidCell and removed.

### Deposit Definition (Top Level Node)
Defines what is essentially a point with resources, size, and a model.

```
KHEMISTRY_RESOURCE_DEPOSIT
{
    type = surface               // Can be surface (surface and underground deposit), surfaceOnly (only surface deposit), or underground (only underground deposit). Will fail to load if this is not defined.
    render = true                // Only checked for surface and surfaceOnly, this will render a model at where the deposit is if true. Defaults to false.
    model = Mod/coolModel.mu     // The model to use for the deposit. It must have a parent DepositRoot object for the center-bottom point of the deposit and put the mesh object as its child.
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

### Material Definition (Top Level Node)
A material definition containing its name, allowed shapes, and parameters.

```
KHEMISTRY_MATERIAL
{
    name = Raw Bloom Iron  // Required unique name of the material, used in displays and identification
    SHAPES  // List of allowed shapes for the material, errors out if not present
    {  // Empty node causes no shapes to be added and errors out
        name = Bloom
        name = Ingot
    }
    PARAMS  // List of the material's parameters and their default values, optional if material has no parameters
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
    
    // Parameter merging equations for contaminated MaterialStorage material merges, optional
    PARAM_MERGING
    {
        copper = copper*2+copperO+amountO  // Parameters, amount, and volume of the other material can be accessed with an O at the end
        metal = DERIVE  // Forcefully derive a parameter at this point instead of at the end
        // No merging equation defaults to averaging
        // ((param*amount)+(paramO*amountO))/(amount+amountO)
    }
}
```

### Parallax Tree Scatter Entry (Top Level Node)
An entry for Khemistry that defines a ParallaxContinued tree scatter. Used for chopping down trees and other interactions.

```
// Good idea to have this NEEDS
KHEMISTRY_PARALLAX_TREE:NEEDS[ParallaxContinued]
{
    body = Kerbin  // Body the tree spawns on
    scatter = OakTree  // Name of the tree
    trunkRadius = 1.3384  // Radius in meters of the trunk
    trunkHeight = 19.224249  // Height in meters of the trunk
}
```