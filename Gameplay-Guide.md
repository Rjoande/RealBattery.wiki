This page explains how _RealBattery Recharged_ changes the way electricity works in Kerbal Space Program. It covers the main gameplay mechanics: how batteries store and release energy, how heat, efficiency, and wear affect performance, and what makes each battery type unique. Whether you’re managing a probe on the dark side of the Mun or a base on Duna, understanding these systems will help you plan reliable and efficient power setups for every mission.

## Electric Charge & Stored Charge
Each battery stores two resources: `Electric Charge` (EC) and `Stored Charge` (SC), and their amount depends on the battery's chemistry and size. Electric Charge now acts as an _electrical power buffer_: it's the energy pool that ship systems (like lights or converters) draw from or refill (such as generators or solar panels). You can think of EC as the ship's available _power output_ or _operating voltage_. Stored Charge, on the other hand, represents the actual stored energy, which can’t be accessed directly by other parts and must be converted into EC. Batteries will try to keep the vessel’s total EC buffer above 90% by drawing from their SC reserves at a rate of 1 SC = 3600 EC. When the EC buffer rises above 95%, they'll instead recharge themselves by converting EC back into SC.

> 🔭 For a more detailed explanation of what EC and SC represent in real-world terms, see the [dedicated section](Understanding-EC-and-SC-Units).

## Discharge Rate & C-rate
The maximum speed at which batteries convert SC into EC (and vice versa) depends on their chemistry and size: larger batteries can convert energy faster. This rate is called the `Discharge Rate`, measured in `EC/s`, and represents the battery's power output. The maximum and minimum Discharge Rate are shown in the PAW while in the editor (VAB/SPH). This value is based on the `C-rate`, which measures how many full charges a battery can deliver in one hour at its rated power (see the detailed explanation on [Wikipedia](https://en.wikipedia.org/wiki/Battery_charger#C-rate)). In short, _1C_ means the battery can fully discharge in 1 hour, _0.5C_ in 2 hours, _2C_ in 30 minutes, etc. Although it's not directly displayed in-game, the C-rate is useful to compare different battery chemistries. As a general rule, with the same SC capacity, a higher C-rate means more power. However, if the vessel's total EC/s demand is lower than the combined Discharge Rate of its batteries, they'll automatically adjust their output to match the actual load. If the demand exceeds the total Discharge Rate, the EC buffer will gradually drain until it's empty.

