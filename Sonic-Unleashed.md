<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/3a5be3468b0063e4938f965e07da530a.png"><br>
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
* **Game audio abruptly breaks.**<br>
Having high FPS breaks it, limiting the game to 60 or 30 FPS fixes it.<br>
* **Game is blinding white at times.**<br>
Use `draw_resolution_scale_x = 1` & `draw_resolution_scale_y = 1`.<br>
* **Visual bugs with the Werehog's furs.**<br>
It's a rendering issue with NVIDIA which means there are no fixes unfortunately.<br>
[unless you use a mod to disable or lower the fur for it.]

### Recommended Settings 🔧
    gpu = "vulkan"
    (Stops the crashing for the most part)

    apu_max_queued_frames = 8
    (Stops the audio delay.)

    d3d12_allow_variable_refresh_rate_and_tearing = false
    (Fixes the screen tearing, ONLY IF YOU ARE HAVING ISSUES WITH IT.)

    clear_memory_page_state = true
    (Fixes the warped graphics in game.)