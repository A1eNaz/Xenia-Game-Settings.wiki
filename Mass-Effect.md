<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/425b39bda3156cf22e7ddd3d33e9a496.png"><br>
# Description 📄<br>
**As Commander Shepard, you lead an elite squad on a heroic, action-packed adventure throughout the galaxy. Discover the imminent danger from an ancient threat and battle the traitorous Saren and his deadly army to save civilization. The fate of all life depends on your actions!**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/4D5307E8%20-%20Mass%20Effect.patch.toml)<br>
[Base Version (Japan)](https://github.com/xenia-canary/game-patches/blob/main/patches/4D5307E8%20-%20Mass%20Effect%20(Japan).patch.toml)<br>
[USA Rev 1](https://github.com/xenia-canary/game-patches/blob/main/patches/4D5307E8%20-%20Mass%20Effect%20(USA%20Rev%201).patch.toml)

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
Use the `PATCHES` provided or check the recommended settings.

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes missing or broken audio.)

    window_offset_in_edram = false
    xenos_sample_positions = true
    (Fixes the MSAA tiling issues.)

    occlusion_query = "strict"
    (fixes unoccluded lens flares.)

    readback_memexport = false
    (Improves performance.)

    framerate_limit = 120
    (Caps the FPS to 60.)

    depth_bias_shader_offset = true
    (Fixes the 2D decals.)