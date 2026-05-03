# Processing Lines
Khemistry is a complicated mod, so it has a lot of complicated processing lines that you must understand and be able to build. Examples of some are below:

## The Sandline
The sand processing line, or the Sandline, converts Kerbin/Earth sand into various useful materials. You can get lots of quartz/silicon for solar panels and glass, and a bunch of other materials like Magnetite, Ilmenite, Feldspar, Mica, and more! The latter are obtained in much smaller quantities and are more byproducts rather than the main output. Here is the line itself:

```
Sand -> [Simple Magnetic Separator] -> Non-Magnetic Sand + Magnetic Sand.

Magnetic Sand -> [Precise Magnetic Separator] -> 75% pure Magnetite (Sand) + Sand 1
Sand 1 -> [Precise Magnetic Separator] -> 65% pure Ilmenite (Sand) + 55% pure Hematite (Sand)
55% pure Hematite (Sand) + CO -> [800 C Rolling Kiln] -> [Cooler] -> 75% pure Magnetite (Sand) + CO2

Non-Magnetic Sand -> [Weight Separator] -> Light Sand + Heavy Sand

Heavy Sand -> [Electrostatic Separator] -> Zircon-rich Sand + Rutile-rich Sand + Mixed Middlings Sand
*This will be extended later*

Light Sand -> [Electrostatic Separator] -> Quartz-rich Sand + Feldspar-rich Sand + Mica-rich Sand
Quartz-rich Sand -> [Multi-Stage Electrostatic Separator] -> 90% pure Feldspar (Sand) + 90% pure Mica (Sand) + 97% pure Quartz (Sand) + Residue 1
Residue 1 -> [Miller] -> [Multi-Stage Electrostatic Separator] -> 90% pure Feldspar (Sand) + 90% pure Mica (Sand) + 97% pure Quartz (Sand) + Residue 1
97% pure Quartz (Sand) -> [Attrition Scrubber] -> 98% pure Quartz (Sand)
98% pure Quartz (Sand) + HCl+H2SO4 Leaching Mixture -> [Acid Washer] -> 99.5% pure Quartz (Sand) + HCl+H2SO4 Leaching Mixture
99.5% pure Quartz (Sand) -> [1000 C Furnace] -> [Cooler] -> 99.9% pure Quartz (Sand)
*This will be extended later*
```