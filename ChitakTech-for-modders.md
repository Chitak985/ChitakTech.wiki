# ChitakTech for modders

Note: While I often edit this and other pages myself, Codex often adds information here and in some other pages so I'm sorry for the AI-written text

## ModuleManager Patches
The mod patches many things using the `:FINAL` patch order in ModuleManager. This means that ChitakTech patches are nearly impossible to change as they overwrite everything they come across. If you still want to modify them in any way, use the FINAL patch order and a mod name that starts with a letter after C or just use Z to make sure it is ahead of it in patch ordering.

## Mod Support
For mods whose author did not reach out for me to add support for their mod yet I see it as something that should have it, I add all of the patches and resources in my mod. For those who did, however, or asked me to, this is ideally what I'd want to do:
- All resources should be inside ChitakTech.
  - Pretty much anything may be reused between mods so all resources should be inside ChitakTech. This avoids having to define them twice and have recipe conflicts.
- All "non-procedural procedural" resources, like KerbinOilsands or similar, will need to be inside the mod being supported.
  - They are so specific they are locked to a singular celestial body, they won't be needed if that body isn't present. This also reduces clutter quite a lot.
- All processing recipes should be inside ChitakTech.
  - These could be used for something else, and even though they use :NEEDS to not show up if the mod isn't installed, it's nice to keep all the recipes in the same place.
- Any body-specific parts should be in the mod being supported.
  - These aren't common, but having parts for completely different mods that only have one purpose just clutter ChitakTech's Part folder is quite annoying. Obviously any parts for new kinds of recipes that are required by a mod will be in ChitakTech and will always show up, even if that mod isn't installed.

If you want to add mod support to my mod yourself, you can commit whatever is needed or pull request from a fork if you don’t have push access.

## Resources
Most ChitakTech resources have a `density` of 0.001 to make each unit be equal to one kilogram. They also often have a `volume` of 1 to easier assign a specific amount of resources to tanks.

## ChitakTech Engineering Interface
The Engineering Interface (KEI) loads all stock ISRU and resources automatically. (support for other kinds of ISRU modules will be added soon) If you want to add a description to a resource, add a chitaktechDescription value to the resource.

