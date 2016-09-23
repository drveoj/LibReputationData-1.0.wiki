The following events can be registered through CallbackHandler-1.0:

##### `"FACTIONS_LOADED"`
fired after all factions have been loaded (i.e. don't depend on them being so until this has fired)

---
##### `"REPUTATION_CHANGED"`
fired after the reputation for a faction has been changed
  1. `factionIndex` (*number*) - index of the faction that the event was fired for
