# Troubleshooting & FAQ

## General Issues

### Battery not charging or discharging
*My battery won't charge or discharge even though it should. What can I do?*

> ✅ The most common causes of this issue were fixed in v3.1.0. If you are on an older version, updating is recommended.

If it still occurs with complex or heavily modded vessels:

- Make sure the battery is **enabled** in the PAW
- Check its **health**: degraded batteries may lose functionality
- Try a **quick save and quick load** to reset internal states

If it's still not working, enable **debug logs** in the `Difficulty Settings` and include your `Player.log` file when reporting the issue (see [Bug Reports](#bug-reports) below).

---

### Staging icons missing or disappearing
*Why do staging icons not show up or disappear when I toggle the staging option in the editor?*

> ✅ Fixed in v3.3.0: the staging toggle now takes effect immediately, also after switching chemistry, and no icon lingers after activation. Thermal (fixed-output) batteries use a different staging icon from rechargeable ones.

If you are on an older version, update. If it still happens, save and reload the vessel in the editor, then report it with your logs.

---

### Background vessel stayed active despite empty batteries
*My background vessel kept working for days even though the batteries were almost empty. Why?*

This is a known limitation of KSP: when a vessel is unloaded, `ElectricCharge` is not drained in the background. In effect, **KSP treats batteries like infinite generators** unless explicitly managed. _RealBattery_ correctly simulates `StoredCharge` (SC) depletion, but EC levels remain unchanged. As a result, background modules like **SCANsat** or **ISRU** may continue functioning even when SC has run out.

