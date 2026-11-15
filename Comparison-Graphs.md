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

<p align="center">
  <img src="images/radar/Tbat.png" width="32%" alt="Thermal">
  <img src="images/radar/PbAc.png" width="32%" alt="Lead-acid">
  <img src="images/radar/NiCd.png" width="32%" alt="Nickel-Cadmium">
  <img src="images/radar/NiZn.png" width="32%" alt="Nickel-Zinc">
  <img src="images/radar/AgOx.png" width="32%" alt="Silver-oxide">
  <img src="images/radar/AgZn.png" width="32%" alt="Silver-Zinc">
  <img src="images/radar/NiH2.png" width="32%" alt="Nickel-Hydrogen">
  <img src="images/radar/Zebra.png" width="32%" alt="KERBA">
  <img src="images/radar/LiIon.png" width="32%" alt="Lithium-Ion">
  <img src="images/radar/LiPoly.png" width="32%" alt="Lithium-Polymer">
  <img src="images/radar/Graphene.png" width="32%" alt="Graphene">
  <img src="images/radar/SSB.png" width="32%" alt="Solid-State">
  <img src="images/radar/Hf178.png" width="32%" alt="Hafnium-178m2">
  <img src="images/radar/Ho166.png" width="32%" alt="Holmium-166m">
  <img src="images/radar/LMB.png" width="32%" alt="Magnesium-Antimony">
  <img src="images/radar/QET.png" width="32%" alt="Quantum Cells">
  <img src="images/radar/SMES.png" width="32%" alt="SMES">
  <img src="images/radar/VRFB.png" width="32%" alt="Vanadium Redox Flow">
</p>


> \* _**Silver-oxide**_ is the primary (non-rechargeable) counterpart of the _Silver-zinc_ battery: compare the two charts to see the trade-off.

> \*\* _**Nickel-zinc**_ is only available as generic _B9PartSwitch_ subtype on unsupported mods, and for _Universal Storage II_ parts.

> Charts are generated from the battery configs (`Chemistries.cfg`, `B9TankTypes.cfg` and the RealBatteryExpansion configs), per litre of part volume, on a log scale across all chemistries. The underlying numbers and the formula behind each axis are in the [comparison table](https://github.com/Rjoande/RealBattery/blob/master/assets/comparisonTable.md).