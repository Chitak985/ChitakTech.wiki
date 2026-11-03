# ChitakTechStorage

An internal resource container with selectable or shared-capacity storage, resource filters, optional charging, and optional passive inputs. Contents are not stock KSP resource bars. Use STORED_RESOURCE for preloaded contents, not stock RESOURCE nodes for supported resources.

## Degradation (single storage only)

An optional `DEGRADATION` node inside the MODULE controls the usable **base**
capacity without modifying `maximumResources`. Exactly one node is allowed,
and only with `storageType = single`.

```cfg
DEGRADATION
{
    age = age+dt
    damage = damage+(0.000001*dt)
    currentCapacity = maxCapacity*(1-damage)
}
```

Each value is a bare CTMathExpr expression. Entries run in their original config
order, top to bottom. A later entry sees values assigned above it in that same
interval. Self-references and references to entries further down use their values
from the preceding interval. All custom variables start at zero; `currentCapacity`
starts at `maximumResources`. Names are case-insensitive, start with a letter or
underscore, and contain only letters, digits, or underscores. Duplicate names,
built-in constants/functions used as names, unknown expression variables, and
invalid expressions are fatal configuration errors.

`currentCapacity` is mandatory and is the only writable reserved variable.
After all entries have evaluated, its finite result is clamped to
`0..maximumResources`. Later entries in the same interval see its evaluated
value before that final clamp; the next interval sees the clamped value. A
non-finite result in any entry disables storage with an error; the failed
interval does not partially commit variable updates.

### Read-only variables

| Variable | Value for this interval |
| --- | --- |
| `maxCapacity` | Original configured `maximumResources`, before degradation and biome multipliers |
| `temp` | External temperature in kelvin, from the same runtime data as BIOME_CONFIG |
| `pressure` | Pressure in kPa |
| `accelG` | Acceleration in G |
| `altitude` | Altitude above sea level in meters |
| `dt` | Seconds in this elapsed-time simulation interval |
| `storedAmount` | Stored resource units immediately before evaluating the node |
| `throughputIn` | Units actually accepted since the previous evaluation, excluding rollbacks |
| `throughputOut` | Units actually removed since the previous evaluation, excluding rollbacks |
| `isInputting` | 1 if `throughputIn > 0`, otherwise 0 |
| `isOutputting` | 1 if `throughputOut > 0`, otherwise 0 |
| `fillPercentage` | `storedAmount/currentCapacity`, clamped to 0–1; at zero capacity, 0 if empty and 1 otherwise |

Built-ins are snapshotted before evaluation, so changing `currentCapacity` does
not recalculate `fillPercentage` midway through the node. This fraction uses the
degradation base capacity; biome `volumeMul` is applied separately to usable
storage capacity.

### Timing, capacity loss, and persistence

Degradation runs through the existing FixedUpdate elapsed-time processing, after
charging/passive work for that interval. It also runs while switched off or
environmentally disabled. Unloaded time uses the existing saved universal-time
checkpoint and pending catch-up interval. Catch-up is evaluated as an elapsed
interval with the environment available on return, not invented historical weather.

The final usable capacity is `currentCapacity * volumeMul`. If degradation
leaves contents above it, only the excess is silently discarded, without a
message or warning. This discard does not count as output throughput.
Environment-triggered voiding, passive-input consequences, charging, and rate
limits retain their existing behavior.

Numeric custom values, clamped `currentCapacity`, and pending throughput totals
are saved in `DEGRADATION_STATE`. Expressions always come from the part config,
not the save. Throughput totals are separate from transfer-rate tick budgets and
reset after a successful degradation evaluation. A new custom variable starts
at zero after a config update; removed variables are ignored. Storage without a
DEGRADATION node is unchanged.

## Resource and biome multipliers

### Shared-capacity resource weights

For `storageType = multiShared`, an optional `SUPPORTED_RESOURCE_VOL_MUL`
node assigns a capacity cost per resource unit. Its repeated `amount` values
match the repeated `name` values in `SUPPORTED_RESOURCES` in config order:

```cfg
storageType = multiShared
maximumResources = 10
SUPPORTED_RESOURCES
{
    name = LiquidFuel
    name = Oxidizer
}
SUPPORTED_RESOURCE_VOL_MUL
{
    amount = 1
    amount = 2
}
```

