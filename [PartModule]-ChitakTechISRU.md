# ChitakTechISRU

ChitakTechISRU is the ISRU of all ISRUs, this module can do it all: recipes, per-biome behavior, charging, maintenance issues, kerbal workers, EVA-based ISRU, and much more!

If recipeType is kerbalEVA, the converter runs on a kerbal and uses its suit fluid cell. It is loaded by a ChitakTechISRU module with that same recipeType as a part module on the kerbal. This disables ordinary worker requirements and converts PINPUT_RESOURCE powerfail MAINT to VOID. Configured MAINTENANCE stages and their repair requirements are supported.

If recipeType is partEVA, the converter runs on an inventory part inside the kerbal's inventory. It can use the suit fluid cell and/or the fluid cell on that same part. The same ordinary-worker and powerfail-MAINT restrictions apply; configured MAINTENANCE stages remain supported, with repair controls in the held converter menu.

```
MODULE
{
	name = ChitakTechISRU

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

	// Any CHITAKTECHISRU_RECIPE values/nodes to override/merge/add. Most nodes are added unless they are incompatible (same resource name resource input will override), and all values that can't be defined multiple times are always overridden.

	// Recipes added locally to this part, in addition to any recipes loaded by recipeTypes and RECIPE_NAMES.
	// These are just CHITAKTECHISRU_RECIPE nodes without recipeType, recipeSubtype, and recipeSubsubtype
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

## Recipes

Top-level nodes used and loaded by the ISRU. These contain recipe information such as inputs, outputs, passive consumption, biome/planet configurations, etc.

```
CHITAKTECHISRU_RECIPE
{
	name = Cooling Recipe Name  // Required recipe name. Shows up in the recipe selector

	recipeType = cooling  // Defaults to NONE, kerbalEVA and partEVA behave differently
	recipeSubtype = big  // Defaults to NONE
	recipeSubsubtype = highHeat  // Defaults to NONE
	// Multiple recipeType, recipeSubtype, and recipeSubsubtype can be included
	// Having multiple recipeType with a kerbalEVA and/or partEVA recipe type is not recommended as it may cause problems

	// Charging
	// Uses General Charging Logic for charge resources and chargeRate.
	chargeThreshold = 90  // Minimum charge percentage for the ISRU to function; inclusive, defaults to 90.
	chargeDecayRateInactive = 10  // Percentage points/second while on, ready, and not working. Defaults to 0.
	chargeDecayRateActive = 2  // Percentage points/second while working without charging. Defaults to 0.
	chargeWhileRunning = false  // Allow charging and work together once at the threshold. Defaults to false.

	// Settings
	// These are configurable variables by the player in a selector menu.
	// Can be used in General Expressions and INPUT_MATERIAL conditions with (SETTING:varName)
	SETTING
	{
		name = Radius  // name of the setting, shown in selector as "{name}: {value}"
		min = 1  // default to 0, minimum value of the setting
		max = 2  // default to 100, maximum value of the setting
		mul1 = 2  // default to 10, multiplier of the second amount changer button
		mul2 = 5  // default to 100, multiplier of the third (right-most or left-most) amount changer button
		default = 1  // default to min, default value of the setting
		step = 0.1  // default to 1, step used by the amount changing buttons
		var = radius  // the variable name to use for the setting, must be alphanumeric
	}
	// A different type of setting that appears as a dropdown.
	// Can be used in strings inside a recipe that won't affect which is loaded with (SETTING:varName)
	// Attempting to use these in a numeric expression or an id value of an input/output material node will log an error and break everything
	SETTING
	{
		name = Resource  // Name of the setting, shown in selector as "{name}: {value}"
		var = varName  // The variable name to use for the setting, must be alphanumeric
		OPTIONS  // Options included in the dropdown
		{
			option = Water
			option = KerbinSand
		}
		OPTIONS_DISPLAY  // Optional display-only labels, in exactly the same order
		{
			name = Fresh Water
			name = Kerbin Sand
		}
	}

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

            // All of the following are optional and must be finite and non-negative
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
			speedMul = 1.0  // Multiplies recipeTime. Must be positive
			chargeRateMul = 1.0  // Multiplies chargeRate
			chargeDecayMul = 1.0  // Multiplies normal chargeDecayRate (recipe name: chargeDecay)
            chargeDecayRateInactiveMul = 1.0  // Multiplies idle decay
            chargeThresholdMul = 1.0  // Multiplies threshold; final percentage clamped to 0–100
			chargeConMul = 1.0  // Multiplies charge consumption resource amount
			passivePeriodMul = 1.0  // Multiplies the period in all PINPUT_RESOURCE. Must be positive
			workersEngineersMul = 1.0  // Multiplies workersEngineers
			workersPilotsMul = 1.0  // Multiplies workersPilots
			workersScientistsMul = 1.0  // Multiplies workersScientists
            maxInteractionDistanceMul = 1.0  // Multiplies maxInteractionDistance
            maxDisplayDistanceMul = 1.0  // Multiplies maxDisplayDistance

			// INPUT_RESOURCE and OUTPUT_RESOURCE nodes here are enabled only while
            // this biome config is active. Crossing into another biome removes them and
            // fully resets the converter like a forced VOID powerfail.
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
        id = mat1  // Optional unique ID used to access this material through INMAT expressions. Without an ID, the material is still consumed but cannot be referenced by INMAT.
        name = Water  // Required, name of the material to use
        shape = Fluid  // Required, the required shape of the material to accept
        size = 1  // Required, the exact size of the material to accept
        amount = 2  // Defaults to 1, the amount of the material to consume, must be >0

        // Optional, any parameter requirements are here
        // PARAMS is a valid alias for it, but you cannot include both nodes
        // No supported variables, only (SETTING:var) syntax is available
        // If this doesn't pass, the recipe is rejected and the material and its parameters are logged
        // While randf is supported, using it will evaluate it very inconsistently
        PARAM_REQUIREMENTS
        {
            param = EM(SETTING:radius)*2  // General expression after EM/EL/L/M; no square brackets
            param = EM2  // More than or equals to
            param = EL2  // Less than or equals to
            param = M2  // More than
            param = L2  // Less than

            strparam = hello[1+2]  // Direct comparison, can also use general expressions in brackets
        }
    }

	// Passive inputs of the ISRU, consumed with a fixed period
	PINPUT_RESOURCE
	{
		name = KerbinAir  // Resource to consume every period seconds
		amount = 0.043  // Amount of the resource in resource units to consume every period seconds
		period = 1  // Consume the resource every period seconds. Defaults to 1

		// powerfail can be one of the following and defaults to PAUSE:
		// PAUSE (pauses the converter until PINPUT_RESOURCE resources can be consumed again)
		// STOP (PAUSE but resets recipe progress and refunds PINPUT_RESOURCE amounts already consumed during the current batch)
		// VOID (PAUSE but resets recipe progress and does not refund anything)
		// MAINT (VOID but requires an Engineer kerbal to press a button to start running again. Note that this is different from a MAINTENANCE node)
		// EXPLODE,n,t (the part explodes, where n is the range in meters, t is the temperature at the center)
		powerfail = VOID
        	ignorePowerfail = false  // This resource will not powerfail at all, meaning when this resource runs out the converter will keep running
	}

    // There must be at least one output node for the recipe to work
    OUTPUT_RESOURCE
    {
        name = HeavyOil  // Resource outputted at the end of each recipe. Required
        amount = 0.1  // Resource units outputted at the end of each recipe. Resource units. Required
        dumpExcess = false  // Defaults to false, usually not even used unless the part has a waste output and can choose to store it instead
    }
	OUTPUT_MATERIAL
	{
		id = mat1  // Optional unique ID used to access this material through OUTMAT expressions. Without an ID, the material is still produced but cannot be referenced by OUTMAT.
		name = Raw Bloom Iron  // Name of the material to output
		shape = Bloom  // Shape of the material to output
		size = 0.25x0.20x0.12  // Size of the material to output (usually meters are used for most things, depends on what size format the material suggests)
		amount = 2  // The output amount (duplicates) of the material, defaults to 1
		PARAMS  // Optional parameter assignments. Omitted parameters use the material definition's defaults.
		{
			source = SLaterite  // Each parameter is parameter = value
			derivedParam = DERIVE  // Derive the derivedParam parameter at this moment. If this isn't done, it is derived at the end.
			var = [derivedParam*5]  // Square brackets insert a CTMathExpr result into the string
			inputAmount = [(INMAT:mat1:amount)*2]  // Accesses amount from INPUT_MATERIAL id "mat1"
			outputAmount = [(OUTMAT:mat1:amount)*2]  // Accesses amount from OUTPUT_MATERIAL id "mat1"
			// All parameters are derived/assigned/calculated from top to down
		}
		outVolume = 0.006  // Output volume of the material, essentially a manually calculated size. Must be in meters cubed
	}

	// CargoParts use different inventories depending on recipeType:
	// If it is kerbalEVA, the kerbal's inventory is used
	// If it is partEVA, the holding kerbal's inventory is used
	// Otherwise, the inventory on the same part as the module is used. It cannot output or take cargo from anywhere else on the vessel
	
	// Use a CargoPart as an input for the ISRU
	INPUT_CARGOPART
	{
		name = evaRepairKit  // Internal name of the part the CargoPart is
		// General Expression, does not use brackets.
		// Must result in a whole, non-negative number and defaults to 1
		// If ends up as 0 it will skip the node instead
		amount = 1
	}
	// Output a CargoPart when the recipe finishes
	OUTPUT_CARGOPART
	{
		name = evaRepairKit  // Internal name of the part the CargoPart would be
		amount = 2*(SETTING:quantity)  // Same as in input
	}

    MAINTENANCE
    {
        name = Screws  // Name of the maintenance type
        statusOptimal = Like New  // The optimal, initial status shown when no maintenance is needed yet
        STAGE  // Stage of maintenance, usually of different severity. There can be multiple
        {
            order = 1  // Unique order of the stage, stages with the highest order happen first, lowest order happens last.
            status = Normal  // Name of the stage displayed to the player. Required and must be non-empty
            time = 500  // Seconds from the last maintenance stage for this to happen. Required and must be finite and positive. If the stage is the first in order, the timer begins immediately if the conditions allow it to
            tickRuntime = true  // Actual time spent advancing recipe progress
            tickOff = false  // Time while the converter is off
            tickCharging = false  // Time while the converter is in Charging state
            tickReady = false  // Time while on, ready to operate, and idle
            tickWorking = false  // Time while started, including waiting for inputs/output space
            ignoreOrder = true  // Defaults to false, this ignores order and lets the maintenance time happen in parallel. If it hits and is then fixed, the maintenance stage before it in order is activated. Fixing another stage does not reset ignoreOrder=true stage timers
            chance = 0.9  // Defaults to 1 and must be between 0 and 1 (inclusive), the decimal percentage chance of the issue actually occurring when the time comes. This resets the timer back to 0 if it fails

            // Required maintenance stage order conditions, any of the values can repeat multiple times.
            // These are only checked while the timer is attempting to run, if the stage is the active one they do not affect it
            // Multiple condition values are combined with an AND
            // Below would be represented as (order == 10 && order == 42 && order == 26) && (order == 8 || order == 9) && (order != 99)
            requiredOrdersAND = 10,42,26  // Can accept infinite values with , as the separator
            requiredOrdersOR = 8,9  // Can accept infinite values with , as the separator
            requiredOrderNOT = 99  // Accepts a singular value

            // All of the BIOME_CONFIG multipliers go here. These are applied along with the actual biome multipliers and any missing ones default to 1

            RESOURCE_TO_FIX  // The resource required to fix this maintenance stage. Multiple and none are both supported
            {
                name = Tape3000  // Resource name
                amount = 2  // How many units of the resource are required
            }
            // Same as RESOURCE_TO_FIX but the resource is not consumed when fixing, just required to be on the vessel.
            // Multiple and none are both supported.
            // If a resource is consumed and is NC at the same time, the RESOURCE_TO_FIX will be consumed and then the RESOURCE_TO_FIX_NC is checked
            RESOURCE_TO_FIX_NC
            {
                name = Welder2  // Resource name
                amount = 1  // How many units of the resource are required
            }

            fixTime = 10  // Seconds to fix this maintenance issue. If another issue happens while repairing, the repair is stopped. Defaults to 0, which will mean it happens instantaneously.
            autoFix = true  // Defaults to false, this would allow the issue to attempt to fix itself automatically
            canFix = true  // Defaults to true. If false, everything fixing-related is ignored and this maintenance stage cannot be fixed at all.

            fixersEngineers = 1  // Defaults to 0 and must be non-negative. Engineers required to fix the issue
            fixersPilots = 1  // Defaults to 0 and must be non-negative. Pilots required to fix the issue
            fixersScientists = 1  // Defaults to 0 and must be non-negative. Scientists required to fix the issue

            fixersCrewEngineers = 1  // Same as fixersCrewEngineers but these must be inside the vessel
            fixersCrewPilots = 1  // Same as fixersCrewPilots but these must be inside the vessel
            fixersCrewScientists = 1  // Same as fixersCrewScientists but these must be inside the vessel

            fixersCrewSamePart = true  // Defaults to false. If true, the crew fixers must be on the same part as the ISRU
        }
    }

    // Seconds to complete one recipe. Required
    // This is a General Expression whose variables are limited to the
    // INMAT, OUTMAT, and SETTING import syntax is supported
    // Bare CTMathExpr is also accepted, e.g. 86400*((INMAT:mat1:radius)/0.45)
    recipeTime = [100+(INMAT:mat1:amount)*2]

    useSuitCell = true  // Only used by the partEVA type, this will let the converter use the suit cell.
    controlRules = EVA+PAW  // EVA, PAW, or EVA+PAW. Controls where the control buttons will show up. Defaults to PAW
    workersEngineers = 2  // Engineer Kerbals to operate the ISRU. Defaults to 0 and must be non-negative
    workersPilots = 2  // Pilot Kerbals to operate the ISRU.  Defaults to 0 and must be non-negative
    workersScientists = 1  // Scientist Kerbals to operate the ISRU.  Defaults to 0 and must be non-negative
    workersType = EVA+CREW  // EVA, CREW, or EVA+CREW. Controls where the workers are detected and used. Defaults to EVA
}
```

## Vessel environment variables

ISRU recipes and `ChitakTechGenerator` outputs can use the vessel's current location in string values:

```cfg
name = [currentBody]Sand
sourceScatter = Made in [currentBiome] on [currentBody]
```

`currentBody` is the celestial body's internal name (`body.name`); `currentBiome` is the biome returned by KSP at the vessel's latitude/longitude. Use them as standalone bracketed string variables, optionally surrounded by literal text. They are strings and cannot be used as numbers or in arithmetic. They are resolved when preparing a batch and refreshed for the next batch, rather than changing an unfinished batch's output identity.

`solarMultiplier` is numeric: `vessel.solarFlux / PhysicsGlobals.SolarLuminosityAtHome`, matching the flux ratio used by stock solar panels, or `0` without direct sunlight. It represents sunlight strength relative to the home-world reference, not panel orientation, efficiency, deployment, or obstruction by the vessel's own parts. For example:

```cfg
// OUTPUT_RESOURCE amount (a math expression)
amount = 10*solarMultiplier
// OUTPUT_MATERIAL amount (a General Expression)
amount = [Floor(10*solarMultiplier)]
// Recipe duration (must remain positive, including in darkness)
recipeTime = 10/Max(0.01,solarMultiplier)
```

Generators accept zero output amounts in darkness; ordinary ISRU retains its positive output-amount requirement. Runtime resource/material names must resolve to existing definitions before work can start. Environment variables are not allowed in recipe-selection/identity fields, material IDs, or setting definitions/options/conditions. The corrected name is `currentBody`; there is no misspelled alias. These vessel variables do not add a vessel context to global material definitions, merging equations, or storage filters.

For generator configuration, see [Generator (PartModule)](ChitakTech-for-modders#generator-partmodule).


## Automated checks

### Expressions and material conditions

The standalone harness links the production evaluator, condition resolver, and storage comparison helper without loading Unity or KSP:

```powershell
dotnet restore Tests/Expressions/Expressions.Tests.csproj --configfile Tests/Expressions/NuGet.Config
dotnet run --project Tests/Expressions/Expressions.Tests.csproj -c Release --no-restore
```

It covers numeric/string conditions, setting changes, forbidden imports and variables, invalid syntax/domains, every registered function's range behavior, power extrema, and random-free validation. In-game material routing still needs a KSP flight test.

It also loads the checked-in `kerbalEva.cfg` through the production recipe loader with a simulated game host, checks material references against `materials.cfg`, and tests repeated dimension bounds, settings selection, scaling/copying, and dimension-dependent durations. The fixture reader assumes the declared mod dependencies are available; it does not run ModuleManager or Unity.

### Maintenance
The standalone test project compiles the production maintenance code with a small simulated game host, without loading Unity or KSP assemblies:

```powershell
dotnet restore Tests/Maintenance/Maintenance.Tests.csproj --configfile Tests/Maintenance/NuGet.Config
dotnet run --project Tests/Maintenance/Maintenance.Tests.csproj -c Release --no-restore
```

It covers ordering, parallel timers, chance, runtime/wall clocks, multiplier composition, repair conditions and consumption, config validation, and saved state. The actual in-game menus and KSP resource routing still require a flight test.
# Maintenance return stages and results

### Stage clocks

Every stage has five boolean flags, all defaulting to `false`: `tickRuntime`, `tickOff`, `tickCharging`, `tickReady`, and `tickWorking`. `tickRuntime` counts only actual recipe-progress time. The other flags count elapsed time in their selected status: Off, Charging, Ready (on, able to operate, and idle), or Working (started, including blocked work). A converter explicitly turned off counts as Off rather than Working even if its start intent remains set. Charging and Working may overlap.

Flags combine with OR: a stage advances at most once per elapsed second, never faster because multiple flags match. Status is sampled at the beginning of the simulation step, before charging or batch completion changes it. As with the existing catch-up model, elapsed unloaded time uses the status available on resumption; actual recipe runtime is never invented for unloaded time.

If all flags are false, an error naming the recipe, maintenance type, and stage is logged. The stage remains defined but its clock never advances; the recipe and ISRU remain valid. It can still be reached through repair's returnOrder or loaded state. An unticking sequential stage can block progression to later sequential stages; ignoreOrder stages retain their normal eligibility rules. Existing timers/history remain saved. The former runtime-only key was renamed to `tickRuntime`; there is no compatibility alias.

Inside a `MAINTENANCE`'s `STAGE`, optional `returnOrder` chooses the stage order to activate when repaired. It must name a stage in that same MAINTENANCE. Without it, repair returns to the preceding stage in descending order, or the optimal state when repairing the first stage. Returning to a stage records it in maintenance history. Repair does not replay that stage's one-shot results, but its continuous restrictions apply immediately.

Each STAGE can contain multiple `RESULT` nodes, evaluated in config order when the stage occurs. Unknown types or missing/invalid required numbers invalidate the recipe. A destructive result ends processing because its converter is gone. All intermediate stage occurrences are recorded at high time warp, rather than only applying the last stage's results. Loading an already active stage does not replay its one-shot effects.

| `type` | Behavior / required values |
| --- | --- |
| `powerfailVOID` | Existing VOID powerfail: loses tracked batch consumption and stops/reset progress. |
| `powerfailSTOP` | Existing STOP powerfail: refunds tracked passive consumption and stops/reset progress. |
| `powerfailPAUSE` | Keeps batch progress and inputs, pauses processing until Start is pressed again. |
| `preventRunning` | Blocks starting while active; VOID powerfails a running converter. |
| `preventCharging` | Blocks charging while active, including charging already in progress. |
| `uncharge` | VOID powerfail and immediate charge reset to 0%. |
| `unchargeConstant` | Same on occurrence; while active forces charge to 0%, blocks charging/running and VOID powerfails if running. |
| `explode` | Requires `radius` (meters, nonnegative) and `temperature` (Celsius, at least -273.15). Uses the existing EXPLODE part destruction and distance-falling heat logic. |
| `massiveVesselExplode` | Requires positive finite `range` (meters) and `lifetime` (game-time seconds held at full fireball size). Immediately deletes vessels whose center positions lie within range, including unloaded vessels and the source vessel. No heat falloff or part-by-part damage. |

```cfg
MAINTENANCE
{
    name = Containment
    statusOptimal = Intact
    STAGE
    {
        order = 20
        status = Worn
        time = 500
    }
    STAGE
    {
        order = 10
        returnOrder = 20
        status = Failed
        time = 100
        RESULT
        {
            type = preventRunning
        }
        RESULT
        {
            type = uncharge
        }
    }
}
```

The massive explosion's fireball has maximum radius `range`. Its center is captured once as a scaled-space offset from the parent body's center. It follows that body's translation, with no orbital velocity or surface rotation; changing the active vessel, floating origin, or scene does not relocate it. CTShared retains the effect when moving between flight, map view, space center, and the editors within the same save, even when KSP replaces its `Game` object. Effects are not written into savefiles; returning to the main menu or changing saves clears them.

The fireball grows linearly from zero to `range` in **2 seconds**, holds full size for **`lifetime` seconds**, then shrinks to zero in **5 seconds**. These durations use game time. Time warp advances the effect too; an explosion hitting the active vessel stops time warp. Animated, randomly seeded turbulence gives the filled fireball moving bright and dark regions. The shader handles views from inside the fireball, scenery occlusion, and local Unity linear/exponential fog; it does not simulate atmospheric scattering.

A separate pale-orange, translucent shockwave grows at the same radial speed (`range / 2` meters per second). It reaches **10 � `range` after 20 seconds** and fades completely by then. It is a shell rather than a filled volume. A short-lived fireball does not truncate this wave. **The wave is visual only:** vessel destruction still occurs immediately within the configured `range`, with no delayed damage at the expanding fronts.

In flight and space center, the main fireball adds flickering orange illumination and the shockwave adds a stronger, brief pale flash as its front passes the observer. These are directional lighting approximations with observer-distance falloff, suitable for very large effects; they do not change temperature or damage and do not illuminate scaled-space planets/map UI. A brief, fading camera shake occurs when the growing fireball or shockwave reaches the viewer. Camera rotations are restored after each render, and scene transitions release lighting and shake without erasing the explosion.

The shader asset bundle at `GameData/ChitakTech/Shaders/explosion-shaders` must accompany the DLL; shader loading failures are logged explicitly. Its Unity 2019.4 source/build project is in `Tools/ExplosionShader`. Atmospheric-mod compatibility and scene-specific lighting/shake should be checked in game.

Loaded victims are destroyed through stock part death, from leaves to root, including crew and physics cleanup. Unloaded victims use stock vessel death. KSP retains its inactive post-flight root/camera anchor when the active vessel dies; no live vessel parts are left behind. A log entry records the explosion radius, lifetime and affected vessel count. Vessel deletion is permanent unless an earlier save is loaded; test on disposable saves.

Maintenance stages run from **highest order to lowest order**. `requiredOrdersAND`, `requiredOrdersOR`, and `requiredOrderNOT` inspect permanent occurrence history, not just the current stage. For an issue intended only between two wear stages, require the entry stage and prohibit the next wear stage; do not prohibit earlier stages that necessarily already occurred. Parallel issues can use `returnOrder` to return to the intended wear stage on repair.

Changing planet/biome resets the converter with VOID semantics even when idle. The log distinguishes resetting an idle converter from voiding a batch; the automatic reset is not a power-shortage event.

## Numeric setting conditions

A numeric `SETTING` may contain `SETTING_CONDITIONS` with any number of repeated `var` values. Each compares this setting's selected value using Parameter Comparison Expressions. All conditions must pass (AND). Conditions can import **other numeric settings** through `(SETTING:var)`; self-references, dropdown settings, ordinary expression variables, INMAT and OUTMAT are not allowed. Forward references to settings declared later are supported.

```cfg
SETTING
{
    name = Radius
    var = radius
    min = 1
    max = 100
    default = 2
    SETTING_CONDITIONS
    {
        var = EM1
        var = L(SETTING:height)/2
    }
}
SETTING
{
    name = Height
    var = height
    min = 1
    max = 100
    default = 10
}
```

`M`, `L`, `EM`, and `EL` mean greater than, less than, greater than or equal, and less than or equal, respectively. Everything following that prefix is a direct math expression, without brackets. With no prefix, comparison is exact string equality; square-bracket math interpolation is supported, e.g. `var = [(SETTING:height)-8]`. The current numeric value is formatted using invariant round-trip formatting, so literal equality `2` matches the value 2, but literal `2.0` does not. Constants and math functions are allowed.

Defaults are checked together when loading; invalid syntax or a failing default invalidates the recipe and logs an error. On Done, conditions are checked against the complete proposed selection, before applying any change or resetting progress. Failure shows an error naming the setting and condition, leaving the previous values and progress unchanged. SETTING_CONDITIONS is not supported on dropdown settings; only `var` entries are accepted. An empty node adds no restriction.
## Run one cycle

All ISRU converters offer **Run one cycle** alongside their Start Working/Start Converter control, including kerbalEVA and held partEVA converters. It uses the normal start checks and resource/output rules, but stops immediately after one batch successfully completes. High time warp cannot cause extra batches. If a batch is already partially complete, it finishes that batch rather than resetting progress. Missing inputs or output capacity leave it waiting until it can complete (or until you stop it).

The usual **Stop Working/Stop Converter** control cancels the one-cycle run. Starting normally selects continuous operation again. The one-cycle intent is saved with converter state, including held inventory parts, so save/load does not turn it into continuous processing.

## Unloaded vessels

Destructive environment limits also apply to unloaded vessels, destroying the entire craft when violated. See [unloaded-vessel survival checks](ChitakTech-for-modders#unloaded-vessel-survival-checks) for background temperature/G estimates, saved progress, and time-warp sampling limits.
