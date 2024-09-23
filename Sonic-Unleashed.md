<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/b80c0932cb6f7be27c8d37b4c847a8bd.png"><br>
# Description 📄<br>
**Sonic transforms at night,for double the fun - slick and speedy, or wild and powerful!**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/53450812%20-%20Sonic%20Unleashed.patch.toml)<br>
[Title Update 2](https://github.com/xenia-canary/game-patches/blob/main/patches/53450812%20-%20Sonic%20Unleashed%20(TU2).patch.toml)<br><br>
`PLUGINS/TOOLS`<br>
[Mod Manager](https://gamebanana.com/tools/6765)<br>
[SU Fixes (TO BE USED WITH MOD MANAGER)](https://raw.githubusercontent.com/A1eNaz/Xenia-Game-Settings/refs/heads/main/Game%20FIles/SU%20Fixes.rar)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Game randomly crashes after a bit.**<br>
Swap from D3D12 to Vulkan.

### Recommended Settings 🔧
    Play on Title Update 2

    apu_max_queued_frames = 8
    (Stops the audio delay.)

    depth_float24_round to true
    (Fixes the flashbang when blocking.)

    d3d12_allow_variable_refresh_rate_and_tearing = false
    (Fixes the screen tearing.)

    clear_memory_page_state = true
    (Fixes the warped graphics in game.)

    gpu = "vulkan"
    (Stops the crashing for the most part)