# FAQ

## General Issues

### [SOLVED] Why don't battery stats update when I switch subtypes in the editor?
This issue has been fixed in `v2.3`.

### Why stage icons don't show up/disappear when I select the staging button in the editor?

When changing battery _staged_ status in the VAB/SPH, the staging icon may not refresh immediately. This is a known KSP limitation for parts which not natively support staging mechanics.

**How to fix it:**
- Clone the part with `Alt+Click` and place it again
- Or save and reload the vessel

### My background vessel kept working for days even though the batteries were almost empty. Why?

This is a known limitation of KSP: when a vessel is unloaded, ElectricCharge is not drained in the background.

In effect, **KSP treats batteries like infinite generators** unless explicitly managed.  
_RealBattery_ correctly simulates StoredCharge (SC) depletion, but EC levels remain unchanged.  
As a result, background modules like **SCANsat** or **ISRU** may continue functioning even when SC has run out (and they won't stop until you return to the vessel).

> This behavior cannot be fully prevented. Anyway, you will receive a notification when an unloaded vessel is out of power (or close to).

### [SOLVED] The discharge timer in the PAW said I had hours left, but the battery ran out much faster in the background. What happened?

This issue have been solved as of `v2.2.4`. Anyway, simulation may still be inaccurate for **very short timespans** and **weird orbits**. If you need support, enable the **Debug logs** in the `Difficulty Setting` and provide your `Player.log` file.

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
- In the editor, preview heat output by adjusting the battery’s **Simulation Mode**

> If needed, you can **disable thermal simulation** in the `Difficulty Settings`. Since `v2.3`, it will also be possible to switch to Stock heat system.

---

## Compatibility & Installation

### Can I install this mod in an ongoing save?
Yes, but be aware:
* Existing vessels may lose power due to insufficient EC throughput, or have greatly increased mass due to new battery weight (especially Lithium). 
* Some batteries may load as empty, requiring long recharge times.
* Consider returning older ships for refit or launching replacements.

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
That’s normal. _RealBattery_ uses real-world energy units:
`1 SC = 1 kWh = 3600 EC·s`
This prevents unrealistic storage numbers and keeps advanced batteries within sane performance ranges.

## Customization & Feedback

### I want a new battery type / behavior – how?
See the [planned features](https://github.com/Rjoande/RealBattery#planned-features) in the repository or forum thread to see what's coming up in the future. If something’s still missing, feel free to suggest it! You can also try to make it by yourself: see the [For Modders](https://github.com/Rjoande/RealBattery/wiki/For-Modders) section of this Wiki for documentation. 

### This battery type/behavior isn't realistic!
Both the original author and current maintainer have aimed for a reasonable balance between realism and gameplay.
If something feels off, check the planned features — chances are it's already under consideration.

> 💡 **Want to contribute?** You're more than welcome! Whether it's configs, code, or documentation, every bit helps — just reach out on the forum or GitHub.


# Bug Reports

**Found a bug?**

1. Post in the [RealBattery Forum Thread](https://forum.kerbalspaceprogram.com/topic/227955-112x-realbattery-recharged-v2-realistic-battery-simulation/)
1. Enable **Debug logs** in `Difficulty Settings` (**don't** enable *Runtime logs* unless specifically asked by the devs!)
1. Provide a **link** (e.g. Dropbox, Google Drive) with:
   * Screenshots
   * Your `player.log` file and `modulemanager.log`

> See [this guide](https://forum.kerbalspaceprogram.com/topic/198118-how-to-read-your-log-files/) for how to find your log files.

> ⚠️ **Note:** Please don’t paste full logs directly into forum posts: they’re hard to read and may be removed.