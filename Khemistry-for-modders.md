<h1>Khemistry for modders</h1>
The mod patches many things using the <code>:FINAL</code> patch order in ModuleManager. This means that Khemistry patches are nearly impossible to change as they overwrite everything they come across. If you still want to modify them in any way, use the FINAL patch order and a mod name that starts with a letter after K or just use Z to make sure it is ahead of it in patch ordering.

## Mod Support:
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

## Resources:
Most Khemistry resources have a `density` of 0.001 to make each unit be equal to one kilogram. They also often have a `volume` of 1 to easier assign a specific amount of resources to tanks.

## Khemistry Resource Library
The Resource Library loads all stock ISRU and resources automatically. (support for other kinds of ISRU modules will be added soon) If you want to add a description to a resource, add a khemistryDescription value to the resource.

## Khemistry Classes
You don't really need these for much, but I added descriptions for them here anyway:

### KhemistryDeposit
Shared data for KhemistryUDeposit and KhemistryGDeposit, it contains variables and functions used in both.

### KhemistryUDeposit
The underground version of a KhemistryDeposit, created with deposit type `underground`. Has a start depth and a function to see if a depth is inside of it. One of these is also added as a pair to a `surface` type deposit.

### KhemistryGDeposit
The aboveground version of a KhemistryDeposit, created with deposit type `surface` and `surfaceOnly`. Has a function to see if a depth is inside of it, but it is different from the underground deposit as this one does not have a start depth. It also has a variable for a pair underground deposit used by a `surfaceOnly` type deposit.

### KhemistryRecipe
Holds data imported from `KHEMISTRY_RECIPE` nodes to be used in KhemistryAdvancedRecipeISRU and maybe a GUI later. Has pretty much all of the values a KhemistryAdvancedISRU would have, except for charging values (charge is shared between recipes) and the recipe group (recipes in a KhemistryAdvancedRecipeISRU cannot run simultaneously)

### KSharedMainMenu
Like KShared but loads all deposit definitions and other data that can be only accessed after the entire game loads. It also loads recipes... for some reason.

### KShared
Used for many GUI windows and has the list of deposits, list of recipes, the System.Random class, logger functions, and various static functions to help throughout the code.

### KhemistryResourceInfo
A class that stores information about a resource for KEI. Only has variables.

### KhemistryRecipeIO
Consists of just two variables, resourceName and ratio. Used for inputs and outputs of a recipe in KEI.

### KhemistryRecipeInfo
Stores information about a recipe for KEI. Only has variables.

### KhemistryLibraryLoader
Loads every recipe and resource in the game when in the main menu. These are then used by the KEI.

### KhemistryLibraryGUI
The KEI window that shows up when clicking a button on the toolbar. Shows resources, recipes, and a bunch of data about them.

## Khemistry Part Modules
Khemistry has many part modules and they all have a large comment above their class in the source. These often describe how to use them in configs and what exactly they do. If there isn't, look at the notes at the top of the source file. You can see the source in the Source folder of the main repo folder. I'll still explain some below:

### KhemistryFluidCell
Used to create a part that can carry specific resources. Should only be used for EVA-related items.

- `ResourceMaxAmount`, default 100.0: Maximum amount of resources in `volume` units the cell can carry.
- `TransferDistance`, default 10.0: Maximum distance in meters from the kerbal the cell can transfer resources to.
- `ALLOWED_RESOURCES`: A node with all of the allowed resources, represented by `name` values. This is the internal `name` value of a RESOURCE_DEFINITION that the cell is able to carry. Not setting this will make the part carry anything.

### KhemistryDegradingBattery
A battery that degrades over time and reduces its maximum capacity to 0. Can work with any resource.

**WARNING**: This module may get replaced by KhemistryAdvancedStorage when it will have the same capabilities.

### KhemistryAdvancedStorage
A RESOURCE node that can store one resource only, have multiple variants like a B9 part switch module, or store multiple things at once using the same volume. Has a filter on what resources it supports, ability to charge, ability to consume resources passively, results when either of the previous conditions are not satisfied, and maximum input/output rates, however the latter is not yet implemented. WARNING: Will void things if they are not allowed to come in/out.

### KhemistryAdvancedISRUBase
The base class for many AdvancedISRU types, it holds various variables and methods used in all of them. While it is a PartModule and can be used in a part, doing so will cause problems and it won’t do much.

### KhemistryAdvancedISRU
An advanced ISRU module for use on normal parts like the stock/SystemHeat ISRU module. Is highly configurable and has lots of parameters.

### KhemistryAdvancedRecipeISRU
KhemistryAdvancedISRU but uses recipes loaded from KHEMISTRY_RECIPE definitions. Each recipe has almost all of the parameters of a normal AdvancedISRU and these are swapped around based on whichever is currently running. The main module can also override those if needed. The recipe group is the same for all of the recipes, the charging cost is shared, and there are conditions that can be configured to only select specific recipes.

### KhemistryEVAAdvancedISRU
KhemistryAdvancedISRU but for inventory parts or to be placed on the kerbal itself. It is recommended to use the Combined version for inventory parts as it makes it possible for the converter to store resources to use as well.

### KhemistryKerbal
Automatically added to a kerbal in StockPatches.cfg, it handles a lot of kerbal-related logic like fluid cells and EVA converters. Also allows to configure the fluid cells on the kerbal.

### KhemistryEVACombinedProcessor
KhemistryEVAAdvancedISRU but also has a fluid cell to store resources to use for converting.