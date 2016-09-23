## How to include LibReputationData-1.0 in your addon

LibReputationData-1.0 can be either embedded or used as a stand-alone library.

### Stand-alone

Make sure you add LibReputationData-1.0 to the `##OptionalDeps` field in your addon's ToC.

### Embedded

#### Using the WoWAce repository system:
1. Add the following under externals in your .pkgmeta file:
  ```
  libs/LibStub:
    url: svn://svn.wowace.com/wow/libstub/mainline/trunk
    tag: latest
  libs/CallbackHandler-1.0:
    url: svn://svn.wowace.com/wow/callbackhandler/mainline/trunk/CallbackHandler-1.0
    tag: latest
  libs/LibReputationData-1.0:
    url: git://git.wowace.com/wow/libreputationdata-1-0/mainline.git
    tag: latest
  ```

2. Add the following in your addon's ToC file:
  ```
  ## OptionalDeps: LibReputationData-1.0

  #@no-lib-strip@
  libs\LibStub\LibStub.lua
  libs\CallbackHandler-1.0\CallbackHandler-1.0.lua
  libs\LibReputationData-1.0\LibReputationData-1.0.lua
  #@end-no-lib-strip@
  ```

#### Otherwise:  
1. get a copy of LibStub.lua, CallbackHandler.lua and LibReputationData-1.0.lua and place them in your addons folder.  
2. make sure LibStub.lua and CallbackHandler-1.0.lua are loaded prior to LibReputationData-1.0.lua.  

## How to use:

Simple example:
```lua
local name, addon = ...
local LRD = LibStub("LibReputationData-1.0")

-- Note: Your addon should usually always hook this and not assume there's any faction info until it's fired
function addon:FACTION_LOADED()
    local index, data = LRD:GetReputationInfo() -- Get's watched faction
    if index then
       print(index, data.name)
    end
end

function addon:REPUTATION_CHANGED(message, factionIndex, amount)
    local index, data = LRD:GetReputationInfo(factionIndex)
    print(index == factionIndex, data.name)
end

LRD.RegisterCallback(addon, "REPUTATION_CHANGED")
LRD.RegisterCallback(addon, "REPUTATION_CHANGED")
LRD:ForceUpdate() -- Will make LibReputationData go grab factions at the earliest possible time and eventually fire a FACTION_LOADED when it does.
```

Please read the [API](API), [Events](Events) and [Data structure](Data-structure) documentation for further details.