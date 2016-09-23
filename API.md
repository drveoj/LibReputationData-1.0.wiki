#####`:ForceUpdate()`
Forces a complete scan of all known factions.

---
#####`:SetWatchedFaction(factionIndex)`
Sets the watched faction to the specified factionIndex. This is preferred because this then will cause the relevant events to fire. 

---
#####`:GetWatchedFactionIndex()`
Returns the factionIndex of the currently watched faction. 
  1. `factionIndex` (*number* or *nil*)

---
#####`:GetAllFactionsInfo()`
Returns the data for all factions.
  1. `data` (*table*) - as in `factions` (see [Data structure](./Data-structure))

---
#####`:GetAllActiveFactionsInfo()`
Returns the data for all active factions.
  1. `data` (*table*) - as in `factions` (see [Data structure](./Data-structure))

---
#####`:GetReputationInfo(factionIndex)`
Returns the data available for the requested faction. If `factionID` is omitted, the data for the currently watched faction is returned.
  1. `factionIndex` (*number* or *nil*) - the passed `factionIndex` or the factionIndex of the watched faction
  2. `data` (*table*) - as in `factions[factionIndex]` (see [Data structure](./Data-structure))

---
#####`:GetNumObtainedReputations()`
Returns the number of known reputations.
  1. `numObtained` (*number*)