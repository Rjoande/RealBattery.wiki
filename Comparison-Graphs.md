This page collects radar charts that compare the main properties of each battery chemistry available in *RealBattery Recharged*. These graphs are meant as a quick visual reference for players to evaluate strengths and weaknesses at a glance. Note that some battery types are Easter eggs or available only on selected parts.

## How to Read the Graphs
Each axis of the radar chart corresponds to a different property. Values are normalized on a logarithmic scale (10–100) across all chemistries, so absolute differences are not shown directly but relative performance is. All values are intended as _higher = better_:

- **Mass**: energy per tonne (a high value means a _lightweight_ battery for the energy it stores);
- **Cost**: energy per fund;
- **Capacity**: energy per litre of part volume;
- **Power**: discharge power per litre (C-rate × capacity, single cell);
- **Cycles**: cycle life (non-rechargeable cells sit at the minimum, wear-free ones at the maximum);
- **Heat**: how little heat the battery produces while working.

- **Larger area**: better performance across most axes.  
- **Narrow profile**: highly specialized battery with trade-offs.

---

| | | | |
| --- | --- | --- | --- |
| ![Thermal](images/radar/Tbat.png) | ![LeadAcid](images/radar/PbAc.png) | ![NickelCadmium](images/radar/NiCd.png) | ![SilverZinc](images/radar/AgZn.png) |
| | | | |
| ![NickelZinc](images/radar/NiZn.png) | ![NickelHydrogen](images/radar/NiH2.png) | ![KERBA](images/radar/Zebra.png) | ![LithiumIon](images/radar/LiIon.png) |
| | | | |
| ![LithiumPolimer](images/radar/LiPoly.png) | ![Vanadium](images/radar/VRFB.png) | ![Graphene](images/radar/Graphene.png) | ![SolidState](images/radar/SSB.png) |
| | | | |
| ![MagnesiumAntimony](images/radar/LMB.png) | ![SMES](images/radar/SMES.png) | ![Hafnium](images/radar/Hf178.png) | ![Holmium](images/radar/Ho166.png) |
| | | | |
| ![QuantumCells](images/radar/QET.png) | ![SilverOxide](images/radar/AgOx.png) | | |


> \* _**Silver-oxide**_ is the primary (non-rechargeable) counterpart of the _Silver-zinc_ battery: compare the two charts to see the trade-off.

> \*\* _**Nickel-zinc**_ is only available as generic _B9PartSwitch_ subtype on unsupported mods, and for _Universal Storage II_ parts.

> Charts are generated from the battery configs (`Chemistries.cfg`, `B9TankTypes.cfg` and the RealBatteryExpansion configs), per litre of part volume, on a log scale across all chemistries. The underlying numbers and the formula behind each axis are in the [comparison table](https://github.com/Rjoande/RealBattery/blob/master/assets/comparisonTable.md).