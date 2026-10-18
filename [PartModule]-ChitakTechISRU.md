# ChitakTechISRU

ChitakTechISRU is the ISRU of all ISRUs, this module can do it all. Recipe loading, per-biome behavior, charging, maintenance issues, kerbal workers, EVA-based ISRU, and much more! This module is the result of combining all the previous ChitakTech ISRU subtypes like ChitakTechEVAAdvancedISRU, ChitakTechRecipeISRU, ChitakTechAdvancedISRU, and others into a single part module.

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

Dropdown settings insert text directly into recipe strings, including in the
middle of a value: `value = parameter(SETTING:var)Count`. Examples of supported
recipe fields include resource/material/cargo names, material shape and size,
text material parameters, planet/biome names, scatter names, and control/worker
rules. Nested recipe configuration is resolved too. There is no recursive
SETTING expansion inside option definitions.

Numeric settings still use the adjustment buttons. Use them directly in bare
math, for example `recipeTime = 10*(SETTING:quantity)` or a numeric material
parameter assignment `radius = (SETTING:radius)*2`. Numeric input-material
conditions also work: `radius = EM(SETTING:radius)-0.1`. No brackets are needed.
Legacy whole-field bracketed numeric expressions remain readable; brackets are
not a way to insert numeric settings into literal strings.

Types are checked at the import: a text option cannot enter a numeric expression,
even when the selected text looks like a number. A numeric setting cannot be
concatenated into a string. Such misuse invalidates the recipe/selection with a
KSP.log error. Bare arithmetic material-parameter assignments are numeric; literal
parameter text and equality conditions can use dropdown choices.

Imports are recipe-only. They cannot change recipe identity or loading: the
recipe's own name, recipeType/recipeSubtype/recipeSubsubtype, RECIPE_NAMES,
RECIPE_MULTIPLIERS, and module-only values such as ConverterName are forbidden.
Material IDs are also literal, not setting-controlled. Values inside a local
RECIPE use the same rules as a top-level recipe (so its identity stays fixed).

The shared parameters window supports both numeric rows and dropdown rows,
including held partEVA converters. Cancel discards edits. Done validates and
rebuilds the resolved recipe while stopped, refunds/resetting partial batch
progress as before; an invalid selection keeps the previous values. Choices
are saved by option text as well as index, so reordering OPTIONS preserves the
selection. A removed option falls back to the first. Changing a choice does not
mutate the shared recipe template or multiply its recipe scale again.

Dropdown settings may optionally include one `OPTIONS_DISPLAY` node containing
only repeated `name` values. Its entry count must exactly match `OPTIONS`; each
display name corresponds to the option at the same position. Both the selected
label and the expanded dropdown show these names. Without this node, the raw
option values are displayed. Labels do not change `(SETTING:var)` substitutions
or saved option identities. Empty labels, mismatched counts, other entry keys,
nested nodes, duplicate display nodes, or setting references in labels invalidate
the recipe. `OPTIONS_DISPLAY` cannot be used on a numeric setting.

### Cargo-part inputs and outputs

Recipes can consume and manufacture whole stock cargo inventory items:

```cfg
INPUT_CARGOPART
{
    name = evaRepairKit
    amount = 1
}
OUPUT_CARGOPART
{
    name = evaRepairKit
    amount = 2*(SETTING:quantity)
}
```

`OUTPUT_CARGOPART` is also accepted as the correctly spelled alias for
`OUPUT_CARGOPART`. Use the internal PART `name`, not its displayed title.
Multiple entries are supported. These are recipe-level nodes, not BIOME_CONFIG
nodes. Like resource entries, module overrides merge them by name within each
node type.

`amount` is a **bare CTMathExpr expression**, without square-bracket
interpolation. It can use `(SETTING:var)`, `(INMAT:id:field)`, and
`(OUTMAT:id:field)` with the recipe's existing settings and material IDs.
Cargo entries cannot define `id`, and there is no cargo-variable importer.
The expression is evaluated at batch completion. Recipe multipliers and the
active biome's input/output multiplier then apply to the corresponding count.
The final count must be a finite, nonnegative integer no greater than
2,147,483,647. Fractional counts block the batch rather than rounding or making
partial parts; use an appropriate expression if rounding is needed. Zero skips
that entry. A cargo-only recipe is valid, including one that only consumes cargo.

