# Part Catalog
This page contains the various information on most parts in the game! Some information can be found in the configs, like mass in tons and the description, but everything not there will be here. I use this for recipe calculations but it might be useful for others too, so here it is:

## Crushers

### Stone Mortar and Pestle (StoneMortarAndPestle)

- Outer diameter: 0.6 m
- Inner diameter: 0.36 m
- Outer height: 0.5
- Inner height: 0.3
- EVAConverter with own inventory

## Furnaces

### ALHTF-5x2-T6-1000 Advanced Large Heat Treatment Furnace (AdvancedLargeHeatTreatmentFurnace)

Specification file:

```
CHITAKTECH MACHINE SPECIFICATION — COMPACT INLINE ATMOSPHERE HEAT-TREATMENT FURNACE
VERSION: KHF-5x2-T6-v1

PURPOSE:
This machine is a compact continuous industrial heat-treatment furnace intended primarily for aerospace-grade aluminum heat treatment (especially Aluminum 6061 -> 6061-T6), but it can also perform annealing, tempering, aging, stress relief, ceramic sintering, copper annealing, titanium stress relief, and similar controlled thermal-processing recipes.

==================================================
PHYSICAL MACHINE DESCRIPTION
==================================================

EXTERNAL GEOMETRY:
- Main body shape: horizontal cylinder
- Diameter: 5.0 meters
- Height/length: 2.0 meters
- Approximate dry mass: 28,000 kg (28 tons)

VISUAL APPEARANCE:
- Large flat industrial cylinder
- Heavy thermal insulation
- Multiple segmented shell panels
- Copper induction power busbars
- Top-mounted gas circulation units
- Side conveyor openings
- Rear electrical and coolant connections
- Bottom support ring and vibration mounts

INTERNAL LAYOUT:
1. Input lock chamber
2. Preheat section
3. Main solution heat-treatment zone
4. Quench ring/spray section
5. Artificial aging zone
6. Cooling/output lock

MATERIAL FLOW:
- Continuous inline conveyor
- Material moves constantly through furnace
- No batch loading unless specifically modified

==================================================
OPERATING PRINCIPLES
==================================================

MAIN FUNCTIONS:
- Controlled atmosphere heat treatment
- Solution heat treatment
- Artificial aging
- Annealing
- Stress relieving
- Controlled quenching

HEATING METHOD:
- Primarily induction heating
- Supplemental MoSi2 radiant heating elements

ATMOSPHERE:
- Recirculating argon atmosphere
- Slight positive pressure
- Oxygen and moisture filtered

STANDARD PROCESS ENVIRONMENT:
- 99.99% argon preferred
- 99.9% argon minimum
- Deionized water preferred for quench
- Filtered industrial water minimum

==================================================
BASELINE MACHINE PERFORMANCE
==================================================

DEFAULT THROUGHPUT:
- Approximately 18 kg/s continuous metal throughput

DEFAULT ELECTRICAL LOAD:
- Approximately 16 MW electrical draw

GT POWER TIER:
- 8192 V

AMPERAGE:
- Approximately 1953 A

CALCULATION:
P = V * I
16,000,000 W / 8192 V = 1953.125 A

==================================================
DEFAULT 6061 -> 6061-T6 RECIPE
==================================================

INPUTS:
- Aluminum 6061: 18.0 kg/s
- Water: 0.25 kg/s
- Argon: 0.003 kg/s

OUTPUTS:
- Aluminum 6061-T6: 18.0 kg/s

NOTES:
- T6 is NOT a new alloy
- Material chemistry remains almost identical
- Strength increase comes from microstructural precipitation hardening

PROCESS:
1. Heat to ~530 C
2. Hold at temperature
3. Rapid quench
4. Artificial aging at ~160-180 C

==================================================
RESOURCE LIST — MACHINE CONSTRUCTION
==================================================

STRUCTURAL MATERIALS:
- Type 310 Stainless Steel: 7400 kg
- ASTM A516 Grade 70 Carbon Steel: 3600 kg

REFRACTORY/INSULATION:
- High-Alumina Refractory Brick (85% Al2O3): 4800 kg
- Alumina-Silica Ceramic Fiber: 2900 kg
- Silicon Carbide Refractory Panels: 1050 kg

HEATING SYSTEMS:
- OFHC Copper: 2650 kg
- Molybdenum Disilicide Heating Elements: 680 kg

MOTION/HANDLING:
- Titanium Grade 5 (Ti-6Al-4V): 540 kg
- Aluminum 6061-T6: 920 kg
- Inconel 718: 460 kg

QUENCH SYSTEM:
- 304L Stainless Steel: 780 kg
- Silicon Nitride Ceramic: 140 kg

ATMOSPHERE CONTROL:
- Hastelloy X: 240 kg
- Activated Carbon + Molecular Sieves: 160 kg

ELECTRONICS:
- Silicon Carbide Semiconductor Assemblies: 120 kg
- Gold: 3.5 kg
- High-Purity Fused Silica: 95 kg

==================================================
HOW FUTURE RECIPES SHOULD BE CALCULATED
==================================================

FOR FUTURE RECIPES, USE THESE RULES:

1. THROUGHOUT LIMIT
- Base machine throughput is ~18 kg/s for aluminum-density materials
- Heavier/slower-heating materials reduce throughput
- Thin/light materials can increase throughput

2. POWER SCALING
Power depends mostly on:
- specific heat capacity
- processing temperature
- dwell time
- quench severity
- thermal conductivity
- atmosphere requirements

Approximate scaling:
Higher temperature = much higher power draw

3. GT VOLTAGE RULES
- Small recipes: 512 V or 2048 V
- Standard industrial mode: 8192 V
- Extremely high-temp or exotic processing: 32768 V possible

Keep voltage fixed when possible.
Adjust amperage from:
I = P / V

4. ATMOSPHERE RULES
Argon used when:
- oxidation-sensitive metals
- titanium
- aluminum
- superalloys
- superconductors

Vacuum mode may replace argon for:
- titanium
- advanced ceramics
- superconductors

5. WATER/QUENCH RULES
Water usage depends on:
- thermal mass
- quench aggressiveness
- process temperature

Some recipes may instead use:
- oil quench
- helium quench
- argon gas quench
- molten salt cooling

6. OUTPUT MASS RULES
Most heat treatment recipes:
- conserve mass almost perfectly
- change crystal structure, not chemistry

Typical loss:
0% to 1%

7. MACHINE TYPE LIMITATIONS
GOOD FOR:
- heat treatment
- annealing
- tempering
- stress relief
- artificial aging
- ceramic sintering
- copper annealing
- titanium processing

BAD FOR:
- ore smelting
- raw chemical refining
- blast furnace operation
- massive casting

==================================================
EXPECTED FUTURE RECIPE FORMAT
==================================================

Recipe format should look like:

INPUTS:
- Material A: X kg/s
- Atmosphere gas: X kg/s
- Cooling medium: X kg/s

OUTPUTS:
- Processed Material: X kg/s

POWER:
- Voltage tier
- Amperage
- Total MW

TEMPERATURE:
- Main process temperature
- Quench type
- Atmosphere type

==================================================
IMPORTANT DESIGN PHILOSOPHY
==================================================

This machine is NOT:
- a smelter
- a blast furnace
- a refinery

It IS:
- a precision aerospace-grade thermal processing center

Primary engineering focus:
- temperature uniformity
- atmosphere purity
- controlled cooling rates
- automation
- metallurgical precision
- continuous inline operation

END SPECIFICATION
```

