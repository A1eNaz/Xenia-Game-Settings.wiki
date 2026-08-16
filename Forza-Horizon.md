<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/c43043335d711ee1590cfcba87ed0009.jpg"><br>
# Description 📄<br>
**Forza Horizon focuses specifically on casual street racing, rather than professionally on race tracks, as it takes place on a map of temporarily closed public roads. The open-world map that players can explore is based on the U.S. state of Colorado.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/4D5309C9%20-%20Forza%20Horizon.patch.toml)<br>
[Title Update 4](https://github.com/xenia-canary/game-patches/blob/main/patches/4D5309C9%20-%20Forza%20Horizon%20(TU4).patch.toml)<br>
[E3 Demo](https://github.com/xenia-canary/game-patches/blob/main/patches/4D5309C9%20-%20Forza%20Horizon%20(E3%20Demo).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Garage and crowd speed are fast.**<br>
having high fps breaks it, limiting fps to 30 fixes it<br>
* **Rainbow/flickering bright colors.**<br>
Cap the FPS to 30/60, Press F5 and do not upscale the resolution.

### Recommended Settings 🔧
    mount_cache = true
    (Stops the game from crashing when starting a race.)

    readback_resolve = "full"
    (Fixes designs and thumbnails of cars at the cost of performance.)

    occlusion_query = "fast" or "strict"
    (fixes unoccluded lens flares.)

    controller_hotkeys = true
    (Turn off Readback_Resolve with A + Guide Button when the car thumbnails work.)

    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes audio stuff.)

    clear_memory_page_state = true
    (Fixes warped graphics in game.)

    framerate_limit = 120
    (Caps the FPS to 60.)

    vsync = false
    framerate_limit = 0
    (Unlocks FPS.)

    gpu_allow_invalid_fetch_constants = true
    (Fixes missing mirrors.)