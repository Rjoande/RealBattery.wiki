This guide explains how to write _Module Manager_ patches for _RealBattery Recharged_ v3. It covers how to add battery support to a part, how to configure multiple chemistries via _B9PartSwitch_, and how to create entirely new battery chemistries using the centralized chemistry database.

A full library of [`SUBTYPE`](https://github.com/Rjoande/RealBattery/blob/master/GameData/RealBattery/library.md) blocks and [`B9_TANK_TYPE`](https://github.com/Rjoande/RealBattery/blob/master/GameData/RealBattery/settings/B9TankTypes.cfg) definitions is available for reference.

## What changed in v3

In v2.x, every battery chemistry parameter (C-rate, thermal loss, cycle durability, etc.) had to be defined **inline** in each part's `MODULE[RealBattery]` block or in each `SUBTYPE/DATA` node. This meant that the same values were duplicated across every patch that used that chemistry.

Starting from v3, all built-in chemistry parameters are defined in a single centralized file, `Chemistries.cfg`, using `REALBATTERY_CHEMISTRY` nodes. Parts reference a chemistry by setting `ChemistryID` in their `MODULE[RealBattery]` or `SUBTYPE/DATA` block. At runtime, the module resolves all parameters from the database, overriding any inline values.

```
// v3: one field replaces a dozen inline parameters
DATA
{
    ChemistryID = Li_ion
}
```

**Backward compatibility is fully preserved.** If `ChemistryID` is absent or unresolved, the module falls back to reading parameters inline from the part cfg, exactly as in v2.x. The optional **RealBattery Legacy Configs** package (see [below](#legacy-configs-package)) provides drop-in compatibility shims for third-party patches written for v2.x. However, if you distribute patches in your own mod, you are encouraged to migrate to `ChemistryID` when possible.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

## The `RealBattery` Module

Each part that uses _RealBattery_ must include the `RealBattery` module, along with both `ElectricCharge` and `StoredCharge` resources. Below is the complete list of configurable fields. When using `ChemistryID`, most of these are populated automatically from the database and do not need to be set manually.

| Field | Type | Default | Description |
|:---|:---|:---|:---|
| `ChemistryID` | `string` |  | Key into the chemistry database. If set, all parameters below are loaded from `Chemistries.cfg`. |
| `BatteryTypeDisplayName` | `string` | | Localized display name shown in the UI (e.g. `#LOC_RB_short_Li_ion`). |
| `HighEClevel` | `float` | `0.95` | EC buffer ratio above which the battery charges. Values >1 disable charging (primary batteries). |
| `LowEClevel` | `float` | `0.90` | EC buffer ratio below which the battery discharges. |
| `Crate` | `float` | `1.0` | C-rate: how many full charges/discharges per hour at rated power. |
| `SelfDischargeRate` | `double` | `0.01` | Fraction of SoC lost per day (or BatteryLife decay rate if `LifeDecay = true`). |
| `CycleDurability` | `double` | `1000` | Full charge/discharge cycles before health drops below 80%. |
| `ThermalLoss` | `double` | `0.15` | Heat (W) generated per EC/s of discharge rate. |
| `TempOptimal` | `float` | `350` | SystemHeat target temperature. |
| `TempOverheat` | `float` | `450` | Temperature (K) above which wear accelerates. |
| `TempRunaway` | `float` | `550` | Temperature (K) above which thermal runaway begins. Set to `99999` to make a chemistry immune. |
| `RunawayHeatFactor` | `double` | `0.0` | Heat output during runaway (kW). If ≤0, defaults to the discharge rate. |
| `FixedOutput` | `bool` | `false` | If `true`, the battery delivers a constant dischage rate output (thermal battery mode). |
| `BatteryStaged` | `bool` | `false` | If `true`, the battery starts inactive and is activated via staging. |
| `KeepWarmMode` | `string` | `"false"` | Thermal upkeep mode: `"false"` = none, `"warm"` = heater upkeep (e.g. KERBA, Mg\|\|Sb), `"cryo"` = cooling upkeep (e.g. SMES). |
| `TempKeepWarmLo` | `float` | `500` | Lower threshold (K) for the KeepWarm state machine. |
| `TempKeepWarmHi` | `float` | `600` | Upper threshold (K) for the KeepWarm state machine. |
| `SelfRunaway` | `bool` | `false` | If `true`, enables hourly dice roll for spontaneous R.I.P. event. |
| `RunawayBaseChance` | `double` | `0.0` | Base hourly probability of spontaneous runaway. |
| `LifeDecay` | `bool` | `false` | If `true`, `SelfDischargeRate` decays `BatteryLife` instead of SoC (radioactive cells). |
| `InfiniteCycles` | `bool` | `false` | If `true`, charge/discharge wear is replaced with a reversible thermal efficiency factor. |
| `EvaRefurbishEnabled` | `bool` | `true` | Whether EVA refurbishment is allowed on this chemistry. |
| `SparePartsPerKWh` | `double` | `10.0` | SpareParts cost per kWh of capacity for EVA refurbishment/upgrade. |
| `EVAminLevel` | `int` | `0` | Minimum engineer star level required for EVA service (0–5). |
| `EVAupgrade` | `string` | `""` | Target `SUBTYPE` name for EVA chemistry upgrade. Set to `"none"` to explicitly block upgrade. See [EVA upgrade chain](#eva-upgrade-chain) below. |
| `ChargeEfficiencyCurve` | `FloatCurve` | | Maps SoC (0–1) to charge efficiency multiplier (0–1). All-zero values disable charging. |
| `CrateScale` | `string` | `false` | Opt-in multi-cell C-rate scaling (see dedicated section below) |
| `CrateScaleFactor` | `float` | `3.0` | Shared steepness/asymptote parameter for CrateScale curves. |
| `RESOURCE_EXTRA` | - | - | Optional subnode to tie an additional resource consumption or production to RealBattery. |

### ChargeEfficiencyCurve examples

A typical rechargeable battery with efficiency peaking around 50% SoC:
```
ChargeEfficiencyCurve
{
    key = 0.0 0.55
    key = 0.3 0.65
    key = 0.5 0.70
    key = 0.8 0.60
    key = 1.0 0.50
}
```

A non-rechargeable (primary) battery — combine with `HighEClevel = 2`:
```
ChargeEfficiencyCurve
{
    key = 0.0 0.0
    key = 1.0 0.0
}
```

---

### Multi-Cell C-Rate Scaling (CrateScale)

Some chemistries are designed to behave as linked/paralleled cells: bolting more of them onto the same vessel should meaningfully change the group's peak throughput, without letting it explode or collapse. `CrateScale` opts a chemistry into this behavior.

**Fields** (on `REALBATTERY_CHEMISTRY`, or inline in the part's `RealBattery` MODULE block):

- **CrateScale** (string, default `"false"`): `"false"` | `"add"` | `"reduce"`
- **CrateScaleFactor** (float, default `3.0`): shared steepness/asymptote parameter for both curves

**Mechanic:** every `FixedUpdate`, `RealBatteryLoadMaster` counts `n` = the number of enabled batteries (`BatteryDisabled == false`) with `CrateScale != "false"` on the vessel, then scales each participating battery's `Crate` for that tick only (never persisted — the nominal value is restored right after). Both curves are neutral (`n=1` → no change):

- `"add"` — saturating curve: `m(n) = 1 + (f-1)·(n-1)/(n-1+f)`. Per-cell C-rate approaches `f`× as `n` grows; total vessel throughput approaches `f×n×Crate` (linear, not quadratic).
- `"reduce"` — hyperbolic curve: `m(n) = f/(n-1+f)`. Per-cell C-rate decays smoothly toward 0 as `n` grows, with no hard floor.

Use `"add"` for chemistries meant to act like linked high-power cells that should get *more* capable in groups, within a cap (RealBattery's own QET and VRFB chemistries both use this). Use `"reduce"` for the opposite design intent — e.g. simulating shared/limited infrastructure where more parallel taps means less contribution per tap.

`CrateScaleFactor` controls how aggressive the effect is: higher = higher ceiling for `add` / slower decay for `reduce`; lower = the curve saturates (or decays) sooner. The default `3.0` is what QET and VRFB use — no cfg override needed unless you want a stronger or weaker effect.

---

### Auxiliary Resource Flows (RESOURCE_EXTRA)

`RESOURCE_EXTRA` lets a chemistry tie an additional resource consumption or production to a battery's charge/discharge activity — e.g. a fuel-cell-style battery that consumes Hydrogen while discharging, or one that vents a byproduct gas while charging. It's fully optional and not currently used by any built-in RealBattery or RealBatteryExpansion chemistry: it exists as an extension point for third-party chemistry designers.

Add one or more `RESOURCE_EXTRA` sub-nodes inside `REALBATTERY_CHEMISTRY` (or inline inside the part's `RealBattery` MODULE block, for one-off inline chemistries — both paths share the same parser):

```
RESOURCE_EXTRA
{
   name = Hydrogen // resource to consume/produce
   ratio = 0.5 // resource units per unit of StoredCharge actually converted
   mode = discharge // "charge" | "discharge" — which operation this entry is active during
   type = input // "input" | "output"
}
```

**Behavior:**
- Multiple `RESOURCE_EXTRA` nodes are allowed per chemistry.
- **Inputs are pre-flight gated**: if any active input can't be covered by the vessel's connected resources for the planned transfer this tick, the entire tick's charge/discharge is skipped atomically — no partial EC/SC movement. The battery simply idles until the input is available again, instead of half-transferring.
- **Outputs are not gated** — if tanks are full or unreachable, the excess is silently dumped, same as stock KSP resource production.
- Resource requests use each resource's own default flow mode, so crossfeed/decoupler settings are respected: a resource stranded on a non-communicating stage reads as unavailable for input purposes.
- With **Kerbalism** installed, `RESOURCE_EXTRA` flows run through Kerbalism's resource system on loaded vessels, but are **not simulated on unloaded vessels** (see [Kerbalism](#kerbalism) below).

<p align="right"><a href="#top">↑ Back to top</a></p>

---

## Thermal Simulation and SystemHeat

_SystemHeat_ is **not a hard dependency**. Players can choose between the stock thermal system and _SystemHeat_ in the difficulty settings. When _SystemHeat_ is active, a built-in _Module Manager_ patch automatically adds `ModuleSystemHeat` to every battery-enabled part. When disabled, heat is applied directly to the part's stock thermal model. No manual edits are required either way.

The patch runs in `:AFTER[zzz_RealBattery]` and applies to every part that has a `RealBattery` module and an `RBbaseVolume` key, including parts picked up by the generic catch-all patches. The module it adds has `moduleID = ModuleSystemHeatRealBattery`; RealBattery always drives that one, even if another mod adds a second `ModuleSystemHeat` to the same part. RealBattery switches it off on its own (out of the heat loop, part menu section hidden) on a **No battery** subtype and when _SystemHeat_ integration or the thermal simulation is disabled.

Under _SystemHeat_, batteries get passive cooling (radiation plus convection in an atmosphere), capped at the heat they produce themselves and applied only once the loop has reached its nominal temperature; `cryo` chemistries are excluded. Its effective area is derived from `RBbaseVolume`.

### Global tuning (REALBATTERY_TUNING)

A few empirically calibrated constants can be overridden without recompiling, through an optional global `REALBATTERY_TUNING` node placed in any `.cfg` under `GameData`. The node is read once at the main menu; a missing node or key falls back to the default shown here. If several nodes exist, the last one read wins.

```
REALBATTERY_TUNING
{
   cryoWasteHeatPerL = 0.00002   // Cryo Waste Heat Mode: SystemHeat flux per litre of RBbaseVolume
   passiveAreaFactor = 0.06      // passive cooling: area = factor x (volume in m3)^(2/3)
   passiveEmissivity = 0.1       // passive cooling: emissivity of that area (radiative term only)
}
```

| Key | Default | Effect |
|---|---|---|
| `cryoWasteHeatPerL` | `0.00002` | Waste heat that a `cryo` battery sends to its loop in _Cryo Waste Heat Mode_, per litre of `RBbaseVolume` (a 1200 L SMES gives about 24 W). Calibrated against CryoTanks. |
| `passiveAreaFactor` | `0.06` | Effective area of passive cooling, for both radiation and convection: a 200 L battery gets about 0.02 m². Raise it for more cooling in an atmosphere. |
| `passiveEmissivity` | `0.1` | Emissivity used by the radiative term only. Raise it (up to 1) for more passive cooling in vacuum. |

All three only matter with _SystemHeat_ installed and in use.

For more information about _SystemHeat_, see its [official Wiki](https://github.com/post-kerbin-mining-corporation/SystemHeat/wiki).

<p align="right"><a href="#top">↑ Back to top</a></p>

---

## Adding battery support to a part

All stock parts and many from popular mods are already configured. An automatic fallback patch also assigns a plausible battery configuration to any part that hasn't been explicitly defined. This section explains how to write your own patches.

### Volume calculation

_RealBattery_ uses **volume** to determine how much of each battery type can fit in a part. The base volume is derived from the part's original `Electric Charge` capacity using a conversion factor of 0.3:

```
RBbaseVolume = #$/RESOURCE[ElectricCharge]/maxAmount$
@RBbaseVolume *= 0.3
```

This variable is then used throughout the patch to compute resource amounts, mass, and cost.

### Single chemistry (no B9PartSwitch)

If a part should only have **one fixed chemistry**, you define the resource amounts and the `RealBattery` module directly. This approach has two variants depending on whether you use `ChemistryID` or inline parameters.

#### Using ChemistryID (recommended)

This is the simplest approach — reference a built-in chemistry by ID and let the database handle the rest:

```
@PART[myPart]
{
    RBbaseVolume = #$/RESOURCE[ElectricCharge]/maxAmount$
    @RBbaseVolume *= 0.3

    @mass = 0
    @cost = 0

    @RESOURCE[ElectricCharge]
    {
        @maxAmount = #$../RBbaseVolume$
        @maxAmount *= 0.8          // from B9_TANK_TYPE Li_ion
        @amount = #$../RBbaseVolume$
        @amount *= 0.8
    }
    RESOURCE
    {
        name = StoredCharge
        maxAmount = #$../RBbaseVolume$
        @maxAmount *= 0.2          // from B9_TANK_TYPE Li_ion
        amount = #$../RBbaseVolume$
        @amount *= 0.2
    }

    MODULE
    {
        name = RealBattery
        ChemistryID = Li_ion
    }
}
```

The `unitsPerVolume` values for EC and SC come from the matching `B9_TANK_TYPE` (in this case, `Li_ion`). For standalone battery parts, also set `mass` and `cost` using the tank type's `tankMass` and `tankCost` multiplied by `RBbaseVolume`.

#### Using inline parameters

Inline parameters are still a valid alternative when you want to create a **unique chemistry variant for a single part** without adding a new `REALBATTERY_CHEMISTRY` node. This is what the official _RealBattery_ patches do for some _Bluedog Design Bureau_ parts (e.g. Redstone's Hg-Zn and AIMP's Ag-Cd batteries, which are historically accurate chemistries not worth adding to the global database).

In this case, omit `ChemistryID` and specify all parameters directly:

```
MODULE
{
    name = RealBattery
    BatteryTypeDisplayName = Hg-Zn
    title = Mercury-Zinc
    descriptionSummary = <b>C-rate:</b> 0.5C\n<b>Thermal loss:</b> 30% (T° max: 420 K)\n<b>Self-discharge:</b> 2.5%/day\n<#FF0000>Not rechargeable</color>
    descriptionDetail = Mercury-zinc batteries deliver an exceptionally flat discharge voltage, making them a preferred choice where output stability matters more than cycle life. Widely used in early space programs before environmental concerns made them largely obsolete. Still reliable. Still mercurial.

    HighEClevel         = 2
    LowEClevel          = 0.90
    Crate               = 0.5

    CycleDurability     = 1
    SelfDischargeRate   = 0.025
    EvaRefurbishEnabled = true
    EVAminLevel         = 1
    SparePartsPerKWh    = 5

    ThermalLoss         = 0.3
    TempOptimal         = 350
    TempOverheat        = 420
    TempRunaway         = 520
    RunawayHeatFactor   = 1.5

    FixedOutput         = false
    BatteryStaged       = false
    KeepWarmMode        = false
    TempKeepWarmLo      = 500
    TempKeepWarmHi      = 600
    SelfRunaway         = false
    RunawayBaseChance   = 0.0
    LifeDecay           = false
    InfiniteCycles      = false

    ChargeEfficiencyCurve
    {
        key = 0.0 0.0
        key = 1.0 0.0
    }
}
```

### Multiple chemistries (B9PartSwitch)

To offer multiple battery variants on the same part, you add a `ModuleB9PartSwitch` module with `SUBTYPE` blocks. **When using B9PartSwitch, it is strongly recommended to use `ChemistryID`** rather than inline parameters, because inline parameters must be repeated in full inside every `SUBTYPE/DATA` node — the `MODULE[RealBattery]` block and all `SUBTYPE/DATA` nodes must use the same syntax.

#### Base patch structure

The base patch adds the resources (with placeholder values from the first/default subtype), the `RealBattery` module, and the `ModuleB9PartSwitch` module:

```
@PART[myBattery]
{
    RBbaseVolume = #$/RESOURCE[ElectricCharge]/maxAmount$
    @RBbaseVolume *= 0.3

    @mass = 0
    @cost = 0

    @RESOURCE[ElectricCharge]
    {
        @maxAmount = #$../RBbaseVolume$
        @maxAmount *= 0.8
        @amount = #$../RBbaseVolume$
        @amount *= 0.8
    }
    RESOURCE
    {
        name = StoredCharge
        maxAmount = #$../RBbaseVolume$
        @maxAmount *= 0.2
        amount = #$../RBbaseVolume$
        @amount *= 0.2
    }

    MODULE
    {
        name = RealBattery
        ChemistryID = Li_ion
        EVAupgrade  = SSB
    }

    MODULE
    {
        name = ModuleB9PartSwitch
        moduleID = batterySwitch
        uiGroupName = RealBatteryInfo            // setting uiGroup allows the B9PS selector to stay inside the "Battery Manager" group in the PAW
        uiGroupDisplayName = #LOC_RB_PAWgroup
        switcherDescription = #LOC_RB_batterySwitcherDescription
        switcherDescriptionPlural = #LOC_RB_batterySwitcherDescriptionPlural
        baseVolume = #$../RBbaseVolume$

        SUBTYPE
        {
            name = Li_ion
            title = #LOC_RB_title_Li_ion
            descriptionSummary = #LOC_RB_descSum_Li_ion
            descriptionDetail = #LOC_RB_descDet_Li_ion
            tankType = Li_ion
            // upgradeRequired = RB_UpgradeLiIon // omit on the default subtype
            defaultSubtypePriority = 9
            MODULE
            {
                IDENTIFIER
                {
                    name = RealBattery
                }
                DATA
                {
                    ChemistryID = Li_ion
                    EVAupgrade  = SSB
                }
            }
        }

        SUBTYPE
        {
            name = SSB
            title = #LOC_RB_title_SSB
            descriptionSummary = #LOC_RB_descSum_SSB
            descriptionDetail = #LOC_RB_descDet_SSB
            tankType = SSB
            upgradeRequired = RB_UpgradeSSB
            defaultSubtypePriority = 12
            MODULE
            {
                IDENTIFIER
                {
                    name = RealBattery
                }
                DATA
                {
                    ChemistryID = SSB
                    EVAupgrade  = none
                }
            }
        }
    }
}
```

#### Key rules for subtypes

- **The first/default subtype should not have `upgradeRequired`**, otherwise no battery will be available until the tech is unlocked.
- **`SUBTYPE name` must match the `ChemistryID`** used in the `DATA` block. This convention is enforced throughout all official _RealBattery_ patches and is required for the EVA upgrade system to work correctly. Since v3.4.5, `ChemistryID` is also saved with the vessel; when loading a save made with an older version, RealBattery recovers it from the part's prefab or, failing that, from the current B9PS subtype name, which only works if the two match.
- **`defaultSubtypePriority`** controls which subtype B9PS selects automatically. Higher value = preferred. Use the same priority values as the official patches for consistency.
- **`tankType`** must reference a matching `B9_TANK_TYPE`. All built-in tank types are defined in `B9TankTypes.cfg`.
- The full library of copyable `SUBTYPE` blocks is available in `library.md`.
- **A `NoBattery` subtype is added automatically** to crewed parts and command parts whose switch has `moduleID = batterySwitch` (patch `RB_Generic_NoBattery.cfg`, in `:AFTER[zzz_RealBattery]`). It has no `tankType` and sets `moduleActive = false` on the `RealBattery` module. You don't need to add it yourself; use the same `moduleID` in your patches to get it.

#### EVA upgrade chain
 
The `EVAupgrade` field in each `SUBTYPE/DATA` block defines the **next chemistry tier** that an engineer can upgrade to during EVA. It forms a one-way chain: e.g. `PbAc → NiCd → Li_ion → SSB → none`.
 
```
// PbAc can be upgraded to NiCd
DATA
{
    ChemistryID = PbAc
    EVAupgrade = NiCd
}
 
// NiCd can be upgraded to Li_ion
DATA
{
    ChemistryID = NiCd
    EVAupgrade = Li_ion
}
 
// Li_ion can be upgraded to SSB
DATA
{
    ChemistryID = Li_ion
    EVAupgrade = SSB
}
 
// SSB is the end of the chain
DATA
{
    ChemistryID = SSB
    EVAupgrade = none
}
```
 
Important details:
 
- **`EVAupgrade` is the only field that must remain inline** in each `SUBTYPE/DATA` block: it is not part of `REALBATTERY_CHEMISTRY` and cannot be moved to the chemistry database. This is by design: the upgrade chain is a property of the _part's subtype list_, not of the chemistry itself, because different parts may offer different upgrade paths.
- **`EVAupgrade` must be set explicitly to `"none"`** on subtypes that should not offer an upgrade. B9PartSwitch does not reset `DATA` fields that are absent from a subtype block. If omitted, the value from the previous subtype persists, which can cause unexpected upgrade paths.
- The target subtype's **`upgradeRequired`** field (a native B9PS field) is automatically checked: the upgrade is blocked if the player hasn't researched the required tech node.
- The **SpareParts cost** for an upgrade is calculated from the _target_ chemistry's `SparePartsPerKWh` multiplied by the battery's current SC capacity.
- The **engineer level** requirement comes from the _target_ chemistry's `EVAminLevel`.

<p align="right"><a href="#top">↑ Back to top</a></p>
---
 
## Creating a new battery chemistry

_RealBattery_ includes many real and speculative chemistries. If you want to create your own, you have two options.

### Option 1: Chemistry database entry (recommended)

Create a `REALBATTERY_CHEMISTRY` node in any `.cfg` file under `GameData/`. The module discovers chemistry nodes globally via `GameDatabase.Instance.GetConfigNodes()`, so you do not need to edit core _RealBattery_ files. The `ChemistryID` must be unique.

```
REALBATTERY_CHEMISTRY
{
    ChemistryID = MyCustomChem
    displayName = My Custom Battery

    HighEClevel         = 0.95
    LowEClevel          = 0.90
    Crate               = 1.5

    CycleDurability     = 2000
    SelfDischargeRate   = 0.005
    EvaRefurbishEnabled = true
    SparePartsPerKWh    = 8
    EVAminLevel         = 0

    ThermalLoss         = 0.10
    TempOptimal         = 300
    TempOverheat        = 400
    TempRunaway         = 500
    RunawayHeatFactor   = 0

    FixedOutput         = false
    BatteryStaged       = false
    KeepWarmMode        = false
    TempKeepWarmLo      = 500 // placeholder if KeepWarmMode = false
    TempKeepWarmHi      = 600 // placeholder if KeepWarmMode = false
    SelfRunaway         = false
    RunawayBaseChance   = 0.0
    LifeDecay           = false
    InfiniteCycles      = false

    ChargeEfficiencyCurve
    {
        key = 0.0 0.80
        key = 0.5 0.90
        key = 1.0 0.80
    }
}
```

You must also define a matching `B9_TANK_TYPE` if the chemistry will be used as a B9PartSwitch subtype:

```
B9_TANK_TYPE
{
    name = MyCustomChem
    primaryColor = #336699
    secondaryColor = #AACCEE

    tankMass = 0.003           // tons per liter
    tankCost = 10              // funds per liter

    RESOURCE
    {
        name = ElectricCharge
        unitsPerVolume = 1.0   // kW per liter
    }
    RESOURCE
    {
        name = StoredCharge
        unitsPerVolume = 0.25  // kWh per liter
    }
}
```

For more details on `B9_TANK_TYPE`, see the [official B9PartSwitch documentation](https://github.com/blowfishpro/B9PartSwitch/wiki).

### Option 2: Inline parameters only

If your custom chemistry is a one-off variant for a single part and does not need to be reusable across multiple parts or subtypes, you can define all parameters inline in the `MODULE[RealBattery]` block without creating a `REALBATTERY_CHEMISTRY` entry. See the [single chemistry with inline parameters](#using-inline-parameters) example above.

### Balancing calculator

The **[RealBattery Balancer](https://rjoande.github.io/RealBattery/)** turns real-world battery specs (for example from Wikipedia) into a balanced _RealBattery_ chemistry. It proposes energy, mass, power, cost and the other parameters so that the new chemistry fits the progression of the existing ones, and it generates the `REALBATTERY_CHEMISTRY`, `B9_TANK_TYPE`, `SUBTYPE`, `PARTUPGRADE` and localization blocks, ready to copy or to download as a single `.cfg`.

Its laws are fitted on the current _RealBattery_ configs against nine commercial chemistries: energy per volume stays at about 0.3× the real-world value, while energy per mass grows faster than in reality, so low-tech chemistries are penalized more. Every proposed value can be rounded and adjusted by hand before export.

Note that _SystemHeat_ is highly responsive; it is recommended to set a relatively high `TempOverheat` and leave a wide gap (at least 50–100 K) between `TempOverheat` and `TempRunaway`.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

## Integrating from code

### Reading power data (RealBatteryPowerLedger)

A vessel that draws power through the normal KSP resource system (`Part.RequestResource` on `ElectricCharge`) already works with _RealBattery_, with no integration code: the batteries cover any deficit on the vessel every physics tick.

`RealBatteryPowerLedger` is for the cases that live loop can't reach: mods that keep their own energy accounting while a vessel is unloaded (e.g. a rover autopilot), or that want to display vessel-wide battery data. It is a **reporting** contract, not a command one: you can read capacity, stored energy, net rate and time to depletion, and report energy your mod has already consumed; you can't ask RealBattery to hand energy over on demand. Everything is in plain `ElectricCharge` units.

- Current version: **ContractVersion 5** (additive only: methods from earlier versions never change). Version 5 adds `…Unloaded` methods to read and use stored energy on unloaded vessels, for mods that consume power in the background (e.g. life support).
- No compile-time reference to `RealBattery.dll` is needed: copy [`RealBatteryPowerLedgerWrapper.cs`](https://github.com/Rjoande/RealBattery/blob/master/source/RealBatteryPowerLedgerWrapper.cs) into your mod, call `Init()` once, then use its static methods. They return `0.0` when RealBattery isn't installed.
- Full method reference and rules: [`RealBatteryPowerLedger.md`](https://github.com/Rjoande/RealBattery/blob/master/source/RealBatteryPowerLedger.md).

### Kerbalism

When [Kerbalism](https://github.com/Kerbalism/Kerbalism) is installed (v3.4.5 and later), _RealBattery_ hands its batteries over to Kerbalism's resource simulation. What this means for other mods:

- `ElectricCharge` delivered or absorbed by the batteries goes through Kerbalism, under the broker name **`RealBattery`**.
- `StoredCharge` is kept **out of** Kerbalism's resource cache (its flow is disabled on every battery part): don't treat it as a flowing resource or try to draw from it.
- Unloaded vessels are simulated by Kerbalism through RealBattery's `BackgroundUpdate` hook. RealBattery's own background estimate is off, so the ledger's time-to-empty methods return no estimate (`NaN`) in this mode.
- `RESOURCE_EXTRA` flows and Deep-space protection are not applied on unloaded vessels.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

## Opting a part out of RealBattery (RB_ignore)

Sometimes a part has `ElectricCharge` but must never be converted into a RealBattery, typically because it's conceptually a generator/reactor rather than an energy-storage device, and it doesn't happen to carry any of the stock modules the built-in filters already recognize (`ModuleEnginesFX`, `ModuleGenerator`, `ModuleResourceConverter`, `ModuleSystemHeatFissionReactor`, `ModuleCommand`).

For these cases, add the `RB_ignore` marker module to the part in a patch that runs **before** RealBattery's own patches — `:FIRST[RealBattery]` is the simplest reliable choice:

```
@PART[myPartName]:FIRST[RealBattery]
{
   MODULE
   {
      name = RB_ignore
   }
}
```

Every patch shipped with RealBattery (the stock/mod-support patches and the three generic catch-alls) checks `!MODULE[RB_ignore]` before adding a battery, so a marked part is always skipped. This replaces the old manual workaround of adding a dummy `RealBattery` module and then removing it in an `:AFTER[...]` pass; you no longer need to do that.

If you list multiple parts, use `|` (OR) between names rather than `,` — inside a `@PART[...]` name list `,` is also OR in ModuleManager, but `|` is the explicit form and avoids any ambiguity if the list is later merged with other conditions.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

## Migrating from v2.x patches

### For third-party mod authors

If you distribute _RealBattery_ compatibility patches in your mod, the recommended migration path is:

1. Replace all inline chemistry parameters in `SUBTYPE/DATA` nodes with a single `ChemistryID` field pointing to the matching built-in chemistry.
2. In the base `MODULE[RealBattery]` block, keep only `ChemistryID` (and possibly add `EVAupgrade` if using B9PS); all other parameters can be removed.
3. If you were using a custom chemistry that doesn't match any built-in ID, either create a `REALBATTERY_CHEMISTRY` node in your mod's configs, or keep using inline parameters.

Patches that still use the v2.x inline syntax will continue to work without changes — the fallback mechanism is not deprecated.

### Legacy Configs package

For end users who have installed third-party mods with v2.x-era patches, the optional **RealBattery Legacy Configs** package provides compatibility shims that ensure those patches continue to work correctly. It is no longer shipped with current releases: the last available copy is `RealBattery_v3LegacyConfigs.zip`, attached to the [v3.0.0 release](https://github.com/Rjoande/RealBattery/releases/tag/v3.0.0). See the included `HOW_TO_INSTALL.txt` for installation instructions.

<p align="right"><a href="#top">↑ Back to top</a></p>
