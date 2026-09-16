# AdvancedStorage

A RESOURCE node that can store one resource only, have multiple variants like a B9 part switch module, or store multiple things at once using the same volume. Has a filter on what resources it supports, ability to charge, ability to consume resources passively, and results when either of the previous conditions are not satisfied.

Rates `maxInputRate` and `maxOutputRate` are aggregate units per second across all resource names and callers, evaluated per physics tick; a negative rate means unlimited.

Do not combine with RESOURCE nodes adding a storage-supported resource as the module will treat them as its legacy version and error out a lot trying to load it. Unrelated tanks remain unchanged and are perfectly fine.

## Internal Function

`KhemistryAdvancedStorage` stores contents in a private resource-name/amount dictionary.
It does not create `PartResource` tanks or stock resource bars. Its existing Contents
display remains available; mass and cost include the stored resources.

KhemistryISRU vessel transfers and AdvancedStorage charging/passive consumption use
the internal network, with ordinary KSP tanks as fallback. Suit and fluid-cell nearby
selectors can directly transfer to/from AdvancedStorage. EVA converters retain their
existing suit/held-cell routing; this does not grant automatic access to nearby vessels.

## Module API

- `GetStoredResources()` returns a copy of the dictionary.
- `GetStoredAmount(name)` reads actual contents, even when blocked.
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

The harness compiles the production storage dictionary, transfer network, and stock
broker adapter against small KSP/Unity doubles. It checks conservation, shared
capacity, transfer rates, save/load and legacy migration, stale selectors, exact
rollback, stock input/output routing, shared output reservations, and broker binding.
It does not substitute for a KSP flight test or simulate the complete stock converter.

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