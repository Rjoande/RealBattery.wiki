# FAQ
## Common Issues

### Battery stats may not update after switching types in the editor

When changing battery subtype via B9PartSwitch in the VAB/SPH, the part’s stats (mass, cost, charge/discharge rate, etc.) may not refresh immediately.

To fix this:
- Clone the part using `Alt+Click` and place it again
- Or save and reload the vessel

In all cases, launching the vehicle will apply the correct stats automatically.

> This issue is known and may be addressed in a future update.

### Background vessels don’t charge or discharge correctly.

Background simulation was introduced in version 2.2.0 and allows batteries to charge and discharge even when the vessel is unloaded.
While it is generally accurate over longer timeframes, energy estimates can be **approximate**, especially under certain conditions.

In particular, **solar panel output** is less accurate when:
- The vessel is landed on a body with a long rotation period (e.g., Mun)
- The time elapsed since the last snapshot is short
- The vessel is in non-standard or highly elliptical orbits (e.g., Molniya or HALO)

This is due to simplified sunlight exposure estimation in the absence of real-time data.

Also, electricity consumption may be overestimated and result in a premature battery depletion.

> Improvements to this system are planned for future updates.

### Background EC is not drained when vessel is unloaded

Due to KSP limitations, ElectricCharge is not consumed while a vessel is unloaded. RealBattery correctly simulates StoredCharge depletion in the background, but EC levels remain frozen. This may cause other mods (e.g. SCANsat, BonVoyage, ISRU) to keep working beyond realistic power limits.

### Battery doesn't charge/discharge correctly, even when it should

This can occasionally happen on very complex vessels. If a battery appears stuck (e.g., not charging despite EC being full), check the following:
- Make sure the battery is **enabled** (toggle in the PAW)
- Check its **health**: degraded batteries may no longer operate properly

In most cases, doing a **quicksave and quickload** will resolve the issue.  
If the problem persists, enable **Verbose Logging** in the Difficulty Settings and send your `Player.log` file when asking for support.

### Battery overheats too quickly with SystemHeat

SystemHeat applies thermal effects aggressively by design.  
Make sure your vessel has enough **active radiators** to dissipate the heat.

Batteries generate more heat when **charging** and when **heavily worn**.  
You can preview expected thermal output in the editor by switching the battery’s **Simulation Mode**.

If thermal management becomes too difficult, you can disable the heat simulation entirely via the **Difficulty Settings** menu.

## Compatibility & Installation

### Can I install this mod in an ongoing save?
Yes, but be aware:
* Existing vessels may lose power due to insufficient EC throughput, or have greatly increased mass due to new battery weight (especially Lithium). 
* Some batteries may load as empty, requiring long recharge times.
* Consider returning older ships for refit or launching replacements.

### Can I uninstall RealBattery from an active save?
Uninstalling will trigger ModuleManager warnings (due to missing modules), but no major issues are expected. Always back up your save before removing any mod.

### Is mod XYZ compatible with RealBattery?

RealBattery is generally compatible with most mods that use stock ElectricCharge.  
However, background simulation currently supports only a **limited number of third-party modules** (e.g., SystemHeat, CryoTanks, Near Future Tech, SpaceDust, SCANsat...).

You can find the full list of supported modules in the [README](https://github.com/Rjoande/RealBattery?tab=readme-ov-file#external-mod-compatibility).

> Support for additional modules is planned in future updates.


## Performance & Game Behavior

### Will this mod slow down my game?
RealBattery introduces lightweight scripts that run continuously to simulate power behavior.
Performance impact should be minimal on most systems, but very old PCs or vessels with large numbers of batteries and active scripted mods may experience slight slowdowns.

### Why do some batteries have very low SC values (like 0.8)?
That’s normal. RealBattery uses real-world energy units:
`1 SC = 1 kWh = 3600 EC·s`
This prevents unrealistic storage numbers and keeps advanced batteries within sane performance ranges.

## Customization & Feedback

### I want a new battery type / behavior – how?
See the [planned features](https://github.com/Rjoande/RealBattery#planned-features) in the forum thread to see what's coming up in the future. If something’s still missing, feel free to suggest it! You can also try to make it by yourself: see the [For Modders](https://github.com/Rjoande/RealBattery/wiki/For-Modders) section of this wiki for documentation. 

### This battery type/behavior isn’t realistic!
Both the original author and current maintainer have aimed for a reasonable balance between realism and gameplay.
If something feels off, check the planned features in the forum thread — chances are it’s already under consideration.

> 💡 **Want to contribute?** You're more than welcome! Whether it's configs, code, or documentation, every bit helps — just reach out on the forum or GitHub.


# Bug Reports

**Found a bug?**

1. Post in the [RealBattery Forum Thread](https://forum.kerbalspaceprogram.com/topic/227955-112x-realbattery-recharged-v2-realistic-battery-simulation/)
1. Enable **verbose logging** in difficulty menu
1. Provide a **link** (e.g. Dropbox, Google Drive) with:
   * Screenshots
   * Your KSP.log file (from the game’s root directory)

> ⚠️ **Note:** Please don’t paste full logs directly into forum posts — they’re hard to read and may be removed.