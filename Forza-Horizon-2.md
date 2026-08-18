<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/100d21da9e5bd58dcc1598cb0c641361.png"><br>
# Description 📄<br>
**This is a racing simulation game in which players compete with real-world cars at the fictional Horizon Festival in Southern Europe. Players can race in various modes (e.g., Circuit, Point-to-Point, Street) to earn skill/experience points and unlock new customizable cars.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/4D530AA4%20-%20Forza%20Horizon%202.patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Stuck in loading screen.**<br>
having high FPS breaks it, limiting the FPS to 30 fixes it.

### Recommended Settings 🔧
    mount_cache = true
    (Stops the game from crashing when starting a race.)

    readback_resolve = "full"
    (Fixes designs and thumbnails of cars at the cost of performance.)

    occlusion_query = "strict"
    (Fixes unoccluded lens flares.)

    controller_hotkeys = true
    (Turn off Readback_Resolve with A + Guide Button when the car thumbnails work.)

    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes audio stuff.)

    vsync = false
    framerate_limit = 0
    (Unlocks FPS.)

    gpu_allow_invalid_fetch_constants = true
    (Fixes missing mirrors.)