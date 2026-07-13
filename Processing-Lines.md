# Processing Lines
Khemistry is a complicated mod and has a lot of complicated processing lines that you must understand and be able to build. While some of these are optional and are just different ways to get the same resource, most are required to progress through the game. Here is every single processing line currently in the mod:

## Laterite Line
Laterite is an ore found in the Grasslands on Kerbin and allows you to obtain Bloom Iron, an important construction material in the early game.

## Glacial Sulfide Line
This processing line is unlocked after obtaining means of magnetic separation and lets you get nickel as part of an Iron-Nickel-Copper alloy to use in Crude ULV Circuits. You can get Glacial Sulfide Ore from glaical sulfide deposits in Kerbin's Tundra and mine them using your Kerbal. Here's the processing line:

```
[GSOre] -> Sorting -> [GSWaste1] + [GSSortedOre]
[GSSortedOre] -> Crushing -> [GSCrushedOre]
[GSCrushedOre] -> Weight Separator -> [GSWaste2] + [GSConcentrate]
[GSConcentrate] -> Simple Magnetic Separator -> [GSNMConcentrate] + [GSMConcentrate]
[GSMConcentrate] -> Roast Furnace -> [RoastedFeNiCu]
[RoastedFeNiCu] -> Blast Furnace -> [FeNiCuSlag] + [FeNiCu_700_200_100]
```

FeNiCu_700_200_100 can be then refined in a Refining Furnace up to 20 times. This will increase nickel and copper content and decrease iron content. However, after about 10 cycles the nickel content will stop increasing and copper content will increase faster, so if you're trying to get higher purity nickel, don't do this.

You can do the Sorting step on EVA with no equipment whatsoever, the Crushing step using a Mortar and Pestle (earliest option), and the Simple Magnetic Separator step using a handheld magnet separation kit. Do note that in order to do magnetic separation, you will need to get other metals first and magnetize them.

## Nickel Sulfide Line
This processing line is similar to the Glacial Sulfide Line, however you need to dig down a few meters to reach the underground part of a glacial sulfide deposit. The only reason to do this line instead of the Glacial Sulfide one is to get higher yield and skip a refining cycle, as well as have access to a lot more material in a single deposit. (if you somehow ran out) Here's the line:

```
[NSOre] -> Crushing -> [NSCCrushedOre]
[NSCCrushedOre] -> Crushing -> [NSCrushedOre]
[NSCrushedOre] -> Weight Separator -> [NSWaste1] + [NSConcentrate]
[NSConcentrate] -> Simple Magnetic Separator -> [NSNMConcentrate] + [NSMConcentrate]
[NSMConcentrate] -> Roast Furnace -> [RoastedFeNiCu2]
[RoastedFeNiCu2] -> Blast Furnace -> [FeNiCuSlag2] + [FeNiCu_644_228_128]
```

It is very similar to the Glacial Sulfide Line but instead requires you to crush the ore twice instead of sorting it and crushing. You can also refine the output, however only 19 times as it has the same properties as FeNiCu_700_200_100 refined once.

## The Sandline
The sand processing line, or the Sandline, converts Kerbin/Earth sand into various useful materials. This line can be used to obtain high-purity glass and silicon and is expanded as you progress. You can get lots of quartz/silicon for solar panels and glass, and a bunch of other materials like Magnetite, Ilmenite, Feldspar, Mica, and more! The latter are obtained in much smaller quantities and are more byproducts rather than the main output. The only things this processing line takes in are Sand, Carbon Monoxide, and some acids. Here is the line itself:

```
[Sand] -> Simple Magnetic Separator -> [Non-Magnetic Sand] + [Magnetic Sand]
[Magnetic Sand] -> Precise Magnetic Separator -> [75% pure Magnetite] + [Non-Magnetite Magnetic Sand]
[Non-Magnetite Magnetic Sand] -> Precise Magnetic Separator -> [65% pure Ilmenite] + [55% pure Hematite]
[55% pure Hematite] + [Carbon Monoxide] -> 800 C furnace -> [800 C 75% pure Magnetite] + [Carbon Dioxide]
[800 C 75% pure Magnetite] -> Passive Cooler -> [75% pure Magnetite]
[Non-Magnetic Sand] -> Weight Separator -> [Light Sand] + [Heavy Sand]
[Heavy Sand] -> Electrostatic Separator -> [Zircon-rich Sand] + [Rutile-rich Sand] + [Mixed Middlings Sand]
[Light Sand] -> Electrostatic Separator -> [Quartz-rich Sand] + [Feldspar-rich Sand] + [Mica-rich Sand]
[Quartz-rich Sand] -> Multi-Stage Electrostatic Separator -> [90% pure Feldspar] + [90% pure Mica] + [97% pure Quartz] + [Residue 1]
[Residue 1] -> Miller -> [Milled Residue 1].
[Milled Residue 1] -> Multi-Stage Electrostatic Separator -> [90% pure Feldspar] + [90% pure Mica] + [97% pure Quartz] + [Residue 1]
[97% pure Quartz] -> Dual-Impeller Attrition Scrubber -> [98% pure Quartz].
[98% pure Quartz] + [HCl+H2SO4 Leaching Mixture] -> Acid Washer -> [HCl+H2SO4 Leaching Mixture](less) + [99.5% pure Quartz]
[99.5% pure Quartz] -> 1000 C Furnace -> [1000 C 99.9% pure Quartz]
[1000 C 99.9% pure Quartz] -> Passive Cooler -> [99.9% pure Quartz]
```