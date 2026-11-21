This table lists the battery chemistries currently included in _RealBattery_. Each type represents a distinct technological profile, with unique characteristics such as energy density, power output, efficiency, cost, and mass. Note that battery stats do not match real-world performance, as they have been nerfed to better align with KSP gameplay (in the best case, their stats are at the bottom-end of the real-world counterparts). 

The table shows what you may expect on a _Z-100_ battery pack. Anyway, note that not all battery types are available in every part: each has been carefully assigned based on realism, gameplay balance, and the part’s role and tech level.

## Chemistries at a glance

|Type|Tech Node (Stock/CTT)|C-rate|Self-discharge (%/day)|Cycles|Notes|
|---|---|---:|---:|---:|---|
|Thermal|-|6|—|_primary_|Niche technology, mainly used as power supply for missile guidance, and probably also for Venera descent probes.|
|Lead-acid|Start|0.2|4.5%|75|The old-fashioned car battery, and the first rechargeable battery ever invented. Default on most battery parts and some cockpits.|
|Nickel-Cadmium|Basic Science|0.5|3%|500|Versatile & low-cost, was the industrial counterpart of the well-known consumer NiMH batteries. Aerospace standard in '70-'90s.|
|Nickel-Zinc|-|0.7|4%|800|Available as _B9PartSwitch_'s default `Battery` subtype and on _Universal Storage 2_ parts only.|
|Silver-oxide|-|1|2.5%|_primary_|Old but powerful chemistry, used from Mercury up to Apollo missions. Default on most probe and avionic cores.|
|Silver-Zinc|Basic Science / Electrics|1.5|2.5%|50|Military-grade, rechargeable version of the Silver-oxide. Expensive, but high density.|
|Nickel-Hydrogen|-|0.3|15%|20,000|The longest living battery so far. Historically used on Space Shuttle, ISS and Hubble Space Telescope.|
|KERBA|Electrics / Advanced Electrics|1|—|4,500|Reliable battery used for public transport, special EEVs and grid storage. Inspired from the [ZEBRA battery](https://en.wikipedia.org/wiki/ZEBRA_battery).|
|Lithium-ion|Advanced Electrics / High-Power Electrics|1|1%|1,000|Widespread chemistry from EEVs to industrial storage. Aerospace standard since 2000s.|
|Lithium-polymer|Advanced Electrics / Specialized Electrics|3|1.5%|600|Evolution of Li-ion batteries, standard for consumer hand-held devices. Also found on Orion's European Service Module.|
|Graphene|High-Power Electrics / Experimental Electrics|5|0.2%|2,500|Emerging chemistry, in real-life you would find it inside Lithium cells to improve performance.|
|Vanadium Redox Flow|Specialized Electrics / High Tech Electrical Systems|0.1|~0%|40,000|Experimental liquid battery with virtually unlimited cycle life and negligible self-discharge. Low C-rate makes it suited for long-duration stationary storage.|
|Solid State|Specialized Electrics / High Power Electrical Systems|2|0.3%|10,000|Proposed chemistry, it is expected to withstand thousands of cycles and be more resistant to heat.|
|Liquid Metal (Mg\|\|Sb)|Experimental Electrics / Experimental Electrical Systems|1|—|30,000|Emerging molten-metal technology for large grid storage, operating at 700°C. Must be kept at temperature to function.|
|SMES|Experimental Electrics / Exotic Electrical Systems|30|—|∞|Superconducting magnetic storage. Delivers extreme instantaneous power with no cycle wear, but requires active cryogenic cooling. Shutting down drains stored charge; restart requires external recharging.|
|Quantum Energy Teleportation (QET)|Experimental Electrics / Microwave Power Transmission|10|0%|2,000|Speculative high-power cells that need active cryogenic cooling. Linking several QET cells on the same vessel raises each cell's effective C-rate, up to about three times the single-cell value. Cannot be EVA-serviced.|
|Hafnium-178m2|Nuclear Propulsion / Experimental Nuclear Power|0.15|_decays output_|_primary_|Speculative technology for induced nuclear decay, halfway between an RTG and a nuclear reactor. Inspired from the [Hafnium controversy](https://en.m.wikipedia.org/wiki/Hafnium_controversy).|
|Holmium-166m|Nuclear Propulsion / Exotic Nuclear Power|0.05|_decays output_|_primary_|Interstellar-grade isotopic cells with a half-life of ~1,200 years. Capacity and power decays very slowly over time.|

> See also the [Comparison Graphs](Comparison-Graphs) for a quick overview.

<p align="right"><a href="#top">↑ Back to top</a></p>

## Special batteries
These chemistries follow rules of their own. How batteries are unlocked and chosen in the editor is explained in the [Gameplay Guide](Gameplay-Guide#batteries-in-the-editor).

### Thermal
Thermal batteries are found only in certain avionics parts or probe cores. By default, they are inactive in the editor and at launch, and it's best to link their activation to a staging event. Once turned on, they cannot be switched off and will provide a constant discharge until depleted (they work somewhat like SRBs). Just like their real-world counterparts, they're designed to power launch vehicles or reentry probes that need a lot of energy for a short time. They generate significant heat, but are immune to runaway.

> 💡 For longer operations, you can use multiple thermal batteries with staggered activation.

### K.E.R.B.A.
These batteries, slightly less powerful than lithium ones, have the unique advantage of never losing charge while idle and being completely immune to thermal runaway. However, when activated, they require a short warm-up period before becoming operational and must then be kept at temperature. To heat up and stay active, KERBA batteries consume an amount of EC equal to 5% of their Discharge Rate. If the core (or _SystemHeat_ loop) temperature rises above 600 K, they no longer need EC to stay warm. If the temperature drops below 500 K and no EC is available, the battery will begin a shutdown sequence. When turned off manually, it stops requiring EC or heat, but you must wait for the shutdown process to complete before turning it back on.

### Liquid Metal (Mg||Sb)
Molten-metal batteries operating at ~700–1000 K. Like KERBA batteries, they require EC upkeep to reach and maintain operating temperature. Above 1000 K they are self-sustaining; below 900 K they need full upkeep. They offer excellent cycle life (30,000) and high efficiency, but cannot be EVA-serviced and will freeze solid if they lose thermal support.

> 💡 Because they can use heat alone to stay active, KERBA and Liquid Metal batteries work especially well when connected to systems that produce a lot of heat, such as ISRU units or nuclear reactors.

### V.R.F.B. (Vanadium Redox Flow Battery)

Late-game stationary storage using liquid vanadium electrolyte tanks. Extremely low C-rate (0.1C) but essentially unlimited cycle life (40,000 cycles) and near-zero self-discharge. Immune to runaway. Ideal for large stations and long-duration vessels where the battery itself should never be the thing that wears out. Linking multiple VRFB cells on the same vessel raises each cell's effective C-rate (up to roughly triple the single-cell value), with diminishing returns past a handful of cells (no benefit to bolting on dozens).

### SMES (Superconducting Magnetic Energy Storage)

The opposite of KERBA/Liquid Metal: SMES must be kept cryogenic temperature to operate. It delivers extreme near-instantaneous power (30C) with zero cycle wear, but stores very little energy.
Unlike other batteries, SMES has a distinct startup and shutdown sequence that reflects real superconductor physics. **Shutting down an SMES drains its stored charge to zero** as the cryocooler winds down; restarting requires recharging from an external source before the battery can deliver power again. Both warmup and shutdown take longer on larger batteries.
If overheated above the operating threshold, usable capacity is temporarily reduced proportionally to temperature; it is fully restored once cooled. A one-time inbox alert is generated when the thermal cap engages. SMES cannot be EVA-serviced.

> ⚙️ With SystemHeat installed, SMES (and other cryo batteries) can optionally model their cryocooler as a fixed waste heat source instead of an EC drain, consistent with CryoTanks' thermal model. This can be enabled in the _Difficulty Settings_.

### Q.E.T. (Quantum Energy Teleportation)

Experimental high-power cells requiring active cryogenic cooling to maintain quantum coherence. Very high instantaneous C-rate (10C) and zero self-discharge, at the cost of a short cycle life (2,000 cycles) and no EVA servicing whatsoever. Like VRFB, linking multiple QET cells boosts each cell's effective C-rate towards a shared cap rather than compounding without limit.

### Hafnium
Hafnium batteries (Hf-178m2) are expensive, high-end cells which store an extraordinary amount of energy in a very small mass, making them ideal for compact, high-demand systems or long-duration missions where recharging isn't possible. They slowly release this energy through controlled nuclear isomer decay, providing consistent power output for months or even years. However, they are non-rechargeable and cannot be replaced during EVA: once depleted, the cell becomes inert. Hafnium cells also carry a low but non-zero risk of a spontaneous **R.I.P.** (_Radiation-Induced Pulse_) event, causing a self-runaway that rapidly releases all remaining energy as heat.

### Holmium
Holmium cells (Ho-166m) are the interstellar-grade evolution of Hafnium technology. They share the same R.I.P. risk and non-rechargeable nature, but with a vastly longer half-life (~1,200 years vs ~31 years for Hafnium), making them ideal for missions spanning centuries. Like Hafnium, their capacity decays over time through radioactive decay of the `BatteryLife` parameter, but at a much slower rate (~84% remaining after 300 years). They cannot be EVA-serviced.

> ⚙️ Risk of self-runaway can be adjusted in the _Difficulty Settings_. Set it to 0 to disable this feature.

<p align="right"><a href="#top">↑ Back to top</a></p>
