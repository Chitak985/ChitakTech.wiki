# KhemistryAdvancedStorage

An internal resource container with selectable or shared-capacity storage, resource filters, optional charging, and optional ISRU-style passive inputs. Contents are not stock KSP resource bars.

Rates `maxInputRate` and `maxOutputRate` are aggregate units per second across all resource names and callers, evaluated per physics tick; a negative rate means unlimited.

Use STORED_RESOURCE for preloaded contents, not stock RESOURCE nodes for supported resources. Legacy supported stock tanks are migrated into the internal dictionary and removed; unrelated tanks remain unchanged.

## Internal Function

It stores contents in a private resource-name/amount dictionary.
It does not create `PartResource` tanks or stock resource bars. Its existing Contents
display remains available; mass and cost include the stored resources.

`KhemistryISRU` vessel transfers and AdvancedStorage charging/passive consumption use
the internal network, with ordinary KSP tanks as fallback. Suit and fluid-cell nearby
selectors can directly transfer to/from AdvancedStorage. EVA converters retain their
existing suit/held-cell routing; this does not grant automatic access to nearby vessels.

## Module API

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

## API Usage

For vessel-wide access use
`KhemistryResourceNetwork.Request(part, name, signedAmount, flowMode)`. It checks
same-vessel connectivity, NO_FLOW/crossfeed restrictions, visits internal containers
in resource-priority order, then lets KSP handle any remainder in ordinary tanks.
Callers needing an immediate all-or-nothing transaction may supply a
`List<KhemistryResourceNetwork.Transfer>` and call `Rollback(list)` on failure.
Rollback returns each transfer to its exact source and refunds its rate allowance.
Do not retain rollback lists across frames or roll back a successful transaction.

## Stock Integration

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

## Testing

Run with the .NET 10 SDK:

```text
dotnet run --project Tests/AdvancedStorage/AdvancedStorage.Tests.csproj -c Release
```

The harness compiles the production passive-input parser/runtime, storage dictionary, transfer network, and stock
broker adapter against small KSP/Unity doubles. It checks conservation, shared
capacity, transfer rates, save/load and legacy migration, stale selectors, exact
rollback, stock input/output routing, shared output reservations, broker binding, passive conditions, failures, repairs, and persisted passive timers.
It does not substitute for a KSP flight test or simulate the complete stock converter.

## Resource and biome multipliers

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

Storage has no converter batches: biome `INPUT_RESOURCE`/`OUTPUT_RESOURCE` nodes
and ISRU-only multipliers are rejected instead of silently doing nothing.

## Passive inputs

Add any number of `PINPUT_RESOURCE` nodes directly inside the storage's `MODULE`.
These use the same parser and fields as KhemistryISRU passive inputs:

| Field | Meaning |
| --- | --- |
| `name` | Required installed resource name. |
| `amount` | Required finite positive amount per occurrence, not per second. |
| `period` | Finite positive seconds between occurrences; defaults to 1. |
| `flowmode` | KSP resource flow mode; defaults to STAGE_PRIORITY_FLOW. |
| `powerfail` | Failure action; defaults to PAUSE. |
| `ignorePowerfail` | Defaults to false. If true, skip missing occurrences without a failure action. Available whole occurrences are still consumed. |
| `condition` | `always` (default) or `moreThan0`; storage-only field. |

- `always`: check and consume only when the container is **On**, including when empty.
- `moreThan0`: check and consume whenever it has contents, even when **Off** or
  **Charging**. Empty storage does not consume. Preserved unreadable legacy contents
  also count as nonempty.
- An inactive condition freezes its timer; it does not consume resources or trigger
  failures. Charging completion counts only the On portion of that interval for
  `always`.
- No `PINPUT_RESOURCE` nodes means no passive upkeep. Charging uses its separate,
  unchanged `CHARGE_CON_NAMES` and `CHARGE_CON_AMOUNTS` configuration.
- Elapsed timers, pause/maintenance state, paid-upkeep accounting, and pending refunds
  are saved. Active upkeep catches up on reload using elapsed universal time; this is
  not continuous simulation of unloaded stock tanks.
- Saved timers match the full input definition rather than its position. Reordering
  distinct inputs preserves their timers; changing a definition starts its timer and
  paid-upkeep accounting afresh.
- There are no recipe batches in storage. Its paid-upkeep ledger spans from initial
  configuration (persisted across saves) until a non-PAUSE failure resets it.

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

### Migrating old configs

Remove `passiveConsumption`, `PASSIVE_CON_NAMES`, `PASSIVE_CON_AMOUNTS`,
`passiveUnsatisfiedResult`, and `filledUnpoweredResult`. They no longer control
storage behavior. Convert each old passive rate to a PINPUT_RESOURCE with that
amount and `period = 1`, then choose the condition and failure action explicitly.
The old Off/Void/Destroy/Boiloff consequences are removed; there is no automatic
conversion of their configuration. To disable passive consumption, omit all PINPUT_RESOURCE
nodes. Existing stored contents are retained.

## Config

### Resource-specific capacities for multi storage

Only `storageType = multi` (or its alias `type = multi`) accepts individual
`SUPPORTED_RESOURCE` nodes:

```cfg
MODULE
{
    name = KhemistryAdvancedStorage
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
  including Khemistry modules, fluid-cell selectors, and the stock converter bridge,
  use the same limit. Transfer-rate limits remain unchanged.
- Loading existing contents above a newly reduced maximum does not delete them.
  Further filling is blocked until there is room; withdrawal remains possible.

### Shared-capacity example

```cfg
MODULE
{
    name = KhemistryAdvancedStorage
    storageType = multiShared  // single, multi (one selectable resource), or multiShared
    maximumResources = 1000.0 // Shared across names for multiShared
    chargingRequired = true
    maxInputRate = 10.0       // Units/second; omit for unlimited
    maxOutputRate = 10.0
    chargeRate = 50.0         // Charge percentage/second
    chargeDecayRate = 5.0

    SUPPORTED_RESOURCES
    {
        name = LiquidFuel
        name = Oxidizer
        name = MonoPropellant
    }
    STORED_RESOURCE
    {
        name = LiquidFuel
        amount = 1
    }
    PINPUT_RESOURCE
    {
        name = ElectricCharge
        amount = 0.5
        period = 1
        flowmode = STAGE_PRIORITY_FLOW
        powerfail = PAUSE
        ignorePowerfail = false
        condition = moreThan0 // Upkeep even when Off, but only with contents
    }
    CHARGE_CON_NAMES
    {
        name = ElectricCharge
    }
    CHARGE_CON_AMOUNTS
    {
        amount = 5.0
    }
}
```