This stores at most 10 LiquidFuel, 5 Oxidizer, or a mixture such as 2 LiquidFuel
and 4 Oxidizer. Used capacity is the sum of each stored amount multiplied by
its weight. The shared limit remains `maximumResources * volumeMul`, including
the active biome multiplier. The capacity display shows weighted usage; contents,
mass, cost, saved amounts, and transfer rates still use actual resource units.
ChitakTech transfers and supported stock-converter transfers obey the same limit.

Use exactly one multiplier node with one finite, strictly positive decimal
`amount` for every supported resource. Fractional weights are allowed. Mismatched
counts, duplicate resource names, unknown resource names, invalid numbers, or
multiple multiplier nodes cause the entire multiplier list to be ignored with
a warning. With no node, or an invalid node, every resource uses one capacity
unit as before. The node has no effect on `single` or `multi` storage.
Existing environment-triggered overcapacity behavior is unchanged, but checks
weighted usage.

Each singular `SUPPORTED_RESOURCE` node (still restricted to `storageType = multi`)
can configure these finite, nonnegative multipliers, all defaulting to `1.0`:

```cfg
SUPPORTED_RESOURCE
{
    name = KerbinSand
    amount = 100
    maxInputRateMul = 2
    maxOutputRateMul = 0.5
    chargeRateMul = 1
    chargeDecayRateMul = 1
    passiveConsumptionRateMul = 1
}
```

They apply while that resource is selected. Resources listed only in
`SUPPORTED_RESOURCES` use multipliers of 1. Resource multipliers multiply the
active biome multipliers; they do not modify the configured base values.
`passiveConsumptionRateMul` multiplies each `PINPUT_RESOURCE.amount`, not its
period. Charging resource costs per second remain unchanged. Negative base I/O
rates remain unlimited with positive multipliers; a zero rate multiplier blocks
that direction. Zero charging rate prevents charging without consuming charging
resources. Zero passive consumption multiplier disables upkeep consumption.

`PLANET_CONFIG` nodes go inside the storage `MODULE`:

```cfg
PLANET_CONFIG
{
    name = Kerbin
    BIOME_CONFIG
    {
        name = ALL
        situationOperating = Landed
        minOperatingTemperature = 0C
        maxOperatingTemperature = 60C
        maxTemperature = 150C
        maxInputRateMul = 1
        maxOutputRateMul = 1
        chargeRateMul = 1
        chargeDecayRateMul = 1
        passiveConsumptionRateMul = 1
        volumeMul = 0.5
    }
}
```

`volumeMul` scales capacity (`maximumResources` or the selected resource's
`amount`); `multiShared` still has one shared capacity. All six biome multipliers
default to 1 and must be finite and nonnegative. Invalid multipliers disable the
module with an error. `volumeMul` is not accepted in `SUPPORTED_RESOURCE`.

Environmental fields use the ISRU parser: `disabled` (`disable` alias), operating
and survivable altitude/G/temperature/pressure limits, repeated
`situationOperating`/`situationDestructive`, and `depositCondition`. Temperature
units and range validation are the same as ISRU. Lookup order is exact planet and
biome, that planet's `ALL`, global planet `ALL` with exact biome, then global
`ALL`/`ALL`. The selected node replaces defaults; nodes are not layered. Missing
planet/biome names default to `ALL`; an empty planet node gets an unrestricted
`ALL` biome. With no `PLANET_CONFIG`, storage behaves as before. With configured
planets but no applicable node, operation is blocked.

In flight, becoming non-operational or exceeding the current biome capacity
**voids all contents**, including pending saved contents, rather than retaining
only the amount that fits. A top-center KSP message and log warning explain the
loss. Empty storage does not repeat the notification. Transfers are blocked while
non-operational; once operational, the empty storage can be refilled. Survival
limits and destructive situations explode the part. Restrictions apply even if
the storage is switched Off; editor contents are not destroyed.

Environmental voiding resets passive timers/paid-upkeep accounting without a
refund. Ordinary biome changes that remain operational and within capacity do
not destroy contents. Catch-up uses the current environment, not a reconstructed
history of unloaded biome crossings. Environmental voiding is distinct from
`PINPUT_RESOURCE`'s `VOID` failure action described below.

### Failure actions

