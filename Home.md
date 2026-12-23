![RealBattery Recharged](https://rjoande.github.io/headers/realbattery.jpg)

_**RealBattery Recharged**_ changes how electric power works in Kerbal Space Program. In stock KSP, `Electric Charge` (EC) is a simple, instantly available pool of energy: once a vessel holds enough of it, any system can draw from it at any rate. That makes electricity feel like a passive resource rather than an engineering concern.

In reality, electricity flows. Devices **draw power**, and the source must be able to **deliver it fast enough**. Batteries have limits not only on how much energy they hold, but also on **how quickly** they can provide it. _RealBattery_ models both, so a spacecraft that stores enough energy may still **fail** if it cannot deliver power fast enough when demand spikes (ion-engine ignition, attitude control, night-time operations).

## Core differences from stock

|Stock KSP|RealBattery|
|---|---|
|EC is instantly available|EC is limited by per-part output rate|
|No energy delivery simulation|Power flow is simulated per battery|
|EC storage = energy + power|Separated: SC = stored energy, EC = available power|
|Design is about "how much EC"|Design must consider "how much" _and_ "how fast"|
|All batteries are generic|Batteries have distinct chemistries, wear, heat and tech levels|

## Installation

**Via [CKAN](https://github.com/KSP-CKAN/CKAN)** (recommended): search for `RealBattery` and install it; the dependencies are installed automatically. The optional `Extras/` patches are not installed by CKAN: copy them from the release zip if you want them.

**Manually:**

1. Remove any previous `RealBattery` install.
2. Download the latest release from the [Releases](https://github.com/Rjoande/RealBattery/releases/latest) page and extract it into your `GameData` folder.
3. Install the dependencies: [Module Manager](https://github.com/sarbian/ModuleManager/releases), [B9PartSwitch](https://github.com/blowfishpro/B9PartSwitch/releases) and [Community Resource Pack](https://github.com/UmbraSpaceIndustries/CommunityResourcePack/releases).

> 💡 A new save is recommended to enjoy the full tech progression. Installing into an ongoing career is possible: see [Installing into an ongoing save](Troubleshooting-&-FAQ#installing-into-an-ongoing-save).

## Where to go next

* **Playing:** start with the [Gameplay Guide](Gameplay-Guide), then pick your cells from [Battery Types](Battery-Types) and the [Comparison Graphs](Comparison-Graphs). [Understanding EC and SC Units](Understanding-EC-and-SC-Units) explains what the two resources stand for.
* **Something wrong?** Check [Troubleshooting & FAQ](Troubleshooting-&-FAQ), and see [Reporting bugs](Troubleshooting-&-FAQ#reporting-bugs) before posting.
* **Making mods:** [For Modders](For-Modders) covers patches, new chemistries and reading RealBattery's power data from code.

## Integrations

_RealBattery_ works on its own, but plays well with a few other mods:

* [SystemHeat](https://github.com/post-kerbin-mining-corporation/SystemHeat): battery heat flows into SystemHeat loops instead of the stock thermal model (see the [Gameplay Guide](Gameplay-Guide#thermal-losses-overheat--runaway)).
* [Kerbalism](https://github.com/Kerbalism/Kerbalism): fully supported, batteries are handed over to Kerbalism's resource simulation, also on unloaded vessels (see [Troubleshooting & FAQ](Troubleshooting-&-FAQ#using-realbattery-with-kerbalism)).
* [Bon Voyage](https://github.com/net-lisias-ksp/BonVoyage): rovers on autopilot run on RealBattery's stored energy.
* [MFD Extended](https://github.com/Rjoande/MFD-Extension): a battery management bay on the IVA monitor (see the [Gameplay Guide](Gameplay-Guide#mfd-extended-bms-bay)).
