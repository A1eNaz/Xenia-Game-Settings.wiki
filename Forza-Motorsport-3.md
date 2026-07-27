<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/5c9502f388b4863509ed72dc251219a2.jpg"><br>
# Description 📄<br>
**This is a racing simulation game in which players can select and customize real-world cars, speed through realistic tracks, and choose racing events to add to their season calendar. By winning races and setting lap records, players increase their "driver level" and earn credits to buy new cars.**<br>
# Tools 🔧<br>
`PLUGINS/TOOLS`<br>
[Project Forza Plus](https://www.reddit.com/r/ProjectForzaPlus/comments/11a4qus/welcome_to_the_project_forza_plus_sub/)<br>
[Shadow Road Fix](https://raw.githubusercontent.com/A1eNaz/Xenia-Game-Settings/main/Game%20FIles/FM3%20Shadow%20Road%20Fix.zip)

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