- Normal converters use the ModuleInventoryPart on their own part, not other
  inventories on the vessel.
- kerbalEVA converters use that kerbal's inventory.
- Held partEVA converters use the carrying kerbal's inventory, regardless of
  `useSuitCell`. The running converter's own stored stack cannot be consumed.

Inputs consume complete items, including any contents or saved state inside
them. Outputs create default-prefab parts with ModuleCargoPart and nonnegative
packed volume. Output planning accounts for slots, stack limits, packed volume,
and mass (including resources in stored snapshots). Consumed inputs free space
before outputs are checked. Nonpositive inventory mass/volume limits mean no
limit, consistent with KSP's inventory flags.

New outputs stack only with identical saved state, avoiding duplication of
charge, fluid-cell contents, or other modified state in an existing stack.
Different output stacks have independent snapshots. If cargo inputs are missing,
an output part is invalid, or inventory capacity is insufficient, the batch is
blocked with a status message and its resource/material changes are rolled back.
Cargo has no dump-excess option. Inventory changes are published to KSP only
after a successful batch, so they appear in the normal inventory and save with it.

Top-level nodes used and loaded by the ISRU.

```
CHITAKTECHISRU_RECIPE
{
    name = Cooling Recipe Name  // Required recipe name. Shows up in the recipe selector

    recipeType = cooling  // Defaults to NONE
    recipeSubtype = big  // Defaults to NONE
    recipeSubsubtype = highHeat  // Defaults to NONE
    // Multiple recipeType, recipeSubtype, and recipeSubsubtype can be included

    // Charging
    // Uses General Charging Logic for charge resources and chargeRate.
    chargeThreshold = 90  // Minimum charge percentage for work; inclusive, defaults to 90.
    chargeDecayRateInactive = 0  // Percentage points/second while on, ready, and not working. Defaults to 0.
    chargeDecayRateActive = 0  // Percentage points/second while working without charging. Defaults to 0.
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
    SETTING
    {
        name = Resource  // name of the setting, shown in selector as "{name}: {value}"
        var = varName  // the variable name to use for the setting, must be alphanumeric
        OPTIONS  // options to include in dropdown
        {
            option = Water
            option = KerbinSand
        }
        OPTIONS_DISPLAY  // optional display-only labels, in exactly the same order
        {
            name = Fresh water
            name = Kerbin sand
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

	PINPUT_RESOURCE
	{
		name = KerbinAir  // Resource to consume every period seconds
		amount = 0.043  // Amount of the resource in resource units to consume every period seconds
		period = 1  // Consume the resource every period seconds. Defaults to 1
		powerfail = VOID  // Can be PAUSE (pauses the converter until PINPUT_RESOURCE resources can be consumed again), STOP (PAUSE but resets recipe progress and refunds PINPUT_RESOURCE amounts already consumed during the current batch), VOID (PAUSE but resets recipe progress and does not refund anything), MAINT (VOID but requires an Engineer kerbal to press a button to start running), or EXPLODE,n,t (the part explodes, where n is the range in meters, t is the temperature at the center)
        ignorePowerfail = false  // This resource will not powerfail at all, meaning when this resource runs out the converter will keep running
	}
    // There must be at least one OUTPUT_RESOURCE or OUTPUT_MATERIAL node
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

    MAINTENANCE
    {
        name = Screws  // Name of the maintenance type
        statusOptimal = Like New  // The optimal status shown when no maintenance is needed at all
        STAGE  // Stage of maintenance, usually of different severity. There can be multiple
        {
            order = 1  // Unique order of the stage, stages with the highest order happen first, lowest order happens last.
            status = Normal  // Name of the stage displayed to the player. Required and must be non-empty
            time = 500  // Seconds from the last maintenance stage for this to happen. Required and must be finite and positive
            timeIsRuntime = true  // Defaults to false, this means that the time only ticks down when the ISRU is running, not always
            ignoreOrder = true  // Defaults to false, this ignores order and lets the maintenance time happen in parallel. If it hits and is then fixed, the maintenance stage before it in order is activated
            chance = 0.9  // Defaults to 1 and must be between 0 and 1 (inclusive), the decimal percentage chance of the issue actually occurring when the time comes. This resets the timer back to 0 too

            // Required maintenance stage order conditions, any of the values can repeat multiple times.
            // Multiple condition values are combined with an AND
            // Below would be represented as (order == 10 && order == 42 && order == 26) && (order == 8 || order == 9) && (order != 99)
            requiredOrdersAND = 10,42,26  // Can accept infinite values with , as the separator
            requiredOrdersOR = 8,9  // Can accept infinite values with , as the separator
            requiredOrderNOT = 99  // Accepts a singular value

            // All of the BIOME_CONFIG multipliers go here. These are applied with the actual biome multipliers

            RESOURCE_TO_FIX  // The resource required to fix this maintenance stage
            {
                name = Tape3000  // Resource name
                amount = 2  // How many units of the resource are required
            }
            RESOURCE_TO_FIX_NC  // Same as RESOURCE_TO_FIX but the resource not consumed when fixing, just required to be on the vessel
            {
                name = Welder2  // Resource name
                amount = 1  // How many units of the resource are required
            }

            fixTime = 10  // Seconds to fix this maintenance issue. Defaults to 0
            autoFix = true  // Defaults to false, this would allow the issue to fix automatically
            canFix = true  // Defaults to true. If false, everything fixing-related is ignored and this maintenance stage cannot be fixed at all.

            fixersEngineers = 1  // Defaults to 0. Engineers required to fix the issue
            fixersPilots = 1  // Defaults to 0. Pilots required to fix the issue
            fixersScientists = 1  // Defaults to 0. Scientists required to fix the issue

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
    workersEngineers = 2  // Engineer Kerbals to operate the ISRU. Defaults to 0
    workersPilots = 2  // Pilot Kerbals to operate the ISRU.  Defaults to 0
    workersScientists = 1  // Scientist Kerbals to operate the ISRU.  Defaults to 0
    workersType = EVA+CREW  // EVA, CREW, or EVA+CREW. Controls where the workers are detected and used. Defaults to EVA
}
```

