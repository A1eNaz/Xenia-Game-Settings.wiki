<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/b271042deee6c05270d5acb12775e928.png"><br>
# Description 📄<br>
**Unreal Tournament 3 marks the return of the world's premiere first-person shooter. Unreal Tournament 3 unleashes the full power of Unreal Engine 3, taking graphics, gameplay, and challenge to a whole new level. Players engage in intense battles with other human players online, or against Unreal artificial intelligence that sets the industry standard. With the most powerful futuristic weapons and vehicles available, this is FPS action at its best!**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/4D5707DB%20-%20Unreal%20Tournament%203.patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ❌
    Local Servers Only?       🟡 not tested with public servers.
    Systemlink Working?       ✅
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Black Shading issues.**<br>
Use the `PATCHES` provided or check the recommended settings.

### Recommended Settings 🔧
    readback_memexport = false
    (Improves performance.)

    window_offset_in_edram = false
    xenos_sample_positions = true
    (Fixes the MSAA tiling issues.)