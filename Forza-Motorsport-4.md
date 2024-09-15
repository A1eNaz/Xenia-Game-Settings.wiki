<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/9a63f4454e35bdf050ec61f764f2a72d.jpg"><br>
<img align="left" width="48" height="48" src="https://cdn2.steamgriddb.com/icon/f78ff70e70cdf2e13ce970fada856eba/32/48x48.png"><br><br>
# Tools<br>
`PLUGINS/TOOLS`<br>
[2022 Build](https://raw.githubusercontent.com/joever2022/test/main/xenia_canary.exe)<br>
[Project Forza Plus](https://www.reddit.com/r/ProjectForzaPlus/comments/11a4qus/welcome_to_the_project_forza_plus_sub/)<br>
[Shadow Road Fix](https://raw.githubusercontent.com/A1eNaz/Xenia-Game-Settings/main/Game%20FIles/FM4%20Shadow%20Road%20Fix.zip)

# Online Support
    Can Connect?        No
    Match with others?  No
    Local servers only? No
    Systemlink Working? No
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues
* Game crashing after a few races<br>
Use the 2022 build but may have a few issues.

### Recommended Settings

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
