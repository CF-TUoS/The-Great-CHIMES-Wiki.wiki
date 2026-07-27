**Peltier-Seebeck Effect**
The Peltier and Seebeck Effects are closely related, and are often referred to as the Peltier-Seebeck Effect.
Put simply, the Peltier Effect describes how passing a current through a thermocouple junction creates a temperature difference, whilst the Seebeck Effect describes how temperature differences create a voltage.

**Seebeck Coefficients**

Every material has a defined Seebeck Coefficient, which is a measure of the magnitude of an induced voltage caused by a temperature difference across the material.
The SI unit is V/K, but these values are typically very small and are instead given in uV/K for convenience.

**Thomson Effect**

The Thomson Effect is related to the Seebeck Effect and describes how the Seebeck Coefficient of a material changes with temperature.

The Thomson Coefficient is related to the change in Seebeck Coefficient by the Kelvin Relation, which is u = T * dS/dT, where u is the Thomson Coefficient, T is absolute temperature, and dS/dT is the change in Seebeck Coefficient with respect to temperature.

**Thermoelectric Coolers (TECs)**

A TEC, also referred to as a Peltier module, is a solid-state heat pump consisting of multiple thermocouple junctions that uses the Peltier Effect to transfer heat from the "cold side" to the "hot side".
These devices can be run bidirectionally, allowing for both heating and cooling of a device to ensure a stable operating temperature.
A typical module can provide a maximum temperature difference of 50-75 degrees C, but multiple stages can be stacked on top of each other to extend this further, to as much as 150 degrees C.
In practice, only single-stage or 2-stage devices are typically used, but 3 and 4-stage are available and can be found integrated in certain photodetectors (e.g. HgCdTe) to improve their stability and noise performance.
The cooling process is very inefficient, utilizing low voltages and high currents, with a typical operating efficiency of 25-50% and a significant amount of energy dissipated as waste heat internally rather than contributing to the useful heat pump effect.
Stacking devices to reach lower temperatures exacerbates this inefficiency, as each stage has got to transfer both the emitted heat from the connected device and also its own internally generated heat.