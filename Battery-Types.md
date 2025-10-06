# Available Battery Types

This table lists the battery chemistries currently included in RealBattery. Each type represents a distinct technological profile, with unique characteristics such as energy density, power output, efficiency, cost, and mass. Note that battery stats do not match real-world performance, as they have been nerfed to better align with KSP gameplay (in the best case, their stats are at the bottom-end of the real-world counterparts). 

The table shows what you may expect on a _Z-100_ battery pack. Anyway, note that not all battery types are available in every part: each has been carefully assigned based on realism, gameplay balance, and the part’s role and tech level.

|Type|Tech Node (stock/CTT)|Power (EC/s)|Energy (SC)|Full Cycles|Notes|
|---|---|---:|---:|---:|---|
|Thermal|-|18.00|3.00|_non rech._|Niche technology, mainly used as power supply for missile guidance, and probably also for Venera descent probes.|
|Lead-acid|Start|0.12|0.60|75|Default on most battery parts and some cockpit.|
|Nickel-Cadmium|Electrics|0.75|1.50|500|Versatile & low-cost. Aerospace standard in '70-90s.|
|Nickel-Zinc|-|1.89|2.70|800|Currently available as B9's default `Battery` subtype and on _Universal Storage 2_ parts only.|
|Silver-oxide|-|4.50|4.50|_non rech._|Default on most probe and avionic cores.|
|Silver-Zinc|Advanced Electrics|6.75|4.50|50|Expensive, but high density.|
|Nickel-Hydrogen|-|0.18|0.60|20,000|Historically used on Space Shuttle, ISS and Hubble Space Telescope.|
|KERBA|High-Power Electrics|3.00|3.00|4,500|Reliable battery used for public transport, EEVs and grid storage. Inspired from the [ZEBRA battery](https://en.wikipedia.org/wiki/ZEBRA_battery).|
|Lithium-ion|High-Power Electrics / Specialized Electrics|6.00|6.00|1,000|Aerospace standard since 2000s.|
|Lithium-polymer|Specialized Electrics / High Tech Electrical Systems|18.00|6.00|800|Evolution of Li-ion batteries, used on Orion service module.|
|Graphene|Experimental Electrics / High Power Electrical Systems|67.50|13.50|2,500|Emerging chemistry.|
|Solid State|Experimental Electrics / Experimental Electrical Systems|18.00|9.00|10,000|Proposed chemistry.|
|Hafnium-178m2|Experimental Electrics / Exotic Electrical Systems|24.00|120.00|_non rech._|Speculative technology. Inspired from the [Hafnium controversy](https://en.m.wikipedia.org/wiki/Hafnium_controversy).|

> See also the [Comparison Graphs](https://github.com/Rjoande/RealBattery/wiki/Battery-Comparison-Graphs) for a quick overview.

# Gameplay Notes

- Each part containing EC (except fuel cells and nuclear reactors) now includes a `RealBattery` module, allowing it to use more realistic power behavior.
- _RealBattery Recharged_ uses **volume** to determine how much of each battery type can fit in a part. As a result, less dense chemistries may seem to underperform, even if their mass-based stats look good.
Always refer to the **B9PartSwitch tooltip** in the editor: it shows the exact performance of each battery subtype as configured in that specific part, including energy capacity, power limits, and efficiency.
- Battery types are tied to **tech upgrades** in _Career_ and _Science_ mode. You must unlock them by purchasing the upgrade from the **R&D facility** after researching the relevant tech node.
- Once unlocked, battery types appear as **subtypes** using **B9PartSwitch**.
- _B9PartSwitch_ will automatically select **the most advanced battery type available**, but you can manually select older types to suit mission-specific needs (e.g., longer duration vs. higher discharge rate).

> **Important:** Due to a technical limitation, battery performance stats **do not update** in the part info panel when changing subtype in the editor. To apply the changes correctly, you must **clone the part** (`Alt+click`) and place it again. Saving and reloading the craft in the VAB/SPH also works. See the [FAQs](https://github.com/Rjoande/RealBattery/wiki/Troubleshooting-&-FAQ#battery-stats-dont-update-when-switching-types-in-the-vabsph-whats-going-on) for more.