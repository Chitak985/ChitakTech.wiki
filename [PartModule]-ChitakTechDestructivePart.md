# ChitakTechDestructivePart

Adds planet/biome-dependent destruction to a part that does not need an ISRU or storage module. It has no resources, recipes, multipliers, or operating state.

```cfg
MODULE
{
    name = ChitakTechDestructivePart
    PLANET_CONFIG
    {
        name = ALL
        BIOME_CONFIG
        {
            name = ALL
            maxTemperature = 500
            maxPressure = 200
            situationDestructive = Splashed
        }
    }
}
```

`PLANET_CONFIG` and `BIOME_CONFIG` may be repeated. Each has a `name`, defaulting to `ALL`. Matching uses the same shared rules as storage: exact planet/exact biome, exact planet/ALL, ALL/exact biome, then ALL/ALL. Only the first matching configuration applies; entries are not combined. No match means no destruction rule applies.

The only supported BIOME_CONFIG values besides `name` are:

- `minAltitude`, `maxAltitude`: altitude above sea level in meters.
- `minG`, `maxG`: acceleration in G.
- `minTemperature`, `maxTemperature`: the same temperature syntax and external-temperature measurement as ISRU biome conditions (plain numbers are kelvin).
- `minPressure`, `maxPressure`: pressure in kPa.
- `situationDestructive`: repeatable situation names, using the ISRU situation syntax.

The part explodes when any destructive condition matches or any survival limit is exceeded. Equality with a limit is safe. Unspecified limits use the shared biome defaults. Operating conditions, multipliers, and nested recipe/resource nodes are unsupported and disable the module with a logged error.

Checks run during flight physics updates for loaded parts, not in the editor or for unloaded vessels. Configuration is reloaded from the part definition on startup; no extra saved state is needed.

If the same part has `ChitakTechISRU`, `ChitakTechStorage`, `ChitakTechMaterialStorage`, or another `ChitakTechDestructivePart`, this module logs an error and disables itself. This applies even when the other module has no PLANET_CONFIG or is disabled. The other modules are left untouched. Use their own PLANET_CONFIG support instead.

## Unloaded vessels

Destructive environment limits also apply to unloaded vessels, destroying the entire craft when violated. See [unloaded-vessel survival checks](ChitakTech-for-modders#unloaded-vessel-survival-checks) for background temperature/G estimates, saved progress, and time-warp sampling limits.
