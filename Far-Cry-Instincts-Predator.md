<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/d471049b12be5008078e33c1002776dc.png"><br>
# Description 📄<br>
**Far Cry Instincts Predator™ includes two games in one—all new Far Cry Instincts Predator content, as well as the original Far Cry Instincts™ game.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/555307DC%20-%20Far%20Cry%20Instincts%20Predator.patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Overexposure issue.**<br>
Either set `readback_resolve to "full"` or enable the `Disable Bloom` patch.

### Recommended Settings 🔧
    occlusion_query = "fast" or "strict"
    (Fixes unoccluded lens flares.)

    readback_resolve = "full"
    (Fixes the overexposure.)