| Action | Storage behavior |
| --- | --- |
| `PAUSE` | Blocks normal input/output transfers and retries the unpaid interval when resources return. Rolls back all consumption from the failed update; waiting does not keep adding more debt. |
| `STOP` | Turns Off, resets passive timers, and refunds tracked paid upkeep through the resource network. Refunds without available capacity remain saved and are retried. |
| `VOID` | Turns Off and resets passive timers/accounting without refunding paid upkeep. **Does not delete stored cargo.** |
| `MAINT` | Like VOID, and blocks operation/passive processing until an Engineer uses the EVA **Perform Maintenance** button within 10 m. Turn the container on again afterward. |
| `EXPLODE,radius,tempC` | Destroys the part and applies falling-off heat within the radius in meters, with the given center temperature in Celsius. |

Refunds can go into internal storage or stock tanks; they are not guaranteed to return
to the original tank. Normal network flow, capacity and rate limits apply. Immediate
rollback of a failed PAUSE update instead restores the exact sources and rate budgets.
While paused, the storage can still draw its own available contents for upkeep to
recover; normal external transfers remain blocked.

Turning Off after STOP/VOID does not disable `moreThan0`: its timer starts again while
contents remain. MAINT suspends processing until repaired. There is no automatic
boiloff or cargo destruction for Off, Charging, PAUSE, STOP, VOID, or MAINT.

Invalid amounts, periods, booleans, unknown resources, or conditions disable the
storage with a logged error. As with ISRU, unrecognized `flowmode` or `powerfail`
values log an error and fall back to STAGE_PRIORITY_FLOW or PAUSE. Legacy ISRU
spellings `peirod` and `powefail` are accepted; use the correctly spelled fields.

### Resource-specific capacities for multi storage

Only `storageType = multi` (or its alias `type = multi`) accepts individual
`SUPPORTED_RESOURCE` nodes:

```cfg
MODULE
{
    name = ChitakTechStorage
    storageType = multi
    maximumResources = 250

    SUPPORTED_RESOURCE
    {
        name = KerbinSand
        amount = 100
    }
    SUPPORTED_RESOURCE
    {
        name = LiquidFuel
        amount = 150
    }
    SUPPORTED_RESOURCES
    {
        name = Oxidizer // Uses maximumResources: 250
        name = MonoPropellant
    }
}
```

Each `SUPPORTED_RESOURCE` adds a selectable resource with its own maximum number
of units. It does not preload any contents. The storage still holds only its selected
resource and must be emptied before switching.

- `amount` must be finite and greater than zero. If omitted, `maximumResources`
  is used and a warning recommends using the plural `SUPPORTED_RESOURCES` list.
- The individual nodes may be used alone or alongside the plural list. If a resource
  appears in both forms, its individual node determines the capacity and the resource
  appears only once in the selector.
- Duplicate individual nodes for the same resource, unknown individual resource names,
  or invalid amounts disable the module with an error.
- On `single` or `multiShared` storage, individual nodes are ignored with an error.
  Those types still require the plural list and use `maximumResources`.
- The displayed maximum follows the selected resource. All normal transfer paths,
  including ChitakTech modules, fluid-cell selectors, and the stock converter bridge,
  use the same limit. Transfer-rate limits remain unchanged.
- Loading existing contents above a newly reduced maximum does not delete them.
  Further filling is blocked until there is room; withdrawal remains possible.

## Example Config

```cfg
MODULE
{
    name = ChitakTechStorage
    storageType = multiShared  // single, multi (one selectable resource), or multiShared
    maximumResources = 1000.0  // Maximum total capacity in resource units
    chargingRequired = true  // Whether the storage uses charging
    maxInputRate = 10.0  // Units/second; omit or use negative for unlimited
    maxOutputRate = 10.0  // Units/second; omit or use negative for unlimited
    chargeRate = 50.0  // Charge percentage per second
    chargeDecayRate = 5.0  // Charge decay percentage per second when stopped charging and not fully charged

    SUPPORTED_RESOURCES  // List of resources for multi or multiShared
    {
        name = LiquidFuel
        name = Oxidizer
        name = MonoPropellant
    }
    STORED_RESOURCE  // Resources added in the editor automatically
    {
        name = LiquidFuel
        amount = 1
    }
    PINPUT_RESOURCE
    {
        name = MAXEnergy  // Resource to consume. Required
        amount = 0.5  // Units of the resource to consume. Required
        period = 1  // Seconds between consuming the resources. Defaults to 1
        flowmode = STAGE_PRIORITY_FLOW  // Resource flow mode (uses stock ones). Defaults to STAGE_PRIORITY_FLOW
        powerfail = PAUSE  // This can be one of the failure actions. Defaults to PAUSE
        ignorePowerfail = false  // Ignore powerfail and keep trying to consume the resource. Defaults to false
        condition = moreThan0 // moreThan0: consume even when off, but only with contents. always: always try to consume (default)
    }
    CHARGE_CON_NAMES  // Resource names to use when charging
    {
        name = LVEnergy
        name = MVEnergy
    }
    CHARGE_CON_AMOUNTS  // Resource amounts to use every second when charging
    {
        amount = 5.0  // Each corresponds with a resource based on the order
        amount = 1.0
    }
}
```

