# Processing Lines
ChitakTech is a complicated mod and has a lot of complicated processing lines that you must understand and be able to build. While some of these are optional and are just different ways to get the same resource, most are required to progress through the game. Here is every single processing line currently in the mod:

## Laterite Line
Laterite is an ore found in the Grasslands on Kerbin and allows you to obtain Bloom Iron, an important construction material in the early game. It is available after obtaining a blommery and metallurgical charcoal. Here's the processing line:
```
Kerbal mining deposit with bare hands -> [SurfaceLateriteOre]
[SurfaceLateriteOre] -> Metallurigical Roaster -> [RoastedLateriteOre]
[RoastedLateriteOre] -> Crushing -> [CrushedRLateriteOre]
[CrushedRLateriteOre] -> Washing -> [PurifiedCRLateriteOre] + [PurifiedCRLateriteOreWaste]
[PurifiedCRLateriteOre] -> Gravity Separation -> [HeavyPCRLateriteOre] + [LightPCRLateriteOre]
[HeavyPCRLateriteOre] + [Flux Limestone] + [Metallurgical Charcoal] -> Bloomery -> [Bloom Iron (Material)] + [BloomIronLateriteSlag]
```
- Mining can be done with absolutely nothing as long as you find the deposit and walk a kerbal there.
- A kerbal can create a 2.5 m Roasting Pile from nothing, you just need to get Metallurgical Charcoal for it.
- The most primitive way to crush something is with a Stone Mortar and Pestle.
- You can cut a pine log with an axe and turn it into a wooden basin to wash ore, which can also collect water for the washing process.
- Kerbals can create 0.625 m storage piles from nothing and you can use those to store any of the ingredients or products of this line.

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
The sand processing line, or the Sandline, converts Kerbin/Earth sand into various useful materials. This line can be used to obtain high-purity glass and silicon and is expanded as you progress. You can get lots of quartz/silicon for solar panels and glass, and a bunch of other materials like Magnetite, Ilmenite, Feldspar, Mica, and more! The latter are obtained in much smaller quantities and are more byproducts rather than the main output.

