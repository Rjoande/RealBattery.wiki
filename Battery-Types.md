# Available Battery Types

This table lists the battery chemistries currently included in _RealBattery_. Each type represents a distinct technological profile, with unique characteristics such as energy density, power output, efficiency, cost, and mass. Note that battery stats do not match real-world performance, as they have been nerfed to better align with KSP gameplay (in the best case, their stats are at the bottom-end of the real-world counterparts). 

The table shows what you may expect on a _Z-100_ battery pack. Anyway, note that not all battery types are available in every part: each has been carefully assigned based on realism, gameplay balance, and the part’s role and tech level.

|Type|Tech Node (Stock/CTT)|Power (EC/s)|Energy (SC)|Cycles|Notes|
|---|---|---:|---:|---:|---|
|Thermal|-|18.00|3.00|_primary_|Niche technology, mainly used as power supply for missile guidance, and probably also for Venera descent probes.|
|Lead-acid|Start|0.12|0.60|75|The old-fashoned car battery, and the first rechargeable battery ever invented. Default on most battery parts and some cockpits.|
|Nickel-Cadmium|Basic Science|0.75|1.50|500|Versatile & low-cost, was the industrial counterpart of the well-known consumer NiMH batteries. Aerospace standard in '70-90s.|
|Nickel-Zinc|-|1.89|2.70|800|Currently available as _B9PartSwitch_'s default `Battery` subtype and on _Universal Storage 2_ parts only.|
|Silver-oxide|-|4.50|4.50|_primary_|Old but powerful chemistry, used from Mercury up to Apollo missions. Default on most probe and avionic cores.|
|Silver-Zinc|Basic Science / Electrics|6.75|4.50|50|Military-grade, rechargeable version of the Nickel-oxide. Expensive, but high density.|
|Nickel-Hydrogen|-|0.18|0.60|20,000|The longest living battery so far. Historically used on Space Shuttle, ISS and Hubble Space Telescope.|
|KERBA|Electrics / Advanced Electrics|3.00|3.00|4,500|Reliable battery used for public transport, special EEVs and grid storage. Inspired from the [ZEBRA battery](https://en.wikipedia.org/wiki/ZEBRA_battery).|
|Lithium-ion|Advanced Electrics / High-Power Electrics|6.00|6.00|1,000|Widespread chemistry from EEVs to industrial storage. Aerospace standard since 2000s.|
|Lithium-polymer|Advanced Electrics / Specialized Electrics|18.00|6.00|800|Evolution of Li-ion batteries, standard for consumer hand-held devices. Also found on Orion's European Service Module.|
|Graphene|High-Power Electrics / Experimental Electrics|67.50|13.50|2,500|Emerging chemistry, in real-life you would find it inside Lithium cells to improve performance.|
|Vanadium Redox Flow|Specialized Electrics / High Tech Electrical Systems|1.80|0.90|30,000|Experimental liquid battery with virtually unlimited cycle life and negligible self-discharge. Low C-rate makes it suited for long-duration stationary storage.|
|Solid State|Specialized Electrics / High Power Electrical Systems|18.00|9.00|10,000|Proposed chemistry, it is expected to withstand thousands of cycles and be more resistant to heat.|
|Liquid Metal (Mg\|\|Sb)|Experimental Electrics / Experimental Electrical Systems|12.00|7.50|30,000|Emerging molten-metal technology for large grid storage, operating at ~700 K. Must be kept at temperature to function.|
|SMES|Experimental Electrics / Exotic Electrical Systems|900.00|0.30|∞|Superconducting magnetic storage. This proposed technology should deliver extreme instantaneous power with no cycle wear, but requires active cryogenic cooling.|
|Hafnium-178m2|Nuclear Propulsion / Experimental Nuclear Power|22.50|150.00|_primary_|Speculative technology for induced nuclear decay, halfway between an RTG and a nuclear reactor. Inspired from the [Hafnium controversy](https://en.m.wikipedia.org/wiki/Hafnium_controversy).|
|Holmium-166m|Nuclear Propulsion / Exotic Nuclear Power|1.50|60.00|_primary_|Interstellar-grade isotopic cells with a half-life of ~1,200 years. Capacity and power decays very slowly over time.|

> See also the [Comparison Graphs](https://github.com/Rjoande/RealBattery/wiki/Comparison-Graphs) for a quick overview.

# Gameplay Notes

- Each part containing EC (except fuel cells and nuclear reactors) now includes a `RealBattery` module, allowing it to use more realistic power behavior.
- _RealBattery Recharged_ uses **volume** to determine how much of each battery type can fit in a part. As a result, less dense chemistries may seem to underperform, even if their mass-based stats look good.
Always refer to the **B9PartSwitch tooltip** in the editor: it shows the exact performance of each battery subtype as configured in that specific part, including energy capacity, power limits, and efficiency.
- Battery types are tied to **tech upgrades** in _Career_ and _Science_ mode. You must unlock them by purchasing the upgrade from the **R&D facility** after researching the relevant tech node.
- Once unlocked, battery types appear as **subtypes** using **B9PartSwitch**.
- _B9PartSwitch_ will automatically select **the most advanced battery type available**, but you can manually select older types to suit mission-specific needs (e.g., longer duration vs. higher discharge rate).