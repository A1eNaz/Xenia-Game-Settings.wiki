<img align="right" width="267" height="400" src="https://raw.githubusercontent.com/A1eNaz/Xenia-Game-Settings/refs/heads/main/Pics/Covers/Undertow.png"><br>
# Description 📄<br>
**Join up to 16 players in underwater battles for the survival of humanity! Non-stop action ensues through four multiplayer modes and robust 15-level single-player and co-op campaigns, featuring stunning graphics and special effects. Hours of explosive gaming action await you in Undertow's immersive underwater environments with depth charges, missiles, and vehicles.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/58410873%20-%20Undertow.patch.toml)<br>
[Title Update 2](https://github.com/xenia-canary/game-patches/blob/main/patches/58410873%20-%20Undertow%20(TU2).patch.toml)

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