## Maintenance
Multiple maintenance types can coexist. Each type has one current stage and independent timers. Its name identifies its saved state on the converter, so switching recipes or crossing biomes does not reset its wear. Use different names for unrelated maintenance types in different recipes.

Note that this is different from `PINPUT_RESOURCE`'s `MAINT` powerfail.

### Various information

- Initially the type shows `statusOptimal` and applies no maintenance multipliers. When a stage activates, its `status` and multipliers replace the preceding stage's.
- Normal stage timers begin after their preceding stage activates. The first stage's timer begins in the optimal state.
- `timeIsRuntime = true` counts actual batch-processing seconds. Stopped, unready, or blocked processing does not advance that clock. The default is `false`, which uses game universal time, including elapsed time while unloaded; that elapsed time is applied when the converter is simulated again.
- `chance` is rolled when the stage timer expires. A failed roll resets that timer and starts another interval.
- Timers, the current stage, repair progress, pending manual repairs, and the automatic-fixing toggle are saved. Runtime is not simulated retroactively while unloaded. Repairs require a loaded converter and live requirements.

### Stage history conditions
Within a `STAGE`, these optional values gate its timer using the orders of stages that have occurred within the same named `MAINTENANCE` type and each repeated value adds another AND condition. `requiredOrderNOT` accepts one integer per value. AND and OR accept nonempty comma-separated lists of integers, with optional whitespace.

All conditions must pass before the timer starts or advances, including timers with `ignoreOrder = true`. They do not bypass normal stage ordering. If a NOT condition becomes false while a timer is running, that timer stops advancing and the stage cannot trigger. An already active stage is not undone by a NOT condition becoming false later.

