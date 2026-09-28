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

## Discord Rich Presence

Rich Presence is embedded in Khemistry.dll and starts when KSP reaches the main menu.
It persists across scene/save changes and always sends the same activity:

- Application ID: `1552454077361692794`
- `details`: `Engineering the way to space!`
- `state`: `Playing`

It sends no images/assets, party information, join/spectate secrets, buttons,
timestamps, or gameplay/save information. No bot token, client secret, separate mod,
or native Discord SDK library is required.

The Discord desktop client must be running and signed in, with activity sharing
enabled in Discord. Browser-only Discord cannot supply this local connection.
The displayed application name comes from the Discord application's name in the
Developer Portal. Khemistry cannot override Discord privacy settings.

The client uses local Discord IPC (Windows named pipes or Linux/macOS Unix sockets),
not a remote HTTP endpoint. IPC work runs off the game thread. Missing/restarted
Discord is retried every 15 seconds without blocking gameplay. The fixed activity
is sent once after each successful handshake; scene and gameplay events never
update its text. Shutdown attempts to clear the activity, then closes the connection.

Check `Khemistry (DiscordPresence)` in KSP.log for connection status or rejection
codes. Connection failures do not disable the mod. The application ID's validity,
account visibility, and actual profile rendering still require a live KSP/Discord test;
Linux/macOS and sandboxed desktop-client packaging also need platform testing.

The isolated test harness in `Tests/DiscordPresence` uses a randomly named local
pipe, never the user's Discord pipe. It tests framing, static payloads, ping/pong,
acknowledgements, reconnects, timeouts, and cleanup. Its JSON adapter is a test
double for Unity's bundled JSON parser.