## Internals Information

It stores contents in a private resource-name/amount dictionary.
It does not create `PartResource` tanks or stock resource bars. Its existing Contents
display remains available; mass and cost include the stored resources.

`ChitakTechISRU` vessel transfers and AdvancedStorage charging/passive consumption use
the internal network, with ordinary KSP tanks as fallback. Suit and fluid-cell nearby
selectors can directly transfer to/from AdvancedStorage. EVA converters retain their
existing suit/held-cell routing; this does not grant automatic access to nearby vessels.

### Module API

- `GetStoredResources()` returns a copy of the dictionary.
- `GetStoredAmount(name)` reads actual contents, even when blocked.
- `GetResourceCapacity(name)` returns the biome-adjusted capacity for a supported
  resource, independent of selection, stored contents, and transfer rates; unsupported
  names return zero. For `multiShared`, this is the shared maximum, not reserved space.
- `GetAvailableAmount(name)` and `GetAvailableSpace(name, fillAmount = 1)` include
  current state, rates and capacity restrictions.
- `TakeResource(name, amount)` and `PutResource(name, amount)` return positive units moved.
- `RequestStoredResource(name, signedAmount)` follows KSP's sign convention: positive
  consumes, negative produces; its return has the same sign as the actual transfer.

### API Usage

For vessel-wide access use
`ChitakTechResourceNetwork.Request(part, name, signedAmount, flowMode)`. It checks
same-vessel connectivity, NO_FLOW/crossfeed restrictions, visits internal containers
in resource-priority order, then lets KSP handle any remainder in ordinary tanks.
Callers needing an immediate all-or-nothing transaction may supply a
`List<ChitakTechResourceNetwork.Transfer>` and call `Rollback(list)` on failure.
Rollback returns each transfer to its exact source and refunds its rate allowance.
Do not retain rollback lists across frames or roll back a successful transaction.

### Stock Integration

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

### Testing

Run with the .NET 10 SDK:

```text
dotnet run --project Tests/AdvancedStorage/AdvancedStorage.Tests.csproj -c Release
```

The harness compiles the production passive-input parser/runtime, storage dictionary, transfer network, and stock
broker adapter against small KSP/Unity doubles. It checks conservation, shared
capacity, transfer rates, save/load and legacy migration, stale selectors, exact
rollback, stock input/output routing, shared output reservations, broker binding, passive conditions, failures, repairs, and persisted passive timers.
It does not substitute for a KSP flight test or simulate the complete stock converter.

## Storage-to-storage transfers

In flight, **Transfer to another storage** lists compatible ChitakTechStorage destinations on the same vessel, with a button for each destination/resource combination. Select one and enter a positive resource amount (decimals allowed). The destination must already be configured to accept that resource; the transfer does not switch its selected resource automatically.

A start message is shown. Transfers run over physics updates, sharing the source output and destination input rate budgets with other transfers. Closing the window leaves the transfer running; **Cancel transfer** stops it. It stops when the requested amount is reached, the source empties, the destination fills, or either storage becomes unavailable or leaves the vessel. A finish message reports the actual amount moved. Transfers are not saved across vessel unloading or scene changes.

## Unloaded vessels

Destructive environment limits also apply to unloaded vessels, destroying the entire craft when violated. See [unloaded-vessel survival checks](ChitakTech-for-modders#unloaded-vessel-survival-checks) for background temperature/G estimates, saved progress, and time-warp sampling limits.
