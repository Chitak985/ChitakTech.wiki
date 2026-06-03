<h1>Khemistry for modders</h1>
The mod patches many things using the <code>:FINAL</code> order attribute in ModuleManager. This means that Khemistry patches are nearly impossible to revert as they overwrite everything they come across either way. If you still want to modify it in any way, use the FINAL patch order and a mod name that starts with a letter after K or just use Z to make sure it is ahead of it in patch ordering..

## Mod Support:
For mods whose author did not reach out for me to add support for their mod yet I see it as something that should have it, I add all of the patches and resources in my mod. For those who did, however, or asked me to, this is ideally what I'd want to do:
- All resources should be inside Khemistry.
  - Pretty much anything may be reused between mods, all resources should be inside Khemistry.
- All "non-procedural procedural" resources, like KerbinOilsands or similar, will need to be inside the mod being supported.
  - They are so specific they are locked to a singular celestial body, they won't be needed if that body isn't present. This also reduces clutter quite a lot.
- All processing recipes should be inside Khemistry.
  - These could be used for something else, and even though they use :NEEDS to not show up if the mod isn't installed, it's nice to keep all the recipes in the same place.
- Any body-specific parts should be in the mod being supported.
  - These aren't common, but having parts for completely different mods that only have one purpose just clutter Khemistry's Part folder is quite annoying. Obviously any parts for new kinds of recipes that are required by a mod will be in Khemistry and will always show up, even if that mod isn't installed.

## Resources:
All Khemistry resources have a `density` of 0.001 to make each unit be equal to one kilogram. They also all have a `volume` of 1 to easier assign a specific amount of resources to tanks.