> 💡 Recharge speed is generally lower than discharge speed and varies depending on the battery chemistry and its current charge level (State of Charge or `SoC`).<br />
⚙️ With [DynamicBatteryStorage](https://github.com/post-kerbin-mining-corporation/DynamicBatteryStorage) installed, you can set a _Simulation Mode_ in the editor to simulate charging or discharging and preview your vessel's power balance before launch.<br />
⚠️ When activated, _thermal batteries_ produce a fixed Discharge Rate of _6C_ (meaning they fully discharge in 10 minutes).

### Self Discharge
Every battery slowly loses part of its charge when left unused for a long time. This rate is shown in each subtype's tooltip and depends on the battery's chemistry.

> 💡 _Thermal_ and _KERBA_ batteries are not affected by self-discharge (see [Special batteries](Battery-Types#special-batteries)).<br />
⚙️ The self-discharge feature can be disabled in the _Difficulty Settings_ menu.

## Batteries in the editor
- Each part containing EC (except fuel cells and nuclear reactors) now includes a `RealBattery` module, allowing it to use more realistic power behavior.
- _RealBattery Recharged_ uses **volume** to determine how much of each battery type can fit in a part. As a result, less dense chemistries may seem to underperform, even if their mass-based stats look good. Always refer to the **B9PartSwitch tooltip** in the editor: it shows the exact performance of each battery subtype as configured in that specific part, including energy capacity, power limits, and efficiency.
- Battery types are tied to **tech upgrades** in _Career_ and _Science_ mode. You must unlock them by purchasing the upgrade from the **R&D facility** after researching the relevant tech node.
- Once unlocked, battery types appear as **subtypes** using **B9PartSwitch**.
- Crewed parts and probe cores with a choice of chemistry also offer a **No battery** subtype, which removes Electric Charge and Stored Charge from the part altogether.
- _B9PartSwitch_ will automatically select **the most advanced battery type available**, but you can manually select older types to suit mission-specific needs (e.g., longer duration vs. higher discharge rate).

> 📋 Every chemistry, with its tech node and main figures, is listed in [Battery Types](Battery-Types).

## Battery Health & Life Cycles
Even rechargeable batteries can only be charged and discharged a limited number of times. Each subtype's tooltip shows its total `life cycles`, i.e. the number of full charge+discharge cycles it can sustain while maintaining acceptable performance. Every charge or discharge gradually reduces the battery's health, resulting in lower Discharge Rate, higher heat production, and reduced storage capacity (SC). Performance loss is usually minor while the battery stays within its rated cycle count; by the end of that lifespan, its health will be around 80%. Beyond that point, the battery will still function, but its degradation will accelerate rapidly.

> 🔋 Discharging a battery from 100% to 0% and then recharging it back to 100% counts as **one** cycle.<br />
💡 Primary (non-rechargeable) batteries have only one life cycle.<br />
⚙️ Battery wear can be disabled in the _Difficulty Settings_; if turned off, batteries will always stay at 100% health.

### Thermal losses, Overheat & Runaway
An active battery generates heat while charging or discharging. The amount of heat depends on the current Discharge Rate and the battery's chemistry. The `Thermal Loss` parameter, shown in each subtype's tooltip in the editor, indicates how much heat is produced per EC/s of Discharge Rate: the higher the value, the more heat the battery generates. This heat accumulates inside the part's core or, if [SystemHeat](https://github.com/post-kerbin-mining-corporation/SystemHeat) is installed, it flows into the thermal loop. If the core (or loop) gets too hot, the battery will overheat and wear out faster. Once it exceeds a certain threshold (usually about 100°C above its overheat temperature), it enters thermal runaway, a state where it produces heat on its own until its health is completely depleted. All batteries include a _Protection Circuit Module_ (PCM), which automatically shuts them down when they overheat (in _Career_ and _Science_ modes this must be unlocked in the tech tree). However, external heat sources can still raise battery's temperature past the safety limit, and may even trigger a runaway even while the battery is off.

With _SystemHeat_ installed, batteries also shed part of their own heat without radiators: by radiation everywhere, and by convection in an atmosphere (the faster and denser the airflow, the more). This passive cooling only offsets the heat the battery itself produces, and only once the loop has reached the battery's operating temperature. Small batteries and slow discharges need no radiator at all; large, energy-dense packs under sustained load still do. In flight, an aircraft's batteries are usually cooled by the airflow alone. Cryogenic chemistries (_SMES_ and other cooled types) get no passive cooling.

> ⚙️ Thermal simulation can be disabled in the _Difficulty Settings_. You can also choose whether to use the stock heat system or _SystemHeat_, and whether to enable realistic runaway behavior; if disabled, batteries will simply behave as if they're suffering a very severe overheat.<br />
💡 In the editor, use each battery’s _Simulation Mode_ to preview heat production during charge or discharge (requires [SystemHeat](https://github.com/post-kerbin-mining-corporation/SystemHeat)).<br />
⚠️ _Thermal_, _KERBA_, _VRFB_ and _Liquid Metal_ batteries are immune to runaway (and have a very good tolerance to overheat).

### Engineers & EVA Service

Engineers can greatly extend the operational lifespan of batteries. Having an engineer on board slightly increases each battery's Discharge Rate while reducing wear and heat generation. The bonus scales with the engineer's level, up to +25% at level 5. If no engineers are present, batteries instead suffer a small -5% performance penalty.

While on EVA, engineers can perform two types of service on batteries: **refurbishment** and **chemistry upgrade**. Both require the engineer to be within 2.5 meters of the battery, which must be turned off and cool enough (core or loop temperature below its Overheat threshold). The vessel must also have enough `Spare Parts` available (this resource is included in the [Community Resource Pack](https://github.com/UmbraSpaceIndustries/CommunityResourcePack), which is already a dependency for _RealBattery_). Some chemistries require a minimum engineer star level for both operations: higher-tier batteries demand more experienced engineers.

**Refurbishment** fully restores a battery's health and charge. The SpareParts cost scales with the battery's capacity (SC).

**Chemistry upgrade** allows switching a battery to the next chemistry tier (e.g. NiCd → Li-ion). This also resets battery wear and health. To perform an upgrade, the target chemistry's tech node must have been researched and the corresponding upgrade purchased from the R&D facility. The SpareParts cost depends on the target chemistry and the battery's capacity.

> ⚙️ EVA service can be disabled in the _Difficulty Settings_. It's designed to work seamlessly with [DangIt!](https://github.com/linuxgurugamer/DangIt), which also allows EVA repairs using _Spare Parts_ and provides certain parts (like command modules) with a small internal supply of them.<br />
> ⚠️ Not all chemistries support EVA service. Thermal, isotopic (Hf-178m2 / Ho-166m), SMES and Liquid Metal (Mg||Sb) batteries cannot be refurbished or upgraded.

## Battery monitoring
In flight, the PAW displays several useful details about the selected battery, such as its charge level and health status. In _Career_ and _Science_ modes, most of these readouts must be unlocked through the corresponding upgrades in the tech tree. The `Status` line also shows _overheat!_ while the battery is above its overheat temperature.

### Toggle Batteries
By default, all batteries are connected and ready when you launch. If you want to save a battery for a specific phase of the mission, you can disable it and reconnect it later by clicking the dedicated toggle in the PAW (both in the editor and in flight) or by assigning it to an action group. You can also link a battery's activation to a staging event (in editor only).

> ⚠️ Thermal batteries start deactivated by default. Once turned on, they cannot be switched off again.<br />
💡 Crewed parts and probe cores that offer a choice of chemistry also have a **No battery** variant in the editor: the part then carries no Electric Charge or Stored Charge at all, saving mass and cost. Parts with a single, historically chosen chemistry keep their battery.

### Low-power alarms
When a vessel is not loaded, _RealBattery_ estimates how long its batteries will last. If the **Low-power alarm** option is on, it creates an alarm in the stock Alarm Clock (or in [Kerbal Alarm Clock](https://github.com/TriggerAu/KerbalAlarmClock), if installed and selected) a few minutes before the vessel runs out of power, so you can go back and fix it in time. You can set how early the alarm fires (_Alarm lead time_) and skip alarms for vessels that would run out too soon to matter (_Minimum window_). A short on-screen message also warns you when a vessel is low on power.

> ⚙️ All these options are in the _Difficulty Settings_. The on-screen message can be silenced with **Cosmetic messages**.<br />
> 💡 With [Kerbalism](https://github.com/Kerbalism/Kerbalism) installed, these alarms are switched off: Kerbalism's own low/empty battery warnings take over.

### MFD Extended BMS bay
With [MFD Extended](https://github.com/Rjoande/MFD-Extension) installed, the shared IVA monitor gets a **BMS** (Battery Management System) bay. It has three screens, cycled with the BMS button or the NEXT/PREV softkeys:

- **EPS Summary** (the entry page): a vessel-wide power dashboard with a bidirectional LOAD gauge (draw or charge vs. the batteries' rated capacity), the RESERVE left, an EC LEVEL indicator, the expected time to depletion (EXP TIME), and battery/fault counts.
- **Battery Management**: the vessel's overall charge, net power and time to depletion, plus a per-battery table with chemistry, charge, health, and any fault state (overheating, thermal runaway, disabled, etc.).
- **Fleet Overview**: every RealBattery-equipped vessel in the save at a glance, with charge, net rate and time to empty, marked as live data or as an estimate depending on whether the vessel is loaded. Your own ship is pinned at the top.

> 💡 Long lists scroll with the monitor's UP/DOWN/HOME keys. With [System Monitor (DynamicBatteryStorage)](https://github.com/post-kerbin-mining-corporation/DynamicBatteryStorage) installed, the EPS Summary leaves EC LEVEL to that mod's own ELEC page.

## Special batteries
Some chemistries behave very differently from ordinary cells: thermal, KERBA, liquid metal, VRFB, SMES, QET and the isotopic Hafnium and Holmium cells. Their rules are described with the other chemistries, in [Battery Types](Battery-Types#special-batteries).

---

## Deep Space Missions

In long-duration missions (years to decades), vessels that are not actively loaded are simulated in the background. During this time, batteries may slowly **self-discharge and recharge repeatedly** (float-charge cycles). Over very long periods, this can lead to significant **battery wear**, even if the vessel is otherwise stable. In extreme cases (e.g. interstellar transfers), batteries may arrive at destination **severely degraded or unusable**. This is not a bug, but a natural consequence of how realistic battery behavior is simulated over long timescales.

### Deep Space Protection (Recommended)

Starting from `v2.3.2`, RealBattery includes the **Deep Space Protection** option. When enabled (default in most difficulty settings), the game assumes that onboard systems:

- Disconnect batteries during long coasting phases  
- Avoid unnecessary float-charge cycles  
- Recharge batteries only when needed (e.g. before maneuvers or arrival)

In practice, this means:
- Batteries are preserved during long heliocentric or interstellar trajectories  
- Background wear is greatly reduced  
- Energy systems behave more like a well-managed spacecraft

> ⚠️ This is a **gameplay compromise**: it improves long-term balance at the cost of strict realism.

> 💡 **With Kerbalism installed**, unloaded vessels are simulated by Kerbalism instead of _RealBattery_'s own background simulation. Wear and self-discharge still apply, but **Deep-space protection has no effect**: to preserve batteries on long cruises, disable them manually (see [Hardcore Mode](#3-disable-batteries-during-cruise) below).

### Hardcore Mode (Deep Space Protection OFF)

If you prefer full realism, or play on higher difficulty settings, Deep Space Protection can be disabled. In this case, **battery management becomes a mission-critical design challenge**.

#### 1. Choose the right battery chemistry

Not all batteries are designed for long missions.

- Prefer **late-game technologies** (e.g. *Graphene*, *Solid-State*, *VRFB*)
- Consider **[special-purpose batteries](Battery-Types#special-batteries)**:
  - Thermal batteries  
  - KERBA / LMB systems
  - Isotopic cells (Hafnium, Holmium) for multi-decade or interstellar missions
  - SMES for zero-wear peak-power buffering (if cryogenic cooling is affordable)

These options often:
- Have lower self-discharge  
- Are less affected by float-charge  
- Or avoid cycling entirely (with trade-offs)

> Note: Most RealBattery chemistries are based on real or emerging technologies: **they are not designed to last centuries**. For interstellar missions, consider _Holmium-166m_ cells, which are specifically designed for this role.

#### 2. Bring SpareParts

Battery degradation is not always avoidable.

You can:
- Restore batteries using **`SpareParts`**
- Perform maintenance with an **Engineer on EVA**

For long missions, it is strongly recommended to:
- Carry enough `SpareParts` reserves
- Include at least one qualified engineer

#### 3. Disable batteries during cruise

A very effective strategy is to **manually disable batteries** after departure.

This:
- Prevents float-charge cycles  
- Stops unnecessary wear  
- Preserves battery life for critical phases  

You can:
- Use the PAW toggle  
- Assign action groups for automation  

However:

> ⚠️ You must **re-enable batteries before you need them**.

Since background simulation only updates when the vessel is loaded:
- You need to **return to the vessel in advance**
- Allow time for batteries to recharge before maneuvers

#### 4. Rethink power architecture

For deep-space missions, batteries should **not** be your primary energy source. Instead:

- Use **solar panels** (heliocentric missions)
- Use **nuclear reactors** (deep space / interstellar)

Batteries should be treated as:
- Backup systems  
- Buffers for peak loads (burns, transmissions, emergencies)

### Design Philosophy

RealBattery encourages realistic mission planning:

- Batteries degrade over time  
- Long missions require redundancy and planning  
- Power systems must be tailored to mission profile  

For short missions, this is barely noticeable. For interplanetary and interstellar travel, it becomes a **core gameplay element**. Design accordingly, or be prepared to arrive powerless.