### Full Processing Line
```
- Sand -> [Screening] -> Screened Sand + Sand Screening Oversize
- Screened Sand + Water -> [Washing] -> Screened Sand Contaminated Washwater + Purified Sand Slurry
- Purified Sand Slurry -> [Attrition Scrubbing] -> Scrubbed Sand Slurry
- Scrubbed Sand Slurry -> [Hydrocyclone] -> Scrubbed Sand Fine Slimes + Scrubbed Classified Sand Slurry
- Scrubbed Classified Sand Slurry -> [Gravity Separator] -> Light-fraction of Sand 1 Slurry + Heavy fraction of Sand 1 Slurry

- Heavy fraction of Sand 1 Slurry -> [Wet Magnetic Separator] -> Magnetite-rich Heavy fraction of Sand 1 Slurry + Sand 2 Slurry
- Sand 2 Slurry -> [Wet High-Intensity Magnetic Separator] -> Ilmenite-rich Sand 2 Slurry + Sand 3 Slurry
- Sand 3 Slurry -> [Centrifuge] -> Wet Sand 3 + Sand 3 Process Water
- Wet Sand 3 -> [Drying] -> Sand 3
- Sand 3 -> [High-Tension Electrostatic Separation] -> Rutile-rich Sand 3 + Zircon-rich Sand 3 + Sand 3 Electrostatic Middlings
- Sand 3 Electrostatic Middlings -> [High-Tension Electrostatic Separation] -> Rutile-rich Sand 3 + Zircon-rich Sand 3 + Secondary Sand 3 Electrostatic Middlings
- Secondary Sand 3 Electrostatic Middlings -> [High-Intensity Magnetic Separator] -> Weakly Magnetic Sand 3 Electrostatic Middlings + Nonmagnetic Sand 3 Electrostatic Middlings
- Weakly Magnetic Sand 3 Electrostatic Middlings -> [Controlled High-Intensity Magnetic Separator] -> More-Magnetic Sand 3 Electrostatic Middlings + Weakly Magnetic REE-Mineral Sand 3 Electrostatic Middlings
- Weakly Magnetic REE-Mineral Sand 3 Electrostatic Middlings -> [Gravity Separator] -> REE-Rich Heavy-Mineral Sand 3 Electrostatic Middlings + Mixed Heavy-Mineral Sand 3 Electrostatic Middlings Tailings
- REE-Rich Heavy-Mineral Sand 3 Electrostatic Middlings + Water + Monazite Flotation Reagents -> [Flotation] -> Monazite-rich Sand 3 Electrostatic Middlings + REE-Rich Heavy-Mineral Sand 3 Electrostatic Middlings Flotation Tailings
- Nonmagnetic Sand 3 Electrostatic Middlings -> [Size Classification] -> Sand 14 + Fine Nonmagnetic Sand 14 Residue
- Sand 14 + Water -> [Mixer] -> Sand 14 Slurry
- Sand 14 Slurry -> [Gravity Separation] -> Light-fraction of Sand 14 Slurry + Heavy-fraction of Sand 14 Slurry
- Heavy-fraction of Sand 14 Slurry -> [Drying] -> Heavy-fraction of Sand 14
- Heavy-fraction of Sand 14 -> [High-Tension Electrostatic Separation] -> Rutile-rich Sand 3 + Zircon-rich Sand 3 + Secondary Sand 3 Electrostatic Middlings + Final Sand 3 Electrostatic Middlings

- Light-fraction of Sand 1 Slurry -> [Centrifuge] -> Light-fraction of Sand 1 + Light-fraction of Sand 1 Process Water
- Light-fraction of Sand 1 -> [Attrition Scrubbing] -> Scrubbed Light-fraction of Sand 1
- Scrubbed Light-fraction of Sand 1 -> [High-Intensity Magnetic Separator] -> Scrubbed Light-fraction of Sand 1 Magnetic Impurities + Sand 11
- Sand 11 + Water + Mica Flotation Reagents -> [Flotation] -> Mica-rich Sand 11 Froth + Sand 12 Slurry
- Sand 12 Slurry + Feldspar Flotation Reagents -> [Flotation] -> Feldspar-rich Sand 12 Froth + Sand 13 Slurry
- Sand 13 Slurry -> [Centrifuge] -> Sand 13 Process Water + Wet Sand 4
- Wet Sand 4 + Water -> [Washing Centrifuge] -> Sand 4 Contaminated Washwater + Wet Washed Sand 4
- Wet Washed Sand 4 + H2SO4-HCl Leaching Mixture 1 -> [Acid Leaching] -> Acidic Sand 4 Slurry
- Acidic Sand 4 Slurry -> [Centrifuge] -> Sand 4 Contaminated H2SO4-HCl Leaching Mixture 1 + Acidic-Wet Sand 5
- Acidic-Wet Sand 5 + Deionized Water -> [Washing Centrifuge] -> Sand 5 Contaminated Washwater + Wet Sand 5
- Wet Sand 5 -> [Drying] -> Sand 5
- Sand 5 -> [1000C Heat] -> 1000C Heated Sand 5
- 1000C Heated Sand 5 + Deionized Water -> [Thermal Quencher] -> Wet Sand 6 + Sand 6 Contaminated Quench Water
- Wet Sand 6 -> [Drying] -> Sand 6
- Sand 6 -> [Miller] -> Milled Sand 6
- Milled Sand 6 + Deionized Water -> [Mixer] -> Milled Sand 6 Slurry
- Milled Sand 6 Slurry -> [Hydrocyclone] -> Milled Sand 6 Fine Slimes + Sand 7
- Sand 7 -> [High-Intensity Magnetic Separator] -> Sand 7 Magnetic Impurities + Sand 8

- Sand 8 + H2SO4-HCl Leaching Mixture 1 -> [Acid Leaching] -> Acidic Sand 8
- Acidic Sand 8 -> [Centrifuge] -> Sand 8 Contaminated H2SO4-HCl Leaching Mixture 1 + Acidic-Wet Sand 9
- Acidic-Wet Sand 9 + Deionized Water -> [Washing Centrifuge] -> Sand 9 Contaminated Acidic Washwater + Sand 9 Slurry
- Sand 9 Slurry -> [Dryer] -> Sand 9
OR
- Sand 8 + HF Leaching Mixture 1 -> [Acid Leaching] -> Highly Acidic Sand 8
- Highly Acidic Sand 8 -> [Centrifuge] -> Sand 8 Contaminated HF Leaching Mixture 1 + Acidic-Wet Sand 10
- Acidic-Wet Sand 10 + Deionized Water -> [Washing Centrifuge] -> Sand 10 Contaminated Acidic Washwater + Sand 10 Slurry
- Sand 10 Slurry -> [Dryer] -> Sand 10
```

