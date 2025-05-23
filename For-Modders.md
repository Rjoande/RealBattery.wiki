# ⚠️ This section is not up-to-date

The `RealBattery` module uses internal logic to simulate realistic battery behavior. However, key parameters can be configured via `.cfg` files using the `MODULE:RealBattery`.

For the script to function properly, the part must include a `RealBattery` module and the `StoredCharge` resource (defined in the **[Community Resource Pack](https://github.com/UmbraSpaceIndustries/CommunityResourcePack/releases)**, which is therefore a dependency). While ElectricCharge (EC) and StoredCharge (SC) are calculated automatically at vessel launch, defining them directly in the part config ensures a more accurate preview in the VAB.

## `part.mass` vs `BatteryMass`

Earlier versions of RealBattery used the part’s mass to calculate energy capacity and power. However, in KSP, batteries work more like tanks with a fixed volume, storing different amounts of energy based on resource density.

_RealBattery Recharged_ reflects this by calculating **battery volume** from the stock ElectricCharge capacity, and deriving **part mass** accordingly based on the chosen chemistry’s energy and power densities. This allows switching battery types within the same part while preserving physical plausibility. Some chemistries—like Nickel-Hydrogen—are extremely lightweight, while others are dense and heavy.

For internal batteries within complex parts (like probe cores or command pods), the part's full mass is **not** used. Instead, you can assign a dedicated `BatteryMass` and set `IsInternalBattery = true`. See below for details.



## RealBattery Module Parameters

| Field | Description |
|:---|:---|
| `BatteryTypeDisplayName` | UI display name, e.g. `"Lead-acid"`, `"NiCd"` |
| `PowerDensity`        | Power density in kW/ton; defines EC buffer and charge/discharge rate (EC/s per ton) |
| `EnergyDensity`       | Energy density in kWh/ton; defines total StoredCharge per ton |
| `HighEClevel`         | If total **vessel** EC rises above this threshold, battery charges from EC. If greater than 1, it makes a primary (non rechargeable) battery |
| `LowEClevel`          | If total **vessel** EC drops below this threshold, battery discharges to EC |
| `ChargeEfficiencyCurve` | FloatCurve that controls actual charge power; allows modeling of non-rechargeable (primary) batteries |
| `IsInternalBattery`   | *(Optional)* If `true`, uses `BatteryMass` instead of full `part.mass` for calculations. Use for parts like command pods. |
| `BatteryMass`         | *(Optional)* Used only if `IsInternalBattery = true`; sets internal battery mass (in tons) for EC and SC calculations |

### Example of ChargeEfficiencyCurve
Sample `ChargeEfficiencyCurve`: efficiency increases up to 70% at 50% charge, then gradually decreases to 50% at full capacity.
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

Sample `ChargeEfficiencyCurve` for a **primary (non-rechargeable) battery**: efficiency is zero at all charge levels, effectively disabling recharging - best combined with something like `HighEClevel = 2`.
```
ChargeEfficiencyCurve
{
   key = 0.0 0.00
   key = 1.0 0.00
}
```


# Adding custom batteries to a mod/part 

RealBattery includes a **ModuleManager** patch that automatically adds a `RealBattery` module to all parts containing EC (e.g., batteries, probe cores, service modules). This includes most modded parts as well.

If your custom part is not explicitly configured/patched, it will receive a default chemistry and behavior from the RealBattery's patch system.


## Adding a single battery type

1. **Add the `StoredCharge` resource**. It must be in the part’s main RESOURCE block for the system to work. Amounts can be just `0`, since it will be overwritten by the script to the proper value.
```
RESOURCE
{
   name = StoredCharge
   maxAmount = 0
   amount = 0
}
```

2. **Add a `RealBattery` module**, using either a default or custom battery type as described above.
```
MODULE
{
   name = RealBattery
   BatteryTypeDisplayName = Jeb's NiCd
   PowerDensity = 150
   EnergyDensity = 30
   HighEClevel = 0.95
   LowEClevel = 0.90
   ChargeEfficiencyCurve
   {
      key = 0.0 0.70
      key = 0.5 0.75
      key = 0.9 0.80
      key = 1.0 0.65
   }
}
```

3. If the part is not a dedicated battery (e.g., a command pod), set `IsInternalBattery = true` and define `BatteryMass` (in tons).
```
MODULE
{
   ...
   IsInternalBattery = true
   BatteryMass = 0.1
}
```

## Adding multiple battery variants via B9PartSwitch

1. Follow the steps above to define the default configuration.

2. Add a `B9PartSwitch` module.
```
MODULE
{
   name = ModuleB9PartSwitch
   moduleID = batterySwitch
   switcherDescription = Battery Type
   switcherDescriptionPlural = Battery Types
   baseVolume = 10
}
```

3. Define the first `SUBTYPE`, matching the `RealBattery` chemistry. Include `tankType`.
```
SUBTYPE
{
   name = myBattery1
   title = Jeb's Nickel-Cadmium Battery
   tankType = NiCd
}
```
4. For each additional `SUBTYPE`, include custom `IDENTIFIER` and `DATA` blocks with the appropriate parameters. Optionally, include `upgradeRequired`.
```
SUBTYPE
{
   name = myBattery2
   title = Jeb's Lithium-ion Battery
   tankType = Li_ion
   upgradeRequired = RB_UpgradeLiIon
   MODULE
   {
      IDENTIFIER
      {
         name = RealBattery
      }
      DATA
      {
         BatteryTypeDisplayName = Jeb's Lithium
         PowerDensity = 600
         EnergyDensity = 200
         ChargeEfficiencyCurve
         {
            key = 0.0 0.80
            key = 0.3 0.85
            key = 0.6 0.90
            key = 0.85 0.85
            key = 1.0 0.80
         }
      }
   }
}
```
5. If you create new battery chemistries, define new `tankType` entries as well.



> **Note**: The RealBattery distribution includes a full set of templates (`RealBattery`, `SUBTYPE`, `tankType`, and `UPGRADE`) ready to copy into your own mod or use as examples to build custom setups.


