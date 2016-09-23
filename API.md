#####`:ForceUpdate()`
Forces a complete scan of all known factions.

---
#####`:GetWatchedFaction()`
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
#####`:GetReputationInfo(factionID)`
Returns the data available for the requested faction. If `factionID` is omitted, the data for the currently watched faction is returned.
  1. `factionID` (*number* or *nil*) - the passed `factionID` or the factionID of the watched faction
  2. `data` (*table*) - as in `factions[factionID]` (see [Data structure](./Data-structure))

---
#####`:GetNumObtainedReputations()`
Returns the number of known reputations.
  1. `numObtained` (*number*)