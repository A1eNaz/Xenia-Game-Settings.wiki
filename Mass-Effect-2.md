<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/f56766ef62b1d6867e6ace4bfc82c82e.png"><br>
# Description 📄<br>
**Are you prepared to lose everything to save the galaxy? You'll need to be, Commander Shepard. It's time to bring together your greatest allies and recruit the galaxy's fighting elite to continue the resistance against the invading Reapers. So steel yourself, because this is an astronomical mission where sacrifices must be made. You'll face tougher choices and new, deadlier enemies. Arm yourself and prepare for an unforgettable intergalactic adventure.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/454108CE%20-%20Mass%20Effect%202.patch.toml)<br>
[Title Update 2](https://github.com/xenia-canary/game-patches/blob/main/patches/454108CE%20-%20Mass%20Effect%202%20(TU2).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Characters have odd black shading on them.**<br>
Use the `PATCHES` to fix it.

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes missing or broken audio.)

    readback_memexport = false
    (Improves performance.)

    window_offset_in_edram = false
    (Fixes the MSAA tiling issues.)

    occlusion_query_sample_count_saturation = 0.85
    occlusion_query = "strict"
    (fixes unoccluded lens flares.)

    framerate_limit = 120
    (Caps the FPS to 60.)

    depth_bias_shader_offset = true
    (Fixes the 2D decals.)