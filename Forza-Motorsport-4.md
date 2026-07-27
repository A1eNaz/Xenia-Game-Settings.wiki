<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/9a63f4454e35bdf050ec61f764f2a72d.jpg"><br>
# Description 📄<br>
**The definitive racing game of 2011, Forza Motorsport 4 brings together genre-defining, controller-based racing, the power and freedom of Kinect, and content from leading brands like Top Gear to create an automotive experience unlike anything before it.**<br>
# Tools 🔧<br>
`PLUGINS/TOOLS`<br>
[Project Forza Plus](https://www.reddit.com/r/ProjectForzaPlus/comments/11a4qus/welcome_to_the_project_forza_plus_sub/)<br>
[Shadow Road Fix](https://raw.githubusercontent.com/A1eNaz/Xenia-Game-Settings/main/Game%20FIles/FM4%20Shadow%20Road%20Fix.zip)

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
None afaik

### Recommended Settings 🔧
    mount_cache = true
    (Stops the game from crashing when starting a race.)

    occlusion_query = "fast" or "strict"
    (fixes unoccluded lens flares.)

    readback_resolve = "full"
    resolve_check_number_format = true
    (Fixes road textures when used in combination. Fast readback can also be used to fix roads, but full readback is needed for car thumbnails.)

    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes audio stuff.)

    vsync = false
    framerate_limit = 0
    (Unlocks FPS.)

    gpu_allow_invalid_fetch_constants = true
    (Fixes missing mirrors.)