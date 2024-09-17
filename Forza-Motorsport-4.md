<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/9a63f4454e35bdf050ec61f764f2a72d.jpg"><br>
# Description 📄<br>
**The definitive racing game of 2011, Forza Motorsport 4 brings together genre-defining, controller-based racing, the power and freedom of Kinect, and content from leading brands like Top Gear to create an automotive experience unlike anything before it.**<br>
# Tools 🔧<br>
`PLUGINS/TOOLS`<br>
[2022 Build](https://raw.githubusercontent.com/joever2022/test/main/xenia_canary.exe)<br>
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
* **Game crashing after a few races.**<br>
Use the 2022 build but may have a few issues.

### Recommended Settings 🔧

    mount_cache = true
    (Stops the game from crashing when starting a race)

    query_occlusion_fake_sample_count = -1
    (stops the lights rendering through the walls)

    d3d12_readback_resolve = true
    (Fixes road texture and thumbnails of cars)

    use_new_decoder = true
    use_dedicated_xma_thread = false
    (Fixes audio stuff)

    vsync = false
    framerate_limit = 0
    (Unlocks FPS)

    gpu_allow_invalid_fetch_constants = true
    (Fixes missing mirrors)
