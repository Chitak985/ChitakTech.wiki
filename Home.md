# Welcome to the Khemistry wiki!
<img width="512" height="256" alt="Khemistry logo" src="https://github.com/user-attachments/assets/84169f16-5697-4f95-bb8f-76a8043de92f"/>

Khemistry is a mod that adds extensive chemistry to KSP by adding every single chemical and other complicated resources, making the game more realistic.

If you would like to add support for Khemistry in your mod or need help as a KSP modder interacting with Khemistry, [go here](https://github.com/Chitak985/khemistry/wiki/Khemistry-for-modders).

## Mod Support
Khemistry supports many mods, however it may also support multiple versions. You can navigate to GameData/Khemistry/KhemistryModSupport.cfg and select versions of some of the mods you may have installed. Not doing so yet having the supported mods installed may lead to issues with the game.

## Parts
Parts with KhemistryAdvancedStorage may require charging, fulfilling passive consumption, or just turning on/off the container. Such parts will void any resources that come in unless the storage is turned on, so be careful. The ones that can store different resources but not in a shared volume will void any resource other than the currently selected, so you should click the green arrow next to the unselected resources to prevent other parts from trying to fill them. Some parts use B9 part switch storage and it works perfectly fine without any voiding or other problems.

## EVA
The kerbal can now do much more things on EVA, such as storing and moving resources around, doing some recipes, and mining.

### Fluid Cells
Fluid cells, a reference to the GregTech and IC2 fluid cells, are EVA items that can take resources out of parts and put them into others. They have a limited operation range, however they work between vessels and can store things indefinitely unless they are a degrading battery or have decaying resources. (uranium) A kerbal also has a built in Suit Cell, Cell 0, that holds ingredients and results of EVA converters.

**WARNING:** All fluid cells on a kerbal, be it in its inventory or the suit cell, will be voided if the kerbal boards something or the fluid cells are taken out of its inventory in any way. (does not apply to the suit cell) Make sure to unload them before doing any of these things or you will lose the resources stored.

## Processing
There are various processing chains in Khemistry, you can see all of them [here](https://github.com/Chitak985/khemistry/wiki/Processing-Lines).

## Resources
Khemistry has thousands of resources. You can use the blue button on the toolbar to open a Resource Dictionary to see all of them, as well as see what recipes they are used in/produced by. Here are also some resource types:

### Alloys
Alloys have the following format:

`name` (`main metal`)

If you are looking for an alloy made using mainly a specific metal, see what is in parenthesis. The copper alloys could be either copper alloys, bronze, and brass, however sometimes that is actually in the name! (for example, White Bronze) The alloys' abbreviations only contain their name, so always check the full name for more information.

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
These are all fuel-related things and include Fuel Pellets, Fuel Assemblies, Fuel Rods, and some other fuels. Depleted Uranium (DUF6) is also here.

### Isotopes
Isotopes are elements with a - and a number after them. (for example He-3) They have specific uses and are sometimes very unstable.

### Mixtures
Mixtures are made up of many things blended together or are diluted fluids. They normally don't specify they are mixtures however.

### Natural Resources
Natural Resources are found in the universe around you and are... natural. They are not made by humans and their abbreviation is always their chemical formula. Natural Resources are the only way to get other resources through chains of ISRUs and processing methods.

### Ore Resources
A type of Natural Resources, these chemically complicated compounds are concentrated with a specific compound and are mixed with a lot of other things. They could be considered mixtures and are the main way of getting a specific metal.

### Procedural Ore/Air Types
Generated for each celestial body, these all have the same display name due to some KSP shenanigans. You can look at their abbreviation (used in resource gauges) to see what body the ore/air belongs to.

### Periodic Table Resources
These resources can be found on the periodic table and their name always says "(Element)" at the end. They are rarely found naturally but can be extracted from compounds through intensive sorting and reactions.

## Oil Processing
Khemistry introduces very complicated oil refining processes, shown in the diagram below: (taken from [https://en.wikipedia.org/wiki/Petroleum_refining_processes](https://en.wikipedia.org/wiki/Petroleum_refining_processes))

<img width="1028" alt="Oil diagram" src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/60/RefineryFlow.png/500px-RefineryFlow.png"/>

## Ores & Mining
While mining things haven't changed much, Khemistry adds a custom ore and pressurized air type for every single celestial body. There are also specific resources for some regions of some planets, however those are not common.