## Inputs and Outputs
```
- Sand
- H2SO4-HCl Leaching Mixture 1
- HF Leaching Mixture 1
- Water
- Deionized Water
- Mica Flotation Reagents
- Feldspar Flotation Reagents

- Sand Screening Oversize
- Screened Sand Contaminated Washwater
- Scrubbed Sand Fine Slimes (clay, fine minerals, and water)
- Magnetite-rich Heavy fraction of Sand 1 Slurry
- Ilmenite-rich Sand 2 Slurry
- Sand 3 Process Water
- Rutile-rich Sand 3
- Zircon-rich Sand 3
- Monazite-rich Sand 3 Electrostatic Middlings
- REE-Rich Heavy-Mineral Sand 3 Electrostatic Middlings Flotation Tailings
- Mixed Heavy-Mineral Sand 3 Electrostatic Middlings Tailings
- Fine Nonmagnetic Sand 14 Residue
- Light-fraction of Sand 14 Slurry
- Final Sand 3 Electrostatic Middlings

- Light-fraction of Sand 1 Process Water
- Scrubbed Light-fraction of Sand 1 Magnetic Impurities
- Mica-rich Sand 11 Froth
- Feldspar-rich Sand 12 Froth
- Sand 13 Process Water
- Sand 4 Contaminated Washwater
- Sand 4 Contaminated H2SO4-HCl Leaching Mixture 1
- Sand 5 Contaminated Washwater
- Sand 6 Contaminated Quench Water
- Milled Sand 6 Fine Slimes
- Sand 7 Magnetic Impurities

- Sand 8 Contaminated H2SO4-HCl Leaching Mixture 1
- Sand 9
- Sand 9 Contaminated Acidic Washwater
OR
- Sand 8 Contaminated HF Leaching Mixture 1
- Sand 10
- Sand 10 Contaminated Acidic Washwater
```

## Sand Definitions
```
1: Scrubbed, classified, and screened sand
2: Heavy fraction of Sand 1 with reduced Magnetite
3: Heavy-mineral Fraction of Sand 1 with reduced magnetic minerals
4: Quartz-rich fraction after Mica/Feldspar removal and washing
5: Sand 4 leached with 2:1 H2SO4-HCl Mixture
6: Purified, Calcined, and Quenched Sand 5
7: Milled and Classified Sand 6
8: Sand 7 with reduced magnetic impurities
9: Sand 8 leached with 2:1 H2SO4-HCl Mixture
10: Sand 8 leached with HF acid
11: Scrubbed Light-fraction of Sand 1 with reduced magnetic impurities
12: Sand 11 with reduced Mica
13: Sand 12 with reduced Feldspar
14: Properly Sized Nonmagnetic Sand 3 Electrostatic Middlings Grains
```