_RealBattery_ introduces a new way of thinking about electric systems in KSP. Instead of a single pool of Electric Charge (EC), vessels now manage both **stored energy** and **power delivery**. This section explains how to design and operate spacecraft under this new system.

# Battery Behavior
Every part that stores Electric Charge (except fuel cells) now includes a **RealBattery module**. Each module handles two internal resources:

* **StoredCharge (SC):** the energy stored in the battery, measured in kWh
* **ElectricCharge (EC):** the power currently available to the vessel, measured in kW

Batteries no longer act as bottomless EC tanks. Instead, they charge and discharge over time based on their individual capabilities.

## Battery Parameters (VAB Tooltip)
In the VAB, right-clicking over a part will show:

* **Energy Density** – how much SC (kWh) is stored per unit of mass
* **Power Density** – how much EC (kW) the battery can provide per unit of mass
* **Discharge Efficiency** – percentage of stored energy successfully delivered
* **Charge Efficiency** – percentage of incoming power stored without losses

These values vary by battery type and tech level.

# Power Flow: In Flight
Each battery tracks its current status:

* **Idle** – not charging or discharging
* **Discharging** – releasing power to maintain vessel EC
* **Recharging** – absorbing excess power to replenish SC

## Discharge Logic
When any system (reaction wheels, lights, antennas, etc.) draws EC:

1. EC is consumed from the vessel’s available pool.
1. If **total EC falls below 90%** of its buffer, all batteries begin **discharging proportionally**, based on their individual discharge rates.
1. If power demand **exceeds** total discharge capacity, EC drops progressively toward zero—potentially disabling critical systems.

> **Design tip:** To survive short bursts of high demand, use multiple high-power batteries to act as buffers.

## Recharge Logic
When power generation (solar, RTG, etc.) exceeds consumption:

1. EC level rises toward its maximum.
1. Once EC passes **95%**, batteries start **recharging**, drawing excess energy into SC.
1. Recharge follows a curve based on battery specs and current charge level—it's not instantaneous.

# Designing Efficient Vessels
In the VAB:

Use **System Monitor** (from Nertea, available [here](https://github.com/post-kerbin-mining-corporation/DynamicBatteryStorage/releases)) to view estimated power output from batteries.
Currently, this tool doesn't predict energy **duration**.

To estimate minimum runtime at full load:

`Total SC (kWh) ÷ Total EC output (kW) = Minimum endurance in hours`

This gives a rough idea of how long your vessel can run under sustained full power.

Building a ship is no longer just about packing enough EC—now you must also ensure you can deliver enough power per second. This adds a rewarding layer of planning, encouraging smarter battery choice, part balancing, and mission profiling.