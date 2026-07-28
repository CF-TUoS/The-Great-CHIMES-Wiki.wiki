## Overview

Co-Packaged Optics (CPO) are optical devices incorporated onto or inside a chip, rather than being external edge-mounted devices.
The reduction in path length of the electrical signals when CPO are used reduces power consumption and increases data speeds whilst also providing more flexibility when laying out a photonic circuit.

## Micro-Ring Modulators & Resonators
Micro-Ring Modulators aka Micro Ring Resonators (MRRs) are small, finely tuned circular pattern waveguides, which interacts with light to convert electrical information into optical signals.<br>
The pattern is designed such that specific wavelengths of light resonate, causing constructive interference of the input light to alter the optical output power.<br>
The output power can then be modulated by altering the refractive index of the material, typically achieved by applying a small voltage across an internal p-n junction.
This avoids the need to directly modulate the laser power, which is typically slower and consumes more power.
The device temperature must be carefully controlled as any changes here can also alter the refractive index enough to corrupt the output signal.

The figure below shows a simplified design of an MRR from [Ansys](https://optics.ansys.com/hc/en-us/articles/360042322794-Ring-Modulator), with a p-n junction formed along part of the circular waveguide and a voltage applied to the "V" and "GND" pads to alter the resonant wavelength. 

<img width="735" height="516" alt="image" src="https://github.com/user-attachments/assets/de88e85e-4b8f-47d2-8d67-7f02b6323ed8" />

## Silicon Waveguides

Waveguides are channels used to guide light down a confined path using total internal reflection (TIR).<br>
Silicon has a relatively high refraction index of ~3.45, so surrounding it in a lower index material like Silicon Dioxide (~1.45) makes an efficient light pipe.
These are typically etched into the device or interposer and require very tight tolerances to correctly confine the input light. 

The width of the channel is proportional to the materials' refractive index and the light wavelength using the formula: `width = lambda / refractive index`.
What this means is that the channel width matches the wavelength of the light inside the medium and thus acts as a resonant cavity.

The channel height is usually smaller, often approximately half, to isolate just the transverse electric mode from the transverse magnetic mode, essentially polarising the light without adding any additional optical elements.

The minimum bend radius typically needs to be >10x the width of the channel. 
Any smaller than this and the losses increase significantly.

The oxide layer used for cladding should also be considerably thicker than the waveguide core, on the order of 10x thicker, to avoid significant losses into the cladding and substrate.