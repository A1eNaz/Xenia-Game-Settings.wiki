<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/ed2778e8d8cc95fc48592e71a3341841.png"><br>
# Description 📄<br>
**The world was at peace...or so it seemed. Who was to know such darkness lay in wait? The powers of the Remnants slowly began to change the world's balance. A rift slowly formed between those who ruled and those who obeyed. This was the dawning of a new era — an era of countless frays that would be brought upon the world by those enslaved by their own lust for power. A thousand years later, the journey of one young man begins.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/535107DA%20-%20The%20Last%20Remnant.patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Black Shading issues.**<br>
Use the `PATCHES` provided or check the recommended settings.<br>
* **UI/Menus too fast.**<br>
Having Unlocked FPS causes this issue.

### Recommended Settings 🔧
    vsync = false
    framerate_limit = 0
    (Unlocks FPS.)

    window_offset_in_edram = false
    xenos_sample_positions = true
    (Fixes the MSAA tiling issues.)

    readback_memexport = false
    (Improves performance.)