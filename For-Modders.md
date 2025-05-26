# ⚠️ This section is not up-to-date

The `RealBattery` module uses internal logic to simulate realistic battery behavior. However, key parameters can be configured via `.cfg` files using the `MODULE:RealBattery`.

For the script to function properly, a part must include a `RealBattery` module along with both `ElectricCharge` (EC) and `StoredCharge` (SC) resources.
StoredCharge is defined by the [Community Resource Pack](https://github.com/UmbraSpaceIndustries/CommunityResourcePack/releases), which is therefore a required dependency. Values for EC and SC can be set to 0, but **both resources must still be present**. If either is missing, the game will throw a fatal error on load.
A fallback was included in earlier versions of the mod, but was temporarily removed to resolve conflicts with B9PartSwitch. It will likely be reintroduced in future updates.

## Battery Volume

Earlier versions of RealBattery used the part’s mass to calculate energy capacity and power. However, in KSP, batteries work more like tanks with a fixed volume, storing different amounts of energy based on resource density. _RealBattery Recharged_ reflects this by calculating **battery volume** from the stock ElectricCharge capacity, and deriving **tank volume** accordingly based on the chosen chemistry’s energy and power densities. This allows switching battery types within the same part while preserving physical plausibility. Some chemistries — like Nickel-Hydrogen — are extremely lightweight, while others are dense and heavy.

## RealBattery Module Parameters

| Field | Type | Description |
|:---|:---|:---|
| `BatteryTypeDisplayName` | `string` | Localized display name for the battery subtype shown in the UI (e.g., "Lead-acid", "NiCd"). Use of `#LOC` tags is supported and recommended for localization. |
| `HighEClevel`         | `float` | Threshold ratio (0–1) above which the battery begins to charge from the vessel's EC pool. Values >1 disable charging, effectively making the battery primary (non-rechargeable). |
| `LowEClevel`          | `float` | Threshold ratio (0–1) below which the battery begins to discharge into the vessel's EC pool. |
| `Crating` | `float` | Defines the maximum continuous charge/discharge rate as a multiple of the battery’s total capacity. For example, 1.0 means the battery can be fully charged or discharged in one hour, 2.0 in half an hour, and so on. |
| `SelfDischargeRate` | `float` | Percentage of SOC (State of Charge) lost per day due to passive self-discharge. Expected range: 0–1. |
| `CycleDurability` | `int` | Number of full charge/discharge cycles after which battery performance degrades below 80% of nominal capacity. |
| `ThermalLoss` | `float` | Fraction of EC per second (during charge or discharge) converted into heat. Expected range: 0–1. |
| `ChargeEfficiencyCurve` | `FloatCurve` | Defines the battery’s charging efficiency based on its current state of charge (SOC). Input: SOC (0–1), Output: charge rate multiplier (0–1). Setting all output values to 0 disables charging, simulating a primary (non-rechargeable) battery. |

> **Note:** `SelfDischargeRate`, `CycleDurability` and `ThermalLoss` are not yet functional in the current version of the mod. They are already included in the configuration files and descriptions in preparation for future updates, but they do not yet influence in-game behavior.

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


# Adding a Real Battery to a mod/part 

RealBattery includes a **ModuleManager** patch that automatically adds a `RealBattery` module to all parts containing EC (e.g., batteries, probe cores, service modules). This includes most modded parts as well. If your custom part is not explicitly configured/patched, it will receive a default chemistry and behavior from the RealBattery's patch system. The following sections explain how to manually configure a part to use one or more of RealBattery’s default battery types, and how to define a brand new battery type from scratch for advanced customization.


## Adding a single battery type

1. **Add the `StoredCharge` resource**. It must be in the part’s main RESOURCE block for the system to work. Amounts can be just `0`, since it will be overwritten by the script to the proper value. However, it 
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


