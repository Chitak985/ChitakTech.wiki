# Machine Properties
Many machines in ChitakTech have various properties that define what they can handle.

## Mixer
- **Mixing (tip) Speed**, `m/s`: The speed of the mixer head as it moves through material. Calculated as `(2*pi*radius*rpm)/60`.
- **Mixer (shear) Strength**, `Pa`: Represents how much tangential force the mixer can impose on the material. Calculated as `shearStress = dynamicViscosity * shearRate`.
- **Shear Rate**, `s-1` (inverse second).
- **Maximum Viscosity**, `Pa*s`: The maximum viscosity the mixer can handle.
- **High-Pressure Homogenization Pressure**, `Pa`.
- **Chamber Pressure**, `Pa`.
- **Temperature**, `C`.
- **Atmosphere**, `percentages of gases`.
- **Mixing Material Solid Percentage**, `volume percentage`.
- **Maximum Particle Size**, `mm`.
- **Mixing Material Abrasiveness**, `dimensionless`.
- **Yield Stress**, `Pa`. Pressure until the material can start flowing.

