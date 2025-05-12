# Available Battery Types

This table lists the battery chemistries currently included in RealBattery. Each type represents a distinct technological profile, with unique characteristics such as energy density, power output, efficiency, cost, and mass.

Not all battery types are available in every part: each has been carefully assigned based on realism, gameplay balance, and the part’s role and tech level.

|Type|Unlock Tech Node|Energy Density|Power Density|Charge Efficiency|Notes
|---|---|---|---|---|---|
|Lead-acid|Start|200 kWh/t|30 kW/t|55–70%|Default on battery parts and some cockpit|
|Silver-oxide|n/a|1000 kWh/t|120 kW/t|_non rechargeable_|Default on most probe and avionic cores|
|Silver-Zinc|n/a|1000 kWh/t|120 kW/t|60–85%|Expensive, but high density|
|Nickel-Cadmium|n/a|150 kWh/t|30 kW/t|65-80%|Versatile, low-cost. Aerospace standard in '80-90s|
|Nickel-Hydrogen|n/a|220 kWh/t|75 kW/t|80–85%|Historically used on Space Shuttle and Hubble|
|Lithium-ion|n/a|600 kWh/t|200 kW/t|80–90%|Aerospace standard since 2000s|
|Lithium-polymer|n/a|4000 kWh/t|200 kW/t|90–95%|Evolution of Li-ion batteries, used on Orion service module|
|Graphene|n/a|2400 kWh/t|1000 kW/t|90–97%|Emerging chemistry|
|Solid State|n/a|2000 kWh/t|500 kW/t|90–95%|Proposed technology|
|Thermal|n/a|10000 kWh/t|50 kW/t|_non rechargeable_|Niche technology, likely it was used on Venera missions|


# Gameplay Notes:

Each part containing EC (except fuel cells) now includes a **RealBattery** module, allowing it to use more realistic power behavior.

Battery types are tied to **tech upgrades** in Career and Science mode. You must unlock them by purchasing the upgrade from the **R&D facility** after researching the relevant tech node.

Once unlocked, battery types appear as **subtypes** using **B9PartSwitch**.

B9PartSwitch will automatically select the **most advanced battery type available**, but you can manually select older types to suit mission-specific needs (e.g., longer duration vs. higher discharge rate).

**Important:** Due to a technical limitation, battery performance stats **do not update** in the part info panel when changing subtype in the editor. To apply the changes correctly, you must **clone the part** (`Alt+click`) and place it again.