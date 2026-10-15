# Welcome to the ChitakTech wiki!
<img width="512" height="256" alt="ChitakTech logo" src="https://raw.githubusercontent.com/Chitak985/khemistry/refs/heads/main/ChitakTech/Flags/Logo.png"/>

ChitakTech is a mod that adds extensive chemistry to KSP by adding every single chemical and other complicated resources, making the game more realistic.

If you would like to add support for ChitakTech in your mod or need help as a KSP modder interacting with ChitakTech, [go here](https://github.com/Chitak985/khemistry/wiki/ChitakTech-for-modders).

If you want to look through the current part list, use the configs in ChitakTech/Parts and the [Part Catalog](https://github.com/Chitak985/khemistry/wiki/Part-Catalog).

## Mod Support
ChitakTech supports many mods, however it may also support multiple versions. You can navigate to GameData/ChitakTech/ChitakTechModSupport.cfg and select versions of some of the mods you may have installed. Not doing so yet having the supported mods installed may lead to issues with the game.

## Storage
Parts with ChitakTechStorage may require charging, fulfilling passive consumption, or just turning on/off the container. These won't work with non-ChitakTech engines and some other things that check part contents directly.

Most other ChitakTech parts use B9 Part Switch, however the selected resource for storage can only be configured when launching the vessel.

## Materials
Materials are the main way ChitakTech tracks properties of complicated resources. They have an entire resource system dedicated to producing and storing them, so they won’t work with stock resources or unsupported mods. They also use ChitakTechMaterialStorage and the Kerbal material suit cell for storage.

They can have shapes, sizes, and internal parameters that make them different from other material instances. ChitakTech's built-in construction system uses them for material costs.

Some parts can output materials with configurable size, shape, and parameters to be able to match the specific requirements the mod sometimes requests. Note that these adjustments usually change the inputs and byproduct outputs of the converter.

With the built-in construction system, a material sender can deliver whole material
instances from vessel `ChitakTechMaterialStorage` modules to an unlimited, per-save KSC
material ledger. VAB material costs match the stored material's name, shape, size, and
configured parameter requirements. The KSC combines only exactly matching stacks and
never performs contaminated material merges.

## EVA
The kerbal can now do much more things on EVA, such as storing and moving resources around, doing some recipes, and mining.

### Fluid Cells
Fluid cells, a reference to the GregTech and IC2 fluid cells, are EVA items that can take resources out of parts and put them into others. They have a limited operation range, however they work between vessels and can store things indefinitely unless they are a degrading battery or have decaying resources. (uranium) A kerbal also has a built in Suit Cell, Cell 0, that holds ingredients and results of EVA converters.

**WARNING:** All fluid cells on a kerbal, be it in its inventory or the suit cell, will have their contents voided if the kerbal boards something or the fluid cells are taken out of its inventory in any way. Make sure to fully unload them before doing any of these things or you will lose the resources stored.

### Handheld Converters
There are some cargo parts that a kerbal can hold and use them to convert things from one to another. They will have red text in their description containing “handheld” and often “operated manually” if it will require you to manually click a button to do each one second cycle. Such parts will also hold resources to convert from and to, acting like fluid cells with a limited number of allowed resources and very small capacity. Like fluid cells, their contents will be voided if they are taken out of a kerbal’s inventory or the kerbal boards something.

### Suit Converters
While called “Suit” converters, they aren’t always embedded into the suit. Some of these converters can include mining ore out of a deposit, collecting sand, and sorting rocks. These converters do not have any inventory of their own and will exclusively use the suit cell for inputs and outputs.

### Occupation
All converter parts that are operated manually can be automated with an EVA kerbal. Just press “Enable Automatic Occupation” and make sure it is also enabled on the kerbal. The kerbal that is within range of the converter will begin working, automatically operating the converter at the maximum possible efficiency. This will make the kerbal unable to move, so to leave you need to first turn off automatic occupation on the kerbal and press “Leave Occupation”. The converter will stop, but any kerbal that ends up in its range with automatic occupation will immediately take the job and start the converter.

Unless you need the converter to run a precise number of cycles, this should be the main way to operate a manual converter. For example, without this, operating a bloomery before steam or water power is impossible because it takes excruciatingly long to produce anything and requires multiple manual machines working at the same time. (the bloomery itself and manual bellows)

The kerbal will continue operating the machine even if you switch away from them, but like with automatic machines, unloading them will pause everything temporarily.

## Power
Making power is essential in ChitakTech, whether you're making steam for some stamp mills or MAX energy for a planetary miner beam, you will always need it. Pretty much every part that consumes energy to do things will have a buffer to run for 1 second (another gregtech reference lol), however this doesn't apply to machines that require charging. You can also use transformers to step up or down voltages to provide power for machines easier, because a lot of machines use hundreds or even thousands of amps per second and you would usually keep them for a later tier and step down the power from a higher voltage.

### Power for New Machines
When you just acquired a Crude Circuit of the next tier, you may realize that you do not yet have Power Circuits for easy power and transformers. The only way to solve this is to build primitive power generators to get your first Basic and Power Circuits to unlock transformers and other power methods, however use the simple power generators as briefly as possible as they are very inefficient and overall bad. In some cases you may need to use transformers to get the voltages instead.

## Processing
There are various processing chains in ChitakTech, you can see all of them [here](https://github.com/Chitak985/khemistry/wiki/Processing-Lines).

## Converters
Converters in ChitakTech are not just special parts that require cooling. They can be found literally anywhere: on your kerbal, in their inventory, on a fusion reactor, pod... While there are some normal stock or SystemHeat converters that are as simple as pressing a button to start the converter or stop it, most are ChitakTechISRU converters.

Such converters may require charging before startup, have specific conditions they can work at, or only work when over a deposit. (often used in miners) They can also powerfail if a resource runs out (often energy), which can cause it to either pause, stop, void inputs, require maintenance, or explode (depends on the part). Some of these could be used from EVA, or even required to be used from EVA, such as a bloomery. Finally, the converter may be manual (press a button to run a cycle) or require kerbals to be near the part and be “occupied” by it. For manual converters, you can turn on automatic cycling for a kerbal to run cycles by themselves. Note that this will occupy the kerbal and make them unable to do anything else. See [ChitakTechISRU](%5BPartModule%5D-ChitakTechISRU) for more information about this ISRU.

### Maintenance

ChitakTechISRU can develop maintenance issues in specific stages that change their operating
multipliers. Use **Fix maintenance** to request repairs, or **Auto maintenance
fixing: On/Off** to enable eligible automatic repairs. Repairs can require supplies,
tools, nearby EVA Kerbals, seated crew, and time. See
[ChitakTechISRU](%5BPartModule%5D-ChitakTechISRU) for configuration and stage-history rules.

## Resources
ChitakTech has thousands of resources. You can use the blue button on the toolbar to open the ChitakTech Engineering Index to see all of them, as well as see what recipes they are used in/produced by. Here are also some resource types:

### Alloys
Most alloys have the following format:

`name` (`main metal`)

If you are looking for an alloy made using mainly a specific metal, see what is in parenthesis. The copper alloys could be either copper alloys, bronze, and brass, however sometimes that is actually in the name! (for example, White Bronze) The alloys' abbreviations only contain their name, so always check the full name and description for more information.

### HEAFs
High-entropy Alloy Films, or HEAFs for short, are a special subtype of another type of alloy, HEA, or High-entropy Alloy. These are made up from multiple specific elements and are quite complicated to create. HEAFs' names have the following format:

`formula` (HEAF)

In this case, the display name can be used to determine whether the resource is a compound of some kind or an HEAF, however abbreviations only show their formulas. You can find the elements they're composed of in the formula and most of the time that is what is used for their production.

### Fuel Assemblies
Fuel Assemblies have the word Assembly somewhere in their display name and abbreviation. These are used as fuel in various machines, most commonly nuclear reactors. They are made up of Fuel Rods put into a square plate with holes.

### Fuel Rods
Fuel Rods have the word Rod somewhere in their display name and abbreviation. If you see "Fission Rod", that means this fuel rod is made for nuclear reactors, however most of the time they need to be put into a Fuel Assembly first. They are the main component of Fuel Assemblies and are made from a stack of Fuel Pellets in a tube.

### Fuel Pellets
Fuel Pellets have the word Pellets somewhere in their display name and abbreviation. These are used in fission and fusion engines, but sometimes in other machines too. They compose Fuel Rods.

### Fuel Resources
These are all fuel-related things and include Fuel Pellets, Fuel Assemblies, Fuel Rods, and some other fuels. Depleted Uranium (DUF6) and other depleted fuels are also here.

### Isotopes
Isotopes are elements with a - and a number after them. (for example He-3) They have specific uses and are sometimes very unstable.

### Mixtures
Mixtures are made up of many things blended together or are diluted fluids. They normally don't specify they are mixtures however.

### Natural Resources
Natural Resources are found in the universe around you and are... natural. They are not made by humans and their abbreviation is always their chemical formula. Natural Resources are the only way to get other resources through chains of ISRU and processing methods.

### Ore Resources
A type of Natural Resources, these chemically complicated compounds are concentrated with a specific compound and are mixed with a lot of other things. They could be considered mixtures and are the main way of getting a specific metal.

### Procedural Ore/Air Types
Generated for each celestial body, these all have the same display name due to some KSP shenanigans. You can look at their abbreviation (used in resource gauges) to see what body the ore/air belongs to.

### Elementally Pure Resources
These resources can be found on the periodic table and their name always says "(Elementally Pure)" at the end. These are nearly impossible to obtain and have a small range of uses, being the purest possible substances. Some, such as Uranium, would decay and instantly lose their purity, so there are metastable versions that will never decay.

## Oil Processing
ChitakTech introduces very complicated oil refining processes, shown in the diagram below: (taken from [https://en.wikipedia.org/wiki/Petroleum_refining_processes](https://en.wikipedia.org/wiki/Petroleum_refining_processes))

<img width="1028" alt="Oil diagram" src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/60/RefineryFlow.png/500px-RefineryFlow.png"/>

## Ores & Mining
While mining things haven't changed much, ChitakTech adds a custom ore and pressurized air type for every single celestial body. There are also specific resources for some regions of some planets, however those are not common.

### Deposits
One thing that did change are deposits. Some things can only be found in an underground or above ground deposit, that is generated randomly for each save. They usually have specific biomes they are able to spawn in and there are converters that can mine them.

### Deposit Locator
A temporary thing, pressing the blue toolbar button will show nearby deposits and the distance to them in meters. With some triangulation, you can find a deposit's exact location and don't waste time running around trying to find one.