History survives repairs, recipe switches, biome changes, and saves. Failed chance rolls do not count as occurrences. Skipped stages are not recorded, but a predecessor activated upon repair is recorded. Use `requiredOrderNOT` with the stage's own order to make that stage occur at most once.

Duplicate orders within a maintenance type, malformed conditions, and references to undefined orders reject the recipe and log an error. Other maintenance types have independent order namespaces and histories.

### Multipliers

Every stage accepts all `BIOME_CONFIG` multipliers, each defaulting to 1. The effective value is the biome multiplier multiplied by the current stage's multiplier for each maintenance type. For example, biome `speedMul = 2` and maintenance `speedMul = 1.5` produce a recipe duration of `recipeTime * 3`. Within one maintenance type, only its current stage applies. Shared recipe and biome definitions are not modified.

### Fixing

The part menu shows each type and its current status in a Maintenance field. **Fix maintenance** starts a repair for every currently fixable issue. The **Auto maintenance fixing: On/Off** button toggles automatic repairs and defaults to Off. Automatic repair requires both this toggle and the active stage's `autoFix = true`. The same controls and statuses are available in the held `partEVA` converter menu.

- Multiple `RESOURCE_TO_FIX` entries are supported. All required quantities are consumed together when the repair finishes, using the converter's normal resource route (including AdvancedStorage, or the relevant EVA fluid cells).
- `RESOURCE_TO_FIX_NC` entries check resources present on the vessel without consuming them. If the same resource is both consumed and non-consumed, the non-consumed quantity must remain after the repair.
- Every fixer count defaults to `0` and must be a nonnegative integer. `fixersEngineers`, `fixersPilots`, and `fixersScientists` count nearby EVA
  Kerbals. `fixersCrewEngineers`, `fixersCrewPilots`, and `fixersCrewScientists` count seated crew on this vessel. Both sets of requirements must be met.
- EVA fixers must be within the converter's effective interaction distance. Suit and inventory converters use a physical range of 7 meters.
- Missing supplies, non-consumed resources, or fixers pause repair progress. Supplies are not reserved while waiting. Turning automatic fixing off pauses an automatic repair; a manually requested repair continues.
- Completing a repair returns to the preceding stage in descending order, even if a parallel timer had skipped that stage. Repairing the first stage returns to `statusOptimal`. The repaired stage's timer resets to zero; other parallel timers keep their age.
- Wear can continue during repairs. If a later stage activates, it replaces the old repair and its progress. No repair supplies have been consumed yet.

## Charging readiness and decay

The four charging values above can be set on a recipe or overridden by its MODULE. Rates are percentage points per second (1 removes one percentage point each second). Decay rates must be finite and non-negative; the configured threshold must be between 0 and 100. Both new biome multipliers default to 1 and are also available in maintenance stages. There is no active-decay multiplier.

A converter can work at **greater than or equal to** its effective charge threshold. Charging continues to 100%, then automatically finishes. Enable Charging can also top up a converter that is already on. Disable Charging leaves it on, allowing work if it still meets the threshold. Prepare converter stops charging and makes it ready when the threshold is met; Turn off converter stops both charging and work.

Below the threshold, recipes pause and normal decay applies when charging is disabled, unavailable, or out of resources. Turning the converter off also uses normal decay. The existing normal rate is `chargeDecayRate` on the module or `chargeDecay` in a recipe, multiplied by `chargeDecayMul`.

At or above the threshold, an on converter with no actual recipe progress uses `chargeDecayRateInactive`, including idle charging and waiting for inputs or output space. Actual recipe progress uses `chargeDecayRateActive` only when not charging. With `chargeWhileRunning = false`, charging pauses recipe work; disable charging to resume before reaching 100%. With `true`, work and charging can overlap above the threshold, without active decay during that overlap. The same rules apply to held partEVA converters. Charge falling below the threshold pauses work without voiding batch progress.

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