References: [Discord RPC protocol](https://docs.discord.com/developers/topics/rpc)
and [Discord activity-sharing controls](https://support.discord.com/hc/en-us/articles/7931156448919-Activity-Sharing-on-Discord-FAQ).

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

## Khemistry Construction Overhaul

KhemistryConstructionOverhaul keeps a per-save KSC material ledger alongside its
ordinary construction-resource balances. The ledger stores full
`KhemistryMaterialInstance` objects, including shape, size, per-unit volume, amount,
and parameters. It has no capacity or material restrictions. Exact stacks use the
normal material merge; the contaminated merge is never used at the KSC.

Parts can require stored KSC materials with the same matching fields as an ISRU
`INPUT_MATERIAL` (but without an `id`):

```cfg
MODULE
{
  name = KhemistryPart
  MATERIAL_COST
  {
    name = Wood
    shape = Log
    size = none
    amount = 2
    PARAM_REQUIREMENTS
    {
      radius = EM0.5
    }
  }
}
```

`name`, `shape`, and `size` must match. `amount` defaults to 1 and must be a positive
integer. `PARAMS` may be used as an alias for `PARAM_REQUIREMENTS`; parameter
conditions are checked even though they are intentionally omitted from the player-facing
shortage message. A failed check reports `Missing [amount] of [name] with shape [shape]!`.
Resource and material costs are validated before either ledger is changed,
so a failed rollout does not partially charge the player.

Use the material sender to move materials from any `KhemistryMaterialStorage` on its
active vessel into the KSC ledger:

```cfg
MODULE
{
    name = KhemistryMaterialGeneratorPart
    MaterialMaxVolume = 5.0  // Maximum amount * per-unit volume sent per activation, in m³
}
```

The vessel must remain landed or splashed on the home body. Only whole material units
are sent, so nothing is transferred if one unit is larger than `MaterialMaxVolume`.
The stock `batteryPack` receives this module from KhemistryConstructionOverhaul's stock
patch. KSC materials are saved as `STORED_MATERIAL` records in the construction scenario
and restored using the same serialization as `KhemistryMaterialStorage`.

## Khemistry Config Nodes
This includes every config used by Khemistry with every supported value. Some important things to know:
- **KMathExpr Expressions**: This is supported by some values and allows you to do mathematical expressions with a variety of variables. You can see every function and constant at the top of the [KMathExpr.cs source file](https://github.com/Chitak985/khemistry/blob/main/KhemistryDLLs/Khemistry/KMathExpr.cs).
- **General Expressions**: These expressions are used in most places. They are simple strings but anything in square brackets is parsed as a KMathExpr expression. Below are some examples:
```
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

  For `INPUT_MATERIAL` only, the entire text after `M`, `L`, `EM`, or `EL` is a KMathExpr expression, **without square brackets**: `radius = EM(SETTING:radius)*2` or `height = L Sqrt(100)+5`. Equality uses a General Expression instead: `label = log-[2+2]` matches the exact string `log-4`. Expressions have constants and functions, but no ordinary variables or `INMAT`/`OUTMAT` imports. `(SETTING:var)` is supported and reads the player's current value. Both `PARAM_REQUIREMENTS` and its `PARAMS` alias use these rules. See [KhemistryISRU](%5BPartModule%5D-KhemistryISRU#input-material-parameter-conditions) for details.

- **Expression ranges**: The range evaluator supports all current one- and two-argument functions: `Sqrt`, `Log`, `Log10`, `Pow`, `Min`, `Max`, and `randf`. It computes conservative bounds without drawing random values. Invalid domains or non-finite bounds fail validation; for example, `Log` requires positive arguments. `Pow` accepts exponent ranges for nonnegative bases; negative bases require a fixed integer exponent, and a base range containing zero cannot have negative exponents. Function/constant names are case-insensitive.

  When extending `KMathExpr.cs`, register a function with its scalar and range behavior together. `Monotone(...)` shares endpoint evaluation for monotone unary functions without internal domain holes; `CornerBounded(...)` shares corner evaluation for binary functions whose extrema occur at corners. Other functions need an explicit range policy, as `Pow` and `randf` do. Arbitrary functions cannot be safely bounded using endpoints or finite sampling alone.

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
KhemistryISRU is the ISRU of all ISRUs, this module can do it all. Recipe loading, per-biome behavior, charging, maintenance issues, kerbal workers, EVA-based ISRU, and much more! You can see the information about it here: [KhemistryISRU](%5BPartModule%5D-KhemistryISRU)

### ISRU Recipe (Top Level Node)
Recipe used and loaded by KhemistryISRU. You can see the information about it here: [KhemistryISRU](%5BPartModule%5D-KhemistryISRU)

### AdvancedStorage (PartModule)
Stores resource names and amounts in an internal dictionary without creating or exposing stock KSP `RESOURCE` tanks or resource bars. It can be configured for one resource, multiple selectable variants like a B9 part switch module, or multiple resources sharing the same capacity. It also supports resource filters, charging, passive consumption, and configurable failure results.

Passive upkeep now uses `PINPUT_RESOURCE`, with the ISRU fields and a storage-only
`condition`: `always` (default) runs only while On, including empty storage;
`moreThan0` runs while contents exist, even Off or Charging. PAUSE blocks transfers
without deleting cargo. The old passive-consumption lists and consequence fields
are removed.

See [AdvancedStorage](%5BPartModule%5D-KhemistryAdvancedStorage) for the full
configuration, failure actions, persistence, and migration instructions.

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

MaterialStorage accepts `PLANET_CONFIG` / `BIOME_CONFIG` inside its `MODULE`, using
the same environmental limits, situations, deposits, temperature units, and
exact-planet/exact-biome then `ALL` fallback rules as ISRU. Its **only multiplier**
is `volumeMul` (default `1.0`, finite and nonnegative), which scales the configured
capacity in m³. The stored materials' own per-unit volumes are unchanged.

```cfg
PLANET_CONFIG
{
    name = Kerbin
    BIOME_CONFIG
    {
        name = ALL
        minOperatingTemperature = 0C
        maxOperatingTemperature = 60C
        volumeMul = 0.5
    }
}
```

In flight, an exceeded capacity or non-operational environment **voids all
contents** and posts one top-center message explaining the loss. Empty storage
does not repeat the message. Destructive conditions explode the part. While
non-operational, normal additions/removals, ISRU access, and KSC material sending
are blocked. Editor contents are unaffected. No planet configs means the existing
unrestricted behavior; configured planets without a matching node block operation.
Storage does not support converter `INPUT_RESOURCE`/`OUTPUT_RESOURCE` nodes in
biomes. MaterialStorage rejects all rate/ISRU multipliers; only `volumeMul` applies.
The public `EffectiveVolume` reports biome-adjusted capacity and `TransfersEnabled`
checks current environmental availability.

Stores full `KhemistryMaterialInstance` objects, including their shape, size, amount, per-unit volume, and parameters. Its capacity and acceptance filters are configured independently from KhemistryAdvancedStorage, and it lacks many of AdvancedStorage's charging and passive-consumption features.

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
