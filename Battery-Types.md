# Available Battery Types

This table lists the battery chemistries currently included in RealBattery. Each type represents a distinct technological profile, with unique characteristics such as energy density, power output, efficiency, cost, and mass. Note that battery stats do not match real-world performance, as they have been nerfed to better align with KSP gameplay.

Not all battery types are available in every part: each has been carefully assigned based on realism, gameplay balance, and the part’s role and tech level.

|Type|Unlock Tech Node|Power Density (EC/t or W/kg)|Energy Density (SCe/t or Wh/kg)|Charge Efficiency|Notes
|---|---|---:|---:|---|---|
|Lead-acid|Start|50|10|55–70%|Default on battery parts and some cockpit.|
|Silver-oxide|Electrics|300|30|_non rechargeable_|Default on most probe and avionic cores.|
|Silver-Zinc|Electrics|300|30|60–85%|Expensive, but high density.|
|Nickel-Zinc|_none_|1000|30|50–98%|Currently available as B9's default `Battery` subtype and on US2 parts only.|
|Nickel-Cadmium|Advanced Electrics|50|10|65-80%|Versatile & low-cost. Aerospace standard in '70-90s.|
|Nickel-Hydrogen|Advanced Electrics|75|20|80–85%|Historically used on Space Shuttle, ISS and Hubble Space Telescope.|
|Lithium-ion|Specialized Electrics|200|50|80–90%|Aerospace standard since 2000s.|
|Lithium-polymer|High-Power Electrics|1000|50|90–95%|Evolution of Li-ion batteries, used on Orion service module.|
|Graphene|Experimental Electrics[1]|800|300|90–97%|Emerging chemistry.|
|Solid State|Experimental Electrics[2]|750|150|90–95%|Proposed chemistry.|
|Thermal[3]|Start|3000|15|_non rechargeable_|Niche technology, likely it was used on Venera missions.|

> [1]: Moved to **High Tech Electrical Systems** if _Community Tech Tree_ is installed. <br/>
[2]: Moved to **High Power Electrical Systems** if _Community Tech Tree_ is installed.<br/>
[3]: In real life, **Thermal Batteries** are non-rechargeable power sources that remain inert until activated by heat, usually via a built-in pyrotechnic igniter. Once triggered, the solid electrolyte melts and the battery delivers high power for a short time (much like a SRB). This feature _could_ be added in the future, **_maybe_**.

# Gameplay Notes

- Each part containing EC (except fuel cells) now includes a **RealBattery** module, allowing it to use more realistic power behavior.
- Battery types are tied to **tech upgrades** in Career and Science mode. You must unlock them by purchasing the upgrade from the **R&D facility** after researching the relevant tech node.
- Once unlocked, battery types appear as **subtypes** using **B9PartSwitch**.
- B9PartSwitch will automatically select the **most advanced battery type available**, but you can manually select older types to suit mission-specific needs (e.g., longer duration vs. higher discharge rate).

> **Important:** Due to a technical limitation, battery performance stats **do not update** in the part info panel when changing subtype in the editor. To apply the changes correctly, you must **clone the part** (`Alt+click`) and place it again. Saving and reloading the craft in the VAB/SPH also works. See the [FAQs](https://github.com/Rjoande/RealBattery/wiki/Troubleshooting-&-FAQ#battery-stats-dont-update-when-switching-types-in-the-vabsph-whats-going-on) for more.