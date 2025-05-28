_RealBattery_ introduces a new way of thinking about electric systems in KSP. Instead of a single pool of Electric Charge (EC), vessels now manage both **stored energy** and **power delivery**. This section explains how to design and operate spacecraft under this new system.

# Battery Behavior
Every part that stores Electric Charge (except fuel cells and nuclear reactors) now includes a **RealBattery module**. Each module handles two internal resources:

* **`ElectricCharge` (EC):** the power currently available to the vessel, measured in kW
* **`StoredCharge` (SC):** the energy stored in the battery, measured in kWh (1 SC = 3600 EC)

Batteries no longer act as bottomless EC tanks. Instead, they charge and discharge over time based on their individual capabilities.
>Note: These units are used for conceptual clarity only; the in-game units remain unchanged unless using [optional localization patches](https://github.com/Rjoande/RealBattery/wiki/Understanding-EC-and-SC-Units).

## C-rate
In _RealBattery_, **C-rate** defines the maximum continuous output a battery can provide, measured in EC per second (EC/s). While the ElectricCharge buffer allows for short bursts of high power (like engine ignition or reaction wheel spikes), the C-rate limits how fast the battery can sustain energy output over time.

For example, a C-rate of **1C** means the battery can discharge its full capacity in one hour, while **2C** means in 30 minutes. In gameplay terms, higher C-rated batteries can support more demanding systems (like ion engines) for somehow longer durations (provided enough Stored Charge is available).

The actual discharge and charge rates (in EC/s) are shown in the editor PAW.

## Battery Parameters (VAB Tooltip)
In the VAB, right-clicking over a part will show:

* **Battery Type** – current selected chemistry for the battery
* **Discharge Rate** – maximum amount of EC/s delivered while discharging
* **Charge Rate** – average rate of incoming EC/s during recharge

These values vary by battery type and tech level.

## Power Flow (in flight)
Each battery tracks its current status:

* **Idle** – not charging or discharging
* **Discharging** – releasing power to maintain vessel EC
* **Recharging** – absorbing excess power to replenish SC

## Discharge Logic
When any system (reaction wheels, lights, antennas, etc.) draws EC:

1. EC is consumed from the vessel’s available pool.
1. If **total EC falls below 90%** of its buffer, all batteries begin **discharging proportionally**, based on their individual discharge rates.
1. If power demand **exceeds** total discharge capacity, EC drops progressively toward zero — potentially disabling critical systems.

> **Design tip:** To survive short bursts of high demand, use multiple high-power batteries to act as buffers.

## Recharge Logic
When power generation (solar, RTG, etc.) exceeds consumption:

1. EC level rises toward its maximum.
1. Once EC passes **95%**, batteries start **recharging**, drawing excess energy into SC.
1. Recharge follows a curve based on battery specs and current charge level — it's not instantaneous, and actually can take hours to fully recharge a battery!

# Designing Efficient Vessels

With RealBattery, managing your vessel's energy involves more than simply carrying enough stored charge (SC). You must also ensure your batteries can deliver sufficient power per second (EC) to meet system demands. Different chemistries offer varied trade-offs in energy density, discharge rate, mass, and cost—making battery selection a key design decision.

Mass is especially critical: while more advanced batteries are generally more energy-efficient, they tend to be denser and heavier. This can negatively affect your vessel's Delta-V. In some scenarios, opting for lighter, less efficient batteries may be preferable, especially if you plan mission activities carefully. For instance, scheduling operations like science transmission and ISRU use at different times can significantly reduce peak power demand, just as in real-world space missions.

**[System Monitor](https://github.com/post-kerbin-mining-corporation/DynamicBatteryStorage/releases)** is a valuable tool for assessing your ship’s energy balance. It treats batteries as EC producers (alongside panels, fuel cells, etc.), helping you estimate whether your vessel can sustain its systems. However, it doesn’t track how long stored energy will last. To estimate that, see the simple formula provided below.

`Total SC ÷ Total EC = Minimum endurance in **hours**`

This gives a rough idea of how long your vessel can run under sustained full power.

> ⚠️ Warning: The current version of RealBattery does **not** simulate battery behavior in the background (i.e., on unloaded vessels). Leaving the scene while a battery is charging or discharging may result in a constant EC draw or production, respectively, **without any change** in SC levels. This behavior may be particularly evident when **System Monitor** is installed.
This is a known issue and is planned to be addressed in future updates.