> This behavior cannot be fully prevented. You will receive a notification when an unloaded vessel is out of power (or close to).<br />
> ⚙️ Background simulation can be completely disabled in the advanced _Difficulty Settings_ for debugging purposes.<br />
> ✅ In v3.1.0, a bug was fixed that caused low-power alarms to trigger incorrectly on vessels with a positive energy balance (e.g. solar-powered probes in sunlight).<br />
> 💡 With [Kerbalism](https://github.com/Kerbalism/Kerbalism) installed this doesn't happen: Kerbalism really drains `ElectricCharge` on unloaded vessels, and RealBattery feeds it from `StoredCharge` through its background hook (see [Using RealBattery with Kerbalism](#using-realbattery-with-kerbalism)).

---

### Batteries overheating too fast with SystemHeat
*My batteries overheat too fast when using SystemHeat. Why?*

RealBattery integrates with _SystemHeat_ and applies **thermal effects** based on charge/discharge activity and battery health. Starting from v3.1.0, each chemistry declares its own `TempOptimal` value, the target temperature reported to the SystemHeat loop. This improves compatibility with mixed-chemistry loops and reduces unwanted thermal interactions between parts.

**Tips to prevent overheating:**
- Small batteries and slow discharges are cooled passively (since v3.4.6); **radiators** are needed for large or energy-dense packs under sustained load, especially in vacuum
- In an atmosphere, airflow cools batteries: the faster you fly, the more
- Remember: heat increases while recharging and when batteries are heavily worn
- In the editor, preview heat output by adjusting the battery's **Simulation Mode**

> If needed, you can **disable thermal simulation** in the _Difficulty Settings_, or switch to the stock heat system.

---

### SystemHeat section missing from a battery's part menu
*A part with a battery no longer shows the SystemHeat section. Is that a bug?*

No. Since v3.4.6 RealBattery removes its heat module from the loop, and hides its section in the part menu, whenever it has nothing to do:
- the part is set to **No battery**;
- **Use SystemHeat** is turned off in the _Difficulty Settings_;
- the thermal simulation is turned off entirely.

Switch the setting back on (or pick a chemistry in the editor) and the section returns.

---

### SMES lost capacity without damage
*My SMES battery lost capacity even though it wasn't damaged. Why?*

> ✅ The SMES thermal model was overhauled in v3.1.0. If you are on an older version, the behavior described below may differ slightly.

SMES batteries require active cryogenic cooling to operate. The relevant threshold is the **cryocooler operating temperature** (~300 K, shown as `TempOptimal` in the chemistry database), not the physical temperature of the superconductor.

If the cryocooler temperature rises above this threshold, **usable capacity is temporarily reduced** proportionally to the temperature excess. This is not permanent: capacity is fully restored once the battery cools back down. A one-time inbox notification is sent when this happens.

Additionally, if an SMES is **shut down**, its stored charge drains to zero as the cryocooler winds down. **Restarting requires recharging from an external source** before the battery can deliver power again.

Make sure you have sufficient radiators or active cooling to keep the cryocooler below ~400 K.

> ⚙️ With _SystemHeat_ installed, SMES cryocoolers can optionally be modelled as a fixed **waste heat source** instead of an EC drain. This can be enabled in the _Difficulty Settings_.

---

### Spontaneous battery explosion on unloaded vessel
*I got a notification that a battery exploded on a vessel I wasn't controlling. What happened?*

Isotopic batteries (Hf-178m2 and Ho-166m) have a small hourly chance of spontaneous runaway (R.I.P. event). This can also happen while the vessel is unloaded in the background. When it does, you receive an inbox message upon returning to that vessel.

> ⚙️ The chance can be adjusted (or set to 0) in the _Difficulty Settings_. Background self-runaway events can be independently toggled off under the advanced settings.

---

### EVA upgrade button missing or locked
*The EVA upgrade button doesn't appear, or says the tech is locked. Why?*

EVA chemistry upgrades require three conditions to be met:

- The target chemistry's **tech node must be researched** and the upgrade **purchased from the R&D facility**
- The engineer must meet the **minimum star level** required by the target chemistry
- The battery must be **turned off** and **cool enough** (below its Overheat threshold)

Check all three if the button is missing or greyed out. Also note that not all chemistries support EVA service: Thermal, isotopic (Hf/Ho), SMES and Liquid Metal batteries cannot be refurbished or upgraded.

---

### Some settings are greyed out
*Some options in the Difficulty Settings are greyed out and can't be changed. Why?*

Since v3.3.2, an option that depends on another one is greyed out while that other option is off: for example _Use SystemHeat_ and _Realistic thermal runaway_ need heat generation, _Use Kerbal Alarm Clock_ needs the low-power alarm, and _EVA battery replacement_ needs battery wear. Turn the parent option on and the dependent one becomes editable again. Options tied to another mod (_Use SystemHeat_, _Cryo Waste Heat Mode_, _Use Kerbal Alarm Clock_) also stay greyed out if that mod isn't installed.

With Kerbalism installed, the low-power alarm, _Use Kerbal Alarm Clock_ and _Disable background simulation_ are also greyed out, with a note explaining why (see [Using RealBattery with Kerbalism](#using-realbattery-with-kerbalism)).

---

### Too many pop-up messages
*How do I get rid of the low-power / overheat messages?*

Turn off **Cosmetic messages** in the _Difficulty Settings_. It silences the flavor-text messages for low power, reduced thermal capacity and battery overheat all at once. Battery end-of-life and self-runaway warnings are always shown, since those are serious events.

---

## Compatibility & Installation

### Installing into an ongoing save
*Can I install this mod in an ongoing save?*

Yes. Chemistry parameters are not stored in save files, so updating from v2.x to v3 is safe. Updates within v3.x are safe too.

Starting from v3.4.5, each battery's `ChemistryID` is saved with the vessel (Kerbalism needs it to simulate unloaded vessels). Existing saves are migrated automatically on load: nothing to do on your side.

When updating from **v3.0.x to v3.1.0**:
- Core mechanics and chemistry operational parameters are fully compatible
- Minor rebalancing (costs, EC/SC values) will only take effect on newly built vessels
- EVA chemistry upgrades performed on existing vessels will apply the updated balance immediately

When updating from **v2.x to v3.0+**, also be aware that:
- Existing vessels may lose power due to insufficient EC throughput, or have increased mass due to new battery weight
- Some batteries may load as empty, requiring recharge time
- Third-party patches written for v2.x remain functional via the optional **RealBattery Legacy Configs** package, no longer shipped with current releases: download `RealBattery_v3LegacyConfigs.zip` from the [v3.0.0 release](https://github.com/Rjoande/RealBattery/releases/tag/v3.0.0) (see the included `HOW_TO_INSTALL.txt`)

> Starting a new save is still recommended to enjoy the full tech progression.

---

### Uninstalling from an active save
*Can I uninstall RealBattery from an active save?*

Uninstalling will trigger ModuleManager warnings (due to missing modules), but no major issues are expected. Always back up your save before removing any mod.

---

### Compatibility with other mods
*Is mod XYZ compatible with RealBattery?*

_RealBattery_ is generally compatible with most mods that use stock `ElectricCharge`. However, background simulation currently supports only a **limited number of third-party modules** (e.g. _SystemHeat, CryoTanks, Near Future Tech, SpaceDust, SCANsat, Snacks_...).

Some mods have a dedicated integration:
- **[Kerbalism](https://github.com/Kerbalism/Kerbalism)**: fully supported since v3.4.5 (see below).
- **[Bon Voyage](https://github.com/net-lisias-ksp/BonVoyage)**: rovers on autopilot see and drain RealBattery's `StoredCharge`. Builds without native support are covered by an optional bridge that needs [HarmonyKSP](https://github.com/KSPModdingLibs/HarmonyKSP).
- **[MFD Extended](https://github.com/Rjoande/MFD-Extension)**: adds a battery management (BMS) bay to the IVA monitor (see the [Gameplay Guide](https://github.com/Rjoande/RealBattery/wiki/Gameplay-Guide#mfd-extended-bms-bay)).

You can find the full list of supported modules in the [README](https://github.com/Rjoande/RealBattery?tab=readme-ov-file#external-mod-compatibility).

---

### Using RealBattery with Kerbalism
*Do I need to configure anything to use RealBattery with Kerbalism?*

No. Since v3.4.5, RealBattery detects Kerbalism and adapts automatically. You don't need to change Kerbalism's `EnforceCoherency` setting.

- All `ElectricCharge` the batteries deliver or absorb goes through Kerbalism's resource system: no _"incoherent behavior"_ warning and no forced warp drop. A **RealBattery** entry appears among the ElectricCharge producers/consumers in Kerbalism's UI.
- On **unloaded vessels**, Kerbalism simulates the batteries through RealBattery's background hook: they keep powering life support, comms and processes while you're away, with wear and self-discharge applied.
- RealBattery's own background estimate, depletion alarms and low-power message are switched off: Kerbalism's low/empty battery warnings take over. The related options are greyed out in the _Difficulty Settings_.
- Known limitations: `RESOURCE_EXTRA` flows (an extension point for third-party chemistries, unused by built-in ones) are not simulated on unloaded vessels, and **Deep-space protection** has no effect (see the [Gameplay Guide](https://github.com/Rjoande/RealBattery/wiki/Gameplay-Guide#deep-space-missions)).

Everything else (chemistries, charge/discharge thresholds, wear, thermal effects, EVA service, staging, MFD pages) behaves exactly as without Kerbalism.

---

## Performance & Game Behavior

### Performance impact
*Will this mod slow down my game?*

_RealBattery_ introduces lightweight scripts that run continuously to simulate power behavior. Performance impact should be minimal on most systems, but very old PCs or vessels with large numbers of batteries and active scripted mods may experience slight slowdowns.

---

### Very low SC values
*Why do some batteries have very low SC values (like 0.8)?*

That's normal. _RealBattery_ uses real-world energy units: `1 SC = 1 kWh = 3600 EC·s`. This prevents unrealistic storage numbers and keeps advanced batteries within sane performance ranges.

---

## Customization & Feedback

### Requesting new battery types or behaviors
*I want a new battery type / behavior — how?*

If something's still missing, feel free to suggest it! You can also add it yourself: see the [For Modders](https://github.com/Rjoande/RealBattery/wiki/For-Modders) section of this Wiki for documentation.

---

### Realism concerns
*This battery type/behavior isn't realistic!*

Both the original author and the current maintainer have aimed for a reasonable balance between realism and gameplay. If something feels off, check the planned features — chances are it's already under consideration.

> 💡 **Want to contribute?** You're more than welcome! Whether it's configs, code, or documentation, every bit helps. Just reach out on the forum or GitHub.

---

# Bug Reports

**Found a bug?**

1. Post in the [RealBattery Forum Thread](https://forum.kerbalspaceprogram.com/topic/227955-112x-realbattery-recharged-v3-realistic-battery-simulation/)
2. Enable **Debug logs** in `Difficulty Settings` (**don't** enable *Runtime logs* unless specifically asked by the dev!)
3. Provide a **link** (e.g. Dropbox, Google Drive) with:
   - Screenshots
   - Your `player.log` file and `modulemanager.log`

> See [this guide](https://forum.kerbalspaceprogram.com/topic/198118-how-to-read-your-log-files/) for how to find your log files.<br />
> ⚠️ **Note:** Please don't paste full logs directly into forum posts: they're hard to read and may be removed.