<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/a86cc0b404ab003e0badb9ed96b55ace.png"><br>
# Description 📄<br>
**In the game, players take part in illegal street races across Most Wanted's setting, utilizing a variety of licensed real-world cars that can be upgraded and customized with new parts while contending with the involvement of the police in their efforts to impede the player.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/454107D9%20-%20Need%20for%20Speed%20Most%20Wanted%20(2005).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Bright bloom issue.**<br>
Either turn off post processing with `patches` or turn on `d3d12_readback_resolve`<br>
* **Audio cuts on some races.**<br>
no fixes even with new decoder atm, best way to prevent this for now is disabling SFX and car SFX in the settings of the game.

### Recommended Settings 🔧
    vsync = false
    framerate_limit = 0
    (Unlocks FPS)

    enable_host_guest_stack_synchronization = false
    (+4% FPS increase)

    internal_display_resolution = 2-5
    (+20% FPS increase)

    use_dedicated_xma_thread = false
    use_new_decoder = true
    (Fixes audio stuff for the most part but not fully)

    d3d12_readback_resolve = true
    (Fixes the bright bloom at the cost of performance)