### Primitive Bloomery (PrimitiveBloomery)

- Copy of the Fuselage, it is a cylinder with diameter 0.625 meters and 1 meter tall.

## Mixers

### Octagonal Strut with a Mixer (strutOctoMixer)
- 34.4 liters mixing volume.
- Mixing chamber: Cylinder, 0.5 m diameter × 0.175276 m tall.
- Two hollow side supports 0.3 × 0.3 × 0.075 m segments for wiring, pumps, and electronics.
- Primary construction materials: 316L stainless steel, PTFE lining, Hastelloy C-276, high-alumina ceramic, Titanium Grade 5, Inconel 625, and other corrosion-resistant materials.
- Material cost totaling about 170 kg, with 316L stainless steel forming the main shell, PTFE protecting the acid-contact surfaces, and Hastelloy, ceramics, and superalloys used only where necessary.
- Closer to an inline static/dynamic chemical mixer with an integrated pump than a miniature stirred tank. That distinction matters because a 34-liter chamber can support a high continuous flow if the residence time is short.

### Industrial Mixer (IndustrialMixer)
- The main cylinder is 10.5 meters in diameter and 20.4627 meters high. It has an oblate cylinder that is hollow inside and makes the main cylinder have more mixing volume. The oblate cylinder is in the center of the cylinder and it is 14.2182 meters at its widest point, 10 meters at its least widest point, and it is 8.13105 meters tall. The structure also has an ico sphere for electronics and similar things located on the side, it is about 7.48 meters in diameter and is mostly outside the main cylinder. The structure also has two beams on opposite sides and outside, being 9.13633 meters long, with the bases being 3.36438 meters by 2.1 meters. These beams are completely outside the structure and while they do touch it, they and the main structure lose barely any volume.
- 2200 m3 effective mixing volume

## Settling Tanks

### Small Automated Decanter Settling Tank (SmallAutoSettlingTank)

- Copy of the Fuselage, it is a cylinder with diameter 0.625 meters and 1 meter tall.
- Stainless Steel housing
- Stainless Mesh used in the process
- 307 liters internal volume

## Weight Separators

### Probodobodyne RoveWeight (probeRoverBodyWS)

- Exact copy of the Probodyne Rovemate rover probe core, it is a cube that is 1.01351 x 1.48203 x 0.448226 meter box.