## ChitakTech Config Nodes
This includes every config used by ChitakTech with every supported value. Some important things to know:
- **CTMathExpr Expressions**: This is supported by some values and allows you to do mathematical expressions with a variety of variables. You can see every function and constant at the top of the [CTMathExpr.cs source file](https://github.com/Chitak985/khemistry/blob/main/ChitakTechDLLs/ChitakTech/CTMathExpr.cs).
- **General Expressions**: These expressions are used in most places. They are simple strings but anything in square brackets is parsed as a CTMathExpr expression. Below are some examples:
```cfg
param = string[2*2+param]
amount = [inputAmount*2]
size = Radius-[radius*2]
outVolume = [PI*Pow(radius,2)*height]
derivedParam = DER[amount*volume]
mergeParam = [(mergeParam*amount)+(mergeParamO*amountO)]
radius = [(INMAT:main:radius)*2]
baddiameter = [(OUTMAT:main:radius)*2*PI]
radius2 = [(SETTING:radius)+2/3]
```
- **Parameter Comparison Equations**: Conditions used for comparing material parameters. Storage filters and construction `MATERIAL_COST` use literal numbers for numeric comparisons and literal strings for equality. ISRU `INPUT_MATERIAL` extends this syntax with expressions (see below). The comparison operators are:
  - `param = test`: Exact string-based match. Only comparison that doesn't require the parameter to be numeric.
  - `param = M1.0`: More than
  - `param = L-2.0`: Less than
  - `param = EM0.0`: More than or equal to
  - `param = EL-12411`: Less than or equal to

  For `INPUT_MATERIAL` only, the entire text after `M`, `L`, `EM`, or `EL` is a CTMathExpr expression, **without square brackets**: `radius = EM(SETTING:radius)*2` or `height = L Sqrt(100)+5`. Equality uses a General Expression instead: `label = log-[2+2]` matches the exact string `log-4`. Expressions have constants and functions, but no ordinary variables or `INMAT`/`OUTMAT` imports. `(SETTING:var)` is supported and reads the player's current value. Both `PARAM_REQUIREMENTS` and its `PARAMS` alias use these rules. See [ChitakTechISRU](%5BPartModule%5D-ChitakTechISRU#input-material-parameter-conditions) for details.

- **Expression ranges**: The range evaluator supports all current one- and two-argument functions: `Sqrt`, `Log`, `Log10`, `Pow`, `Min`, `Max`, and `randf`. It computes conservative bounds without drawing random values. Invalid domains or non-finite bounds fail validation; for example, `Log` requires positive arguments. `Pow` accepts exponent ranges for nonnegative bases; negative bases require a fixed integer exponent, and a base range containing zero cannot have negative exponents. Function/constant names are case-insensitive.

  When extending `CTMathExpr.cs`, register a function with its scalar and range behavior together. `Monotone(...)` shares endpoint evaluation for monotone unary functions without internal domain holes; `CornerBounded(...)` shares corner evaluation for binary functions whose extrema occur at corners. Other functions need an explicit range policy, as `Pow` and `randf` do. Arbitrary functions cannot be safely bounded using endpoints or finite sampling alone.

- **General Charging Logic**: Charging format and logic that is common across ChitakTech part modules. Here is how it is defined in a config:
```cfg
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

The kerbal has buttons (KSPEvents) **Send stored resources to the KSC** and **Send stored materials to the KSC** for suit cells on the kerbal. ChitakTech's config files only add one resource cell and one material cell. The active EVA kerbal must be landed or splashed on the home body to send things, just like the vessel senders.

Resource sending reads the suit cell's dictionary, never stock PartResources. Material sending selects a particular stack in the material suit cell and keeps its shape, size, volume, and parameters. The KSC uses normal merges only, never contamination merges. Inventory-held cells are not drained by these buttons; move their contents into the suit cell first.

Both KSC transfer limits must be finite and positive. Picking a resource or material sends up to that limit and what is currently available; materials are sent in whole units. An individual material unit larger than the volume limit cannot be sent. Location, availability, and destination acceptance are checked again when the selection is confirmed.

```cfg
MODULE
{
    name = ChitakTechKerbal

    KSCResourceMaxAmount = 100  // Maximum resource units per send. Defaults to 100
    KSCMaterialMaxVolume = 1   // Maximum amount*volume per material send, in m3. Defaults to 1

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
ChitakTechISRU is the ISRU of all ISRUs, this module can do it all. Recipe loading, per-biome behavior, charging, maintenance issues, kerbal workers, EVA-based ISRU, and much more! You can see information about it here: [ChitakTechISRU](%5BPartModule%5D-ChitakTechISRU)

### ISRU Recipe (Top Level Node)
Recipe used and loaded by ChitakTechISRU. You can see information about it here: [ChitakTechISRU](%5BPartModule%5D-ChitakTechISRU)

### Generator (PartModule)

`ChitakTechGenerator` produces resource and/or material batches without consuming recipe inputs. Put its output, setting, environment, and maintenance nodes directly inside the `MODULE`; it does not load a separate `RECIPE`.

```cfg
MODULE
{
    name = ChitakTechGenerator
    displayName = Solar generator
    interval = 2*(SETTING:period)
    alwaysOn = false
    hideVoidMessage = false
    SETTING
    {
        name = Period
        var = period
        min = 1
        max = 10
        default = 1
        step = 1
    }
    OUTPUT_RESOURCE
    {
        name = ElectricCharge
        amount = 10*solarMultiplier
    }
    PLANET_CONFIG
    {
        name = ALL
        BIOME_CONFIG
        {
            name = ALL
            intervalMul = 1
            outResourcesMul = 1
            outMaterialMul = 1
        }
    }
    MAINTENANCE
    {
        name = Wear
        statusOptimal = Like New
        STAGE
        {
            order = 1
            status = Worn
            time = 3600
            tickRuntime = true
            intervalMul = 1.25
            outResourcesMul = 0.8
            outMaterialMul = 1
            fixTime = 10
            RESOURCE_TO_FIX
            {
                name = Tape3000
                amount = 1
            }
        }
    }
}
```

`displayName` defaults to `Unknown Generator`; missing or blank names log a warning. It appears in the part menu as **Name: ...**. `interval` defaults to `1` second and must resolve to a finite positive number. It accepts CTMathExpr arithmetic, numeric `(SETTING:var)` imports, and `(OUTMAT:id:field)` imports from its own material outputs. `intervalMul` multiplies this duration, so a larger value makes batches take longer.

**Start generator** starts the timer, with the first batch delivered only after the interval. **Stop generator** discards the unfinished batch and resets its timer. **See/Change Parameters** is available while stopped, including in the editor. Settings, maintenance state, and a partially completed batch are saved; resolved pending outputs are retained across unloading/loading. Like ISRU, production advances while the vessel is loaded, without producing batches for unloaded time. A biome/body transition resets and stops the generator, following ISRU's transition behavior.

`alwaysOn` defaults to `false`. With `true`, Start/Stop generator buttons (including EVA controls) and their action-group controls are hidden/disabled. In flight, the generator automatically starts and keeps retrying after it stops, including after a biome transition or maintenance power failure. It still respects maintenance, environment, and deposit restrictions; automatic retries do not repeatedly display manual-start failure messages. A paused batch resumes according to normal maintenance behavior, while a voided batch starts over. Settings can still be configured in the editor before launch; a running generator cannot change settings.

Set `powerfail` on the generator MODULE to choose what happens when a running generator exceeds a destructive biome limit. `VOID` (default) discards the unfinished batch and stops. `PAUSE` retains progress and resumes when the environment permits. `MAINT` discards the batch and requires an Engineer to perform maintenance. `EXPLODE` destroys the part. An always-on generator retries after the unsafe condition clears and any required maintenance is complete. Explicit maintenance stage results and discarded outputs from full storage keep their own behavior.

Resource outputs search the whole vessel for compatible `ChitakTechStorage` modules. A selected-resource storage must have that resource selected; `multiShared` can accept any supported resource. If no compatible ChitakTech storage exists for an output, stock resource flow is used. A compatible storage that is full, switched off, or transfer-limited does **not** cause fallback to stock tanks. Storage charging, environment rules, capacity, and input-rate budgets still apply. Batch insertion happens at the end of the interval, so the batch must fit the available transfer budget at that time.

Materials go directly into accepting `ChitakTechMaterialStorage` modules anywhere on the vessel, respecting their filters, volume, and amount limits. Outputs may be split across storages. If any resource or material output cannot be stored completely, **the entire batch is discarded**, all partial insertions are undone, a green screen message is shown, and the generator starts the next interval. Repeated messages are limited to one every three real-time seconds. `hideVoidMessage` defaults to `false`; set it to `true` to suppress this output-discard screen message. It does not change rollback, discarding, or retries, and does not suppress other messages or error logs. There is no waiting output buffer; `dumpExcess` does not override this whole-batch policy. Material amounts are rounded down to whole instances per batch, with fractional remainders discarded. Zero output is allowed, for example when sunlight scales an amount to zero.

`OUTPUT_MATERIAL` uses ISRU's IDs, ordered parameters, derived parameters, General Expressions, and OUTMAT imports. This alternative module produces logs and uses their amount to determine its interval:

```cfg
MODULE
{
    name = ChitakTechGenerator
    displayName = Example material generator
    interval = 2*(OUTMAT:log:amount)
    SETTING
    {
        name = Quantity
        var = quantity
        min = 1
        max = 10
        step = 1
    }
    SETTING
    {
        name = Shape
        var = shape
        OPTIONS
        {
            option = Log
            option = HalfLog
        }
        OPTIONS_DISPLAY
        {
            name = Whole log
            name = Half log
        }
    }
    OUTPUT_MATERIAL
    {
        id = log
        name = Wood
        shape = (SETTING:shape)
        size = 1
        amount = [(SETTING:quantity)]
        outVolume = [PI*Pow(radius,2)*height]
        PARAMS
        {
            radius = 0.1
            height = 1
            sourceScatter = Generated on [currentBody]/[currentBiome]
        }
    }
}
```

Both numeric and dropdown settings use `SETTING`. Dropdowns have an `OPTIONS` node, optionally paired with `OPTIONS_DISPLAY`; there is no separate dropdown-setting node. ISRU's type checks and `SETTING_CONDITIONS` apply unchanged. See [ISRU settings](%5BPartModule%5D-ChitakTechISRU#recipes).

`PLANET_CONFIG`/`BIOME_CONFIG` use ISRU's planet/biome selection, operating conditions, destructive limits, and deposit conditions. Their only supported multipliers are `intervalMul`, `outResourcesMul`, and `outMaterialMul`, each defaulting to `1`. The two output multipliers may be zero; the interval multiplier must be positive. Biome-local `OUTPUT_RESOURCE` nodes are also supported; input nodes are not.

`MAINTENANCE` supports the same stages, clock flags, repairs, return orders, history conditions, and results as [ISRU maintenance](%5BPartModule%5D-ChitakTechISRU#maintenance-return-stages-and-results), with these three generator multipliers in place of ISRU's multipliers. Biome and maintenance multipliers multiply together. The generator has no charging phase: stopped generators are Off, running generators are Working, and `tickRuntime` counts actual processing time. `powerfailPAUSE` preserves the batch for Start to resume; Stop still discards it. Charging-only results have no charging to control, while uncharge results retain their stop/VOID behavior.

The numeric `solarMultiplier` and string `[currentBody]` / `[currentBiome]` variables are available in both generators and ISRU. See [vessel environment variables](%5BPartModule%5D-ChitakTechISRU#vessel-environment-variables) for their definitions and scope.


### AdvancedStorage (PartModule)
Stores resource names and amounts in an internal dictionary without creating or exposing stock KSP `RESOURCE` tanks or resource bars. It can be configured for one resource, multiple selectable variants like a B9 part switch module, or multiple resources sharing the same capacity. It also supports resource filters, charging, passive consumption, and configurable failure results.

See [AdvancedStorage](%5BPartModule%5D-ChitakTechStorage) for the full
configuration, failure actions, and storage persistance.

### FluidCell (PartModule)
Used to create a part that can carry specific resources. Should only be used for EVA-related items.

```cfg
MODULE
{
    name = ChitakTechFluidCell
    ResourceMaxAmount = 75.0  // Default is 100.0. Maximum amount of resources in volume units the cell can carry.
    TransferDistance = 5.0  // Default is 10.0. Maximum distance in meters from the kerbal the cell can transfer resources to.
    maxInputRate = -1  // Units/second transferred into the cell from nearby parts.
    maxOutputRate = -1  // Units/second transferred out to nearby parts.
    maxInputRateInternal = -1  // Units/second produced into this cell by an inventory partEVA processor.
    maxOutputRateInternal = -1  // Units/second consumed from this cell by an inventory partEVA processor.
    // A node with the allowed resources, represented by name values. This is the internal name value of a RESOURCE_DEFINITION that the cell is able to carry. Having multiple will make the cell only support certain groups of resources, for example if the groups are A, B and A, C, adding B will make the fluid cell disallow C and only allow A.
    SUPPORTED_RESOURCES
    {
        name = Uranium238
        name = Uranium235
    }
    SUPPORTED_RESOURCES_SINGULAR  // Every resource in this is its own SUPPORTED_RESOURCES group
    {
        name = UltradenseXenonGas
        name = OxygenGas
        name = SolidNitrogen
    }
}
```

Fluid-cell rates accept decimals. All four default to `-1`; any negative value means unlimited, and zero blocks that direction. Each cell has four independent budgets, each shared across **all** resources and callers, not a separate allowance for each resource. Budgets use simulation seconds and reset each physics tick; unused allowance does not accumulate. NaN/infinite config rates log an error and are treated as zero.

Nearby-part transfers continue automatically until the requested amount is moved. They stop if the cell is removed, the target disappears, the kerbal leaves transfer range, or the cell becomes empty/full/incompatible. Temporarily unavailable targets (for example a rate-limited tank) pause the transfer. Use **Cancel Cell Transfers** to cancel all queued transfers on that kerbal. Starting another transfer in the same direction for the same cell replaces the previous one. Pending transfers are not saved across scene/save reloads; already transferred resources are saved. Unlimited transfers still finish immediately when both endpoints accept the full amount.

Internal limits apply to this module's held cell, not the separate kerbal suit cell. A partEVA processor with `useSuitCell = true` can still use the suit cell for any unfulfilled remainder. Transaction rollbacks restore both contents and the original throughput allowance without using the opposite direction's allowance. Rates limit access, not storage capacity: contents are never discarded to enforce them. ISRU batch inputs/outputs remain atomic: a batch request larger than the available internal allowance for a physics tick cannot commit (unless suit-cell fallback can supply/accept the remainder). These limits do not turn recipe batches into streamed inputs/outputs; choose internal rates accordingly. External player transfers, by contrast, are queued and move incrementally.

### MaterialStorage (PartModule)

`maxAmount` optionally limits the sum of material units in the storage, not the number of distinct stacks. It is an integer and defaults to `-1`; every negative value means unlimited. Both this cap and the volume cap must allow an addition. `0` blocks all additions. Existing saved contents that cannot be restored are preserved by the normal saved-material handling rather than deleted.

**Transfer to another storage** opens a list of compatible MaterialStorage destinations on the same vessel, with the material name, shape, and size on each button. Select a destination/material and enter a positive whole-unit amount. OK immediately moves as much of that stack as fits within both destination caps and its material restrictions, up to the requested amount. Cancel changes nothing. A screen message reports the start and amount moved.

**Material Storage Contents** opens the live material table, just like **Material Suit Cell Contents** on a kerbal. Each row ends with **Drop**, which opens an integer amount textbox with **OK** and **Cancel** at the bottom. OK permanently deletes that many units from that exact stack (not a spawned world object); deleting the full amount removes the row. Cancel changes nothing. Invalid amounts and amounts exceeding the currently available stack are rejected, including when a recipe changes contents while the selector is open. Partial deletion refreshes derived parameters.

In flight, an exceeded capacity or non-operational environment caused by a BIOME_CONFIG will **void everything** and show a message explaining the loss. Empty storage does not repeat the message and destructive conditions explode the part. While non-operational all access to the storage is blocked. Editor contents are unaffected. No PLANET_CONFIG means the existing unrestricted behavior as it defaults to an empty one with `name = ALL`.

The public variables `EffectiveVolume` reports biome-adjusted capacity and `TransfersEnabled` checks current environmental availability. It stores full `ChitakTechMaterialInstance` objects, including their shape, size, amount, per-unit volume, and parameters. Its capacity and acceptance filters are configured independently from ChitakTechStorage, and it lacks many of AdvancedStorage's charging and passive-consumption features.

```cfg
MODULE
{
	name = ChitakTechMaterialStorage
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

	PLANET_CONFIG  // Defaults to an empty ALL, there can be multiple
	{
		name = Kerbin
		BIOME_CONFIG  // Defaults to an empty ALL, there can be multiple
		{
			name = ALL

			// Accepts all the BIOME_CONFIG conditions that may destroy or deactivate the storage
			minOperatingTemperature = 0C
			maxOperatingTemperature = 60C

			// Only multiplier, this will multiply the maximum volume
			volumeMul = 0.5
    		}
	}
}
```

### DegradingBattery (PartModule)
A battery that degrades over time and reduces its maximum capacity to 0. Can work with any resource.

**WARNING**: This module will soon be merged into ChitakTechStorage and ChitakTechFluidCell and removed.

### Deposit Definition (Top Level Node)
Defines what is essentially a point with resources, size, and a model.

```cfg
CHITAKTECH_RESOURCE_DEPOSIT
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

```cfg
CHITAKTECH_MATERIAL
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
        // Each bracketed expression after DER is evaluated before the parameter is accessed
        // They cannot be set but can optionally use "param = DERIVE" to be forcefully derived
        // Parameters are parsed from top to down so this could make it possible to use
        //a derived parameter when setting another (all derivable parameters are re-derived
        //after all assigning is complete)
        metal = DER[100-slag]
        ironMetal = DER[100-carbon-phosphorus-sulfur-nickel-copper]
        metallicIron = DER[metal*ironMetal/100]
    }
    
    // Parameter merging equations for contaminated MaterialStorage material merges, optional
    PARAM_MERGING
    {
        copper = [copper*2+copperO+amountO]  // Parameters, amount, and volume of the other material can be accessed with an O at the end
        metal = DERIVE  // Forcefully derive a parameter at this point instead of at the end
        // No merging equation defaults to averaging
        // [((param*amount)+(paramO*amountO))/(amount+amountO)]
    }
}
```

### Parallax Tree Scatter Entry (Top Level Node)
An entry for ChitakTech that defines a ParallaxContinued tree scatter. Used for chopping down trees and other interactions.

```cfg
// Good idea to have this NEEDS
CHITAKTECH_PARALLAX_TREE:NEEDS[ParallaxContinued]
{
    body = Kerbin  // Body the tree spawns on
    scatter = OakTree  // Name of the tree
    trunkRadius = 1.3384  // Radius in meters of the trunk
    trunkHeight = 19.224249  // Height in meters of the trunk
}
```

## ChitakTech Construction Overhaul

The KSC list has one persistent toolbar owner across scenes. Its button is removed from the launcher that created it when that launcher is destroyed or the save is exited.

Construction checks reload missing cost data on editor-created parts from their matching `ChitakTechPart` MODULE config. Invalid cost configurations still block construction, but the launch error names the offending part; detailed parsing errors appear under `ChitakTechPart/OnLoad` in KSP.log.

ChitakTech's built-in construction system has a list of materials and resources that are stored in the KSC, accessible with a toolbar button. The materials are stored as `ChitakTechMaterialInstance` objects, including shape, size, per-unit volume, amount, and parameters. It has no capacity or material restrictions. Exact stacks use the normal material merge; the contaminated merge is never used at the KSC.

Parts can require stored KSC materials with the same matching fields as an ISRU `INPUT_MATERIAL` (but without an `id`):

```cfg
MODULE
{
  name = ChitakTechPart
  MATERIAL_COST  // Multiple of these nodes can be used, each is a material required to build the part
  {
    name = Wood  // Name of the material
    shape = Log  // Shape of the material
    size = none  // Exact size of the material
    amount = 2  // Amount of the material to consume, defaults to 1 and must be positive
    PARAM_REQUIREMENTS  // Optional parameter requirements, can also be PARAMS
    {
      radius = EM0.5  // Uses Parameter Comparison Expressions
    }
  }
}
```
Parameter conditions are checked even though they are intentionally omitted from the player-facing shortage message, however a failed check will be logged.

Use the material sender to move materials from any `ChitakTechMaterialStorage` on its active vessel into the KSC:

```cfg
MODULE
{
    name = ChitakTechMaterialGeneratorPart
    MaterialMaxVolume = 5.0  // Maximum amount * per-unit volume sent per activation, in m³
}
```

The vessel must remain landed or splashed on the home body. Only whole material units are sent, so nothing is transferred if one unit is larger than `MaterialMaxVolume`. KSC materials are saved as `STORED_MATERIAL` records in the construction scenario and restored using the same serialization as `ChitakTechMaterialStorage`.

## Package and API names
The main assembly is `ChitakTech/ChitakTech.dll`, the main project is `ChitakTechDLLs/ChitakTech/ChitakTech.csproj`, and the solution is `ChitakTechDLLs/ChitakTechDLLs.slnx`. The optional development bridge is built from `ChitakTechDLLs/ChitakTechDebugBridge`; its companion tool and rebuild script are under `Tools/ChitakTechDebugMcp` and `Tools/Install-ChitakTechDebugTool.ps1`.

## Discord Rich Presence

Rich Presence is embedded in ChitakTech.dll and starts when KSP reaches the main menu. Its application ID is 1552454077361692794

The client uses local Discord IPC (Windows named pipes or Linux/macOS Unix sockets), not a remote HTTP endpoint. IPC work runs off the game thread. Missing/restarted Discord is retried every 15 seconds without blocking gameplay. The fixed activity is sent once after each successful handshake; scene and gameplay events never update its text. Shutdown attempts to clear the activity, then closes the connection. Cancellation is dispatched to a background thread so blocking IPC cancellation callbacks cannot hold up the game thread. Reconnects and status reporting stop when shutdown begins; clearing the activity is best-effort. On Windows, the connection uses nonblocking local pipe operations, with short managed waits when idle or when the peer's buffer is full. It does not leave a blocking Mono pipe read pending while KSP shuts down. The quit handler logs `Discord shutdown requested; game thread released.` after requesting cleanup.

Check `ChitakTech (DiscordPresence)` in KSP.log for connection status or rejection codes. Connection failures do not disable the mod and keep trying.

The isolated test harness in `Tests/DiscordPresence` uses a randomly named local pipe, never the user's Discord pipe. It tests framing, static payloads, ping/pong, acknowledgements, reconnects, timeouts, and cleanup, including the Windows transport used in-game. It also checks idle server shutdown, interrupted requests, and full pipe buffers. Its JSON adapter is a test double for Unity's bundled JSON parser; these automated tests do not replace an actual KSP/Mono exit test.

The optional development debugging bridge also uses this nonblocking Windows transport. It stops on both application quit and component destruction, including when no debugger has connected or a debugger leaves a request incomplete. Its quit marker is `[ChitakTech Debug] Bridge shutdown requested; game thread released.` Both `ChitakTech.dll` and Debug/Plugins/ChitakTech.DebugBridge.dll` are needed to cover both connections.

Also see the [Discord RPC protocol](https://docs.discord.com/developers/topics/rpc) for more information directly from Discord.

## ChitakTech Live Debug Tool for Codex
This development tool connects Codex to the KSP test instance at `C:\Users\name\Desktop\v1 test`. It consists of two deliberately separate programs:

- `ChitakTech.DebugBridge.dll` runs inside KSP and accesses KSP, Unity, ChitakTech, and
  Parallax on Unity's main thread.
- `ChitakTechDebugMcp.exe` is a local MCP server used by the `chitaktech-debug` Codex
  plugin. It never loads KSP assemblies itself.

The programs communicate through a per-process Windows named pipe. On startup, the
bridge writes a discovery file containing a random 256-bit session token to
`%TEMP%\chitaktech-debug-session.json`. The pipe accepts only the current session's
token. The discovery file is removed when the bridge shuts down normally and stale
files are safely rejected when no matching pipe exists.

The bridge is a separate development DLL under `ChitakTech\Debug\Plugins`. That folder
is ignored by the repository's normal `Debug/` ignore rule, so the bridge is present in
the symlinked test GameData but is not included in ordinary source commits or release
packages. Remove that folder to disable all in-game debug access.

### Build and update

Run from PowerShell:

```powershell
& .\Tools\Install-ChitakTechDebugTool.ps1
```

The script builds the regular ChitakTech DLL, builds and installs the bridge into the
symlinked mod, builds the MCP server, and updates the already-scaffolded personal plugin
at `%USERPROFILE%\plugins\chitaktech-debug`.

After changing the MCP tool definitions or plugin files, reinstall the plugin and start
a new Codex task so the new server definition is loaded. Changes confined to the KSP
bridge require restarting KSP because Unity does not unload assemblies.

### Available operations

- Check/launch the configured KSP instance and read its current scene.
- List loaded parts and stable part flight IDs/module indexes.
- Inspect stock resources plus AdvancedStorage, fluid cells, material storage, kerbal
  suit cells, and ChitakTech converters.
- Select a recipe and turn on/start/stop a converter.
- Run a bounded converter observation that captures state before and after plus recent
  ChitakTech log messages.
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
  `GameData\ChitakTech\Debug\Plugins\ChitakTech.DebugBridge.dll` exists and restart KSP.
- If KSP exits while loading, inspect `KSP.log` for `[ChitakTech Debug]` or assembly-loader
  errors and verify that the bridge was built against the same test instance.
- If Codex does not show the tools, reinstall `chitaktech-debug@personal` and start a new
  task. MCP tools are discovered when the task starts.
- A stale `%TEMP%\chitaktech-debug-session.json` can be deleted while KSP is closed; the
  next launch recreates it.


## Unloaded-vessel survival checks

Destructive `PLANET_CONFIG` / `BIOME_CONFIG` limits are also checked for unloaded vessels in flight, the tracking station, the space center, and the editors. This applies to `ChitakTechISRU`, generators configured with `powerfail = EXPLODE`, `ChitakTechStorage`, `ChitakTechMaterialStorage`, and `ChitakTechDestructivePart`. No new configuration is required.

The background checker reads the vessel's saved part modules and current part definitions. ISRU uses its saved active recipe, saved settings, imported/local recipes, and MODULE overrides. Planet/biome matching follows the existing exact-name and `ALL` fallback rules. Storage and generator settings do not need to be turned on: survival limits apply while stopped too. A destructive-part module that conflicts with another environment-capable module on the same part is ignored, matching its loaded behavior. Inactive inventory processors (`partEVA`) and cargo inventory contents are not treated as operating vessel parts.

Only `situationDestructive`, `minAltitude`/`maxAltitude`, `minG`/`maxG`, `minTemperature`/`maxTemperature`, and `minPressure`/`maxPressure` are tested. Operating limits, `disabled`, deposit requirements, and multipliers do not destroy a background vessel. This does not add background converter production, maintenance simulation, or storage transfers.

If any checked module exceeds a destructive limit, **the entire unloaded vessel is destroyed**, including its crew through KSP's vessel-death handling. The player receives a screen message identifying the vessel, failed limit, and location. The log also records the sampled universal time. There is no local part explosion or additional blast sphere for this background removal. Loaded vessels retain their existing PartModule behavior.

### Environmental estimates

| Value | Background calculation |
| --- | --- |
| Body, altitude, biome | Orbital position at the sampled universal time, with body rotation accounted for when finding historical biomes. Landed/splashed craft use their saved surface coordinates. Altitude is above sea level. |
| Situation | Landed/splashed/prelaunch state, or flight/space/suborbital conditions derived from sampled altitude and orbit. |
| Pressure | The body's static atmospheric pressure at sampled altitude, in kPa. |
| Temperature | KSP's ambient external-temperature function at sampled altitude, in kelvin. This is not aerodynamic heating or individual part temperature. |
| G-force | Zero for an unloaded ballistic orbit, including atmospheric passages. Landed/splashed craft use local gravitational acceleration divided by standard gravity. This does not simulate drag, thrust, impacts, rotation-induced loads, or centrifugal reduction of surface weight. |

Temperature values retain the usual configuration units, including Celsius suffixes. `currentBody`, `currentBiome`, and saved `SETTING` imports can select background survival rules. Destruction rules depending on `solarMultiplier` are not evaluated: there is no background sunlight/occlusion model. Such a module's background survival profile is skipped with a warning rather than destroying a craft based on an invented sunlight value.

### Time warp, saving, and accuracy

Current conditions and the most recent periapsis/apoapsis inside the elapsed interval are checked promptly. The rest of the path is sampled in steps no larger than 60 game seconds, reduced to 1/720 of the orbital or rotation period when applicable (with a 0.01-second minimum step). Explicit apsis samples catch brief radial altitude/pressure extrema that ordinary evenly spaced checks could miss. Finite sampling can still miss very narrow biome boundaries or other short-lived conditions between samples.

Work is budgeted across vessels and frames. At extreme warp, detailed checks can lag behind game time; the remaining interval is retained instead of discarded. The last checked time and trajectory identity are saved in the scenario, so scene transitions and save/load preserve pending checks. A new vessel or one first checked after installing this feature starts at its current position; it is not judged against its unknown earlier history.

Loading a vessel, changing its trajectory (including teleporting or an SOI change), or moving game time backwards starts a fresh interval. The checker does not reconstruct paths that KSP has not retained, and cannot judge an unsampled passage on a previous orbit after such a change. These background estimates do not alter the vessel's stock orbital motion.
