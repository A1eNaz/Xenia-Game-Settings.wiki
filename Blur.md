<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/af7bfda169753ac14f7181f598f57d4e.png"><br>
# Description 📄<br>
**The gameplay in Blur is centered on vehicular combat. The game tracks present eight different powerups that the cars can pick up. Each car can carry a maximum of three powerups at any given time, that they can then switch and activate at will, or discard.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/41560845%20-%20Blur.patch.toml)<br>
[Title Update 2](https://github.com/xenia-canary/game-patches/blob/main/patches/41560845%20-%20Blur%20(TU2).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ❌
    Match with Others?        ✅
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ✅
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Bright bloom issue.**<br>
set `readback_resolve` to `"fast"`.

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes the missing music but results in buzzing instead.)

    readback_resolve = "fast"
    (Fixes the bright bloom and pictures from photo mode at the cost of performance.)

    framerate_limit = 120
    (Caps the FPS to 60.)

    controller_hotkeys = true
    (Turn off Readback_Resolve with A + Guide Button after a few seconds.)