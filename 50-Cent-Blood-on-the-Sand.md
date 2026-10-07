<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/10147600afa70393739bd5655789e13d.png"><br>
# Description 📄<br>
**Play as 50 Cent, the world's biggest hip-hop star, in this fast-paced action shooter! You and the G-Unit will battle across two war-torn countries to collect your payday and exact your revenge on those who have crossed you.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/5451083B%20-%2050%20Cent%20Blood%20on%20the%20Sand.patch.toml)<br>

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ❌
    Local Servers Only?       ✅
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Black Shading issues.**<br>
Use the `PATCHES` provided or check the recommended settings.

### Recommended Settings 🔧
    depth_bias_shader_offset = true
    (Fixes the decals.)

    window_offset_in_edram = false
    xenos_sample_positions = true
    (Fixes the MSAA tiling issues.)

    readback_memexport = false
    (Improves performance.)