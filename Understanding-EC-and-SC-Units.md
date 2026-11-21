_Kerbal Space Program_'s stock system uses "Electric Charge" (EC) as a catch-all unit for electrical power and energy. This abstraction works fine for most casual play, but it poses a challenge for realism-focused mods. Real-world systems make clear distinctions between energy (like Joules or Watt-hours), power (Watts), and electrical current (Ampere), each with distinct gameplay implications.

_RealBattery Recharged_ introduces a more nuanced electrical system, and with that comes a bit of extra thought on how to name and represent these values in a way that's both immersive and intuitive.

## The Problem with Stock EC

In stock KSP, EC is unitless and functions interchangeably for both:

* **Energy** (how much electricity you have stored), and
* **Power** (how much electricity you're producing or consuming per second).

This makes balancing tricky and obscures important differences – like whether your power system can handle high instantaneous loads (e.g., electric engines or antenna bursts), or just has a large energy reserve.

> By default, all articles in Wiki and documentation use the stock `ElectricCharge` and `StoredCharge` units for clarity.

## The RealBattery Approach

To better reflect these distinctions, _RealBattery_ includes two optional localization patches that rename Electric Charge and Stored Charge units. Both are opt-in and located in the `Extras/` folder of the installation.

|Scheme|Electric Charge reads as|Stored Charge reads as|
|---|---|---|
|Stock style (default)|Electric Charge, a generic unit (1 EC = 1 kJ)|Stored Charge, the capacity reservoir (1 SC = 3600 kJ = 1 kWh)|
|EC-to-Current|Electric Current, an abstracted amperage|Stored Charge (unchanged)|
|EC-to-kW|Electric Current (kW), power|Stored Charge (kWh), stored energy|

### Stock style (default)

No patch applied. This keeps compatibility with the stock UI and behavior, and suits casual play and most other mods.

### EC-to-Current

Renames only the stock `ElectricCharge` resource label. A lightweight change that hints at the current-delivery nature of the EC buffer without touching any other UI strings or mod compatibility.

### EC-to-kW

A more comprehensive patch that relabels EC and SC throughout _RealBattery_'s own UI strings, and also covers _Near Future Electrical_, _SystemHeat_, and _DynamicBatteryStorage_ where applicable. Best for players who want a traditional engineering-style system, particularly useful when thermal management is involved (radiators, heat flow), since kW aligns naturally with heat units.

> ⚠️ This patch touches several third-party localization keys. If you use mods not covered by the patch, some EC labels may remain unchanged.

## Gameplay Balance Considerations

Each naming scheme is cosmetic: no gameplay mechanics change. But your choice affects how you interpret part stats: high output with low capacity is made for bursts (capacitors, thermal batteries), while high capacity with low output suits slow and steady use (fuel cells, older battery tech). Matching the names to the function helps clarify these roles in-game, especially when debugging power networks or designing mission-critical systems.

## Final Thoughts

We've aimed to strike a balance between realism and clarity, without overcomplicating gameplay. The naming schemes are meant to support your preferred playstyle – whether that's engineering precision or Kerbal chaos.

You can switch between them or even customize the terms in the localization file. After all, it's _your_ Space Program!