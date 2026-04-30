# FAQ

## General Issues

### Why do staging icons not show up or disappear when I toggle the staging option in the editor?

This issue has been largely fixed in v3. However, vessels saved with older versions may still show stale staging icons after updating.

**How to fix it:**
- Save and reload the vessel in the editor
- Or clone the part with `Alt+Click` and place it again

### My background vessel kept working for days even though the batteries were almost empty. Why?

This is a known limitation of KSP: when a vessel is unloaded, ElectricCharge is not drained in the background.

In effect, **KSP treats batteries like infinite generators** unless explicitly managed.
_RealBattery_ correctly simulates StoredCharge (SC) depletion, but EC levels remain unchanged.
As a result, background modules like **SCANsat** or **ISRU** may continue functioning even when SC has run out (and they won't stop until you return to the vessel).

> This behavior cannot be fully prevented. Anyway, you will receive a notification when an unloaded vessel is out of power (or close to)./<br>⚙️ Starting from v3, background simulation can be completely disabled in the advanced _Difficulty Settings_ for debugging purposes.

### My battery won't charge or discharge even though it should. What can I do?

This can occasionally happen with **complex or heavily modded vessels**. If a battery seems stuck:

- Make sure the battery is **enabled** in the PAW
- Check its **health** — degraded batteries may lose functionality
- Try a **quick save and quick load** to reset internal states

If it's still not working, enable **Runtime Logs** in the `Difficulty Settings` and include your `Player.log` file when reporting the issue.

### My batteries overheat too fast when using _SystemHeat_. Why?

RealBattery integrates with _SystemHeat_ and applies **thermal effects** based on charge/discharge activity and battery health.

**Tips to prevent overheating:**
- Add more **radiators**
- Remember: heat increases while recharging and when batteries are heavily worn
- In the editor, preview heat output by adjusting the battery's **Simulation Mode**

> If needed, you can **disable thermal simulation** in the _Difficulty Settings_, or switch to the stock heat system.

### My SMES battery lost capacity even though it wasn't damaged. Why?

If an SMES battery's temperature rises above its cryogenic operating threshold, its usable capacity is temporarily reduced proportionally to the temperature. This is not permanent damage — capacity is fully restored once the battery cools back down. You will receive a one-time inbox notification when this happens. Make sure you have enough radiators or active cooling to keep the SMES below ~80 K.

### I got a notification that a battery exploded on a vessel I wasn't controlling. What happened?

Isotopic batteries (Hf-178m2 and Ho-166m) have a small hourly chance of spontaneous runaway (R.I.P. event). This can also happen while the vessel is unloaded in the background. When it does, you receive an inbox message upon returning to that vessel. The chance can be adjusted (or set to 0) in the _Difficulty Settings_, and background self-runaway events can be independently toggled off under the advanced settings.

### The EVA upgrade button doesn't appear, or says the tech is locked. Why?

EVA chemistry upgrades require three conditions to be met:

- The target chemistry's **tech node must be researched** and the upgrade **purchased from the R&D facility**
- The engineer must meet the **minimum star level** required by the target chemistry
- The battery must be **turned off** and **cool enough** (below its Overheat threshold)

Check all three if the button is missing or greyed out. Also note that not all chemistries support EVA service — Thermal, isotopic (Hf/Ho), SMES and Liquid Metal batteries cannot be refurbished or upgraded.

---

## Compatibility & Installation

### Can I install this mod in an ongoing save?

Yes. Chemistry parameters are not stored in save files, so updating from v2.x to v3 is safe. However, be aware that:

* Existing vessels may lose power due to insufficient EC throughput, or have increased mass due to new battery weight
* Some batteries may load as empty, requiring recharge time
* Third-party patches written for v2.x remain functional via the optional **RealBattery Legacy Configs** package (see included `HOW_TO_INSTALL.txt`)

> Starting a new save is still recommended to enjoy the full tech progression.

### Can I uninstall _RealBattery_ from an active save?

Uninstalling will trigger ModuleManager warnings (due to missing modules), but no major issues are expected. Always back up your save before removing any mod.

### Is mod XYZ compatible with _RealBattery_?

_RealBattery_ is generally compatible with most mods that use stock `ElectricCharge`.
However, background simulation currently supports only a **limited number of third-party modules** (e.g., _SystemHeat, CryoTanks, Near Future Tech, SpaceDust, SCANsat_...).

You can find the full list of supported modules in the [README](https://github.com/Rjoande/RealBattery?tab=readme-ov-file#external-mod-compatibility).

---

## Performance & Game Behavior

### Will this mod slow down my game?

_RealBattery_ introduces lightweight scripts that run continuously to simulate power behavior.
Performance impact should be minimal on most systems, but very old PCs or vessels with large numbers of batteries and active scripted mods may experience slight slowdowns.

### Why do some batteries have very low SC values (like 0.8)?

That's normal. _RealBattery_ uses real-world energy units:
`1 SC = 1 kWh = 3600 EC·s`
This prevents unrealistic storage numbers and keeps advanced batteries within sane performance ranges.

---

## Customization & Feedback

### I want a new battery type / behavior — how?

See the [planned features](https://github.com/Rjoande/RealBattery#planned-features) in the repository or forum thread to see what's coming up in the future. If something's still missing, feel free to suggest it! You can also try to make it yourself: see the [For Modders](https://github.com/Rjoande/RealBattery/wiki/For-Modders) section of this Wiki for documentation.

### This battery type/behavior isn't realistic!

Both the original author and current maintainer have aimed for a reasonable balance between realism and gameplay.
If something feels off, check the planned features — chances are it's already under consideration.

> 💡 **Want to contribute?** You're more than welcome! Whether it's configs, code, or documentation, every bit helps — just reach out on the forum or GitHub.

---

# Bug Reports

**Found a bug?**

1. Post in the [RealBattery Forum Thread](https://forum.kerbalspaceprogram.com/topic/227955-112x-realbattery-recharged-v2-realistic-battery-simulation/)
1. Enable **Debug logs** in `Difficulty Settings` (**don't** enable *Runtime logs* unless specifically asked by the devs!)
1. Provide a **link** (e.g. Dropbox, Google Drive) with:
   * Screenshots
   * Your `player.log` file and `modulemanager.log`

> See [this guide](https://forum.kerbalspaceprogram.com/topic/198118-how-to-read-your-log-files/) for how to find your log files./<br>⚠️ **Note:** Please don't paste full logs directly into forum posts: they're hard to read and may be removed.