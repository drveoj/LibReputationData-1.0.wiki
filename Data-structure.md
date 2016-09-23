The data is laid out as follows:
```lua
factions = {
        name = string, -- name of the faction
        standing = {    
                        id = number, -- current standing ID with the given faction as per the Blizzard API call GetFactionInfo docs
                        name = string -- Name of the standing  (e.g. Hated, Friendly, Neutral etc.)
        }
        min = number, -- The minimum value of the reputation bar at the given standing 
        max = number, -- The maximum value of the reputation bar at the given standing 
        value = number, -- The player's current reputation with the faction 
        isHeader = boolean, -- if the index refers to a faction group header 
        isChild = boolean, -- if the index refers to a faction sub-group header within another group, or to an individual faction within a sub-group
        hasRep = boolean, -- if the index refers to a faction group header whose reputation value should be displayed 
        isActive = boolean, -- if the index refers to an active faction (i.e. not marked inactive in the Reputation Panel)
        factionID = number, -- The unique ID of the faction
        friendID = number -- ID of the friendship (can be nil)
}
```