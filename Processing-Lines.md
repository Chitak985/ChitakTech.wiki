# Processing Lines
Khemistry is a complicated mod, so it has a lot of complicated processing lines that you must understand and be able to build. Examples of some are below:

## The Sandline
The sand processing line, or the Sandline, converts Kerbin/Earth sand into various useful materials. You can get lots of quartz/silicon for solar panels and glass, and a bunch of other materials like Magnetite, Ilmenite, Feldspar, Mica, and more! The latter are obtained in much smaller quantities and are more byproducts rather than the main output. The only things this processing line takes in are Sand, Oxygen, and some acids. Here is the line itself:

```
[Sand] -> Simple Magnetic Separator -> [Non-Magnetic Sand] + [Magnetic Sand]

[Magnetic Sand] -> Precise Magnetic Separator -> [75% pure Magnetite] and [Sand 1]

Sand 1 -> Precise Magnetic Separator -> 65% pure Ilmenite and 55% pure Hematite.

55% pure Hematite and Oxygen -> a 800 C furnace -> 800 C 75% pure Magnetite.
800 C 75% pure Magnetite -> Passive Cooler -> 75% pure Magnetite.

Non-Magnetic Sand -> Weight Separator -> Light Sand and Heavy Sand.

Heavy Sand -> Electrostatic Separator -> Zircon-rich Sand, Rutile-rich Sand, and Mixed Middlings Sand.

Light Sand -> Electrostatic Separator -> Quartz-rich Sand, Feldspar-rich Sand, and Mica-rich Sand.

Quartz-rich Sand -> Multi-Stage Electrostatic Separator -> 90% pure Feldspar, 90% pure Mica, 97% pure Quartz, and Residue 1.

Residue 1 -> Miller -> Milled Residue 1.

Milled Residue 1 -> Multi-Stage Electrostatic Separator -> 90% pure Feldspar, 90% pure Mica, 97% pure Quartz, and Residue 1.

97% pure Quartz -> Dual-Impeller Attrition Scrubber -> 98% pure Quartz.

98% pure Quartz and HCl+H2SO4 Leaching Mixture -> Acid Washer -> less HCl+H2SO4 Leaching Mixture and 99.5% pure Quartz.

99.5% pure Quartz -> 1000 C Furnace -> 1000 C 99.9% pure Quartz.

1000 C 99.9% pure Quartz -> Passive Cooler -> 99.9% pure Quartz.
```