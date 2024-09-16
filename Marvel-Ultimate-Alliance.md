<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/e3798cedd56de01caaa3ce86e2e2c32b.png"><br>
<img align="left" width="48" height="48" src="https://raw.githubusercontent.com/A1eNaz/Xenia-Game-Settings/main/Pics/Icons/MUA.png"><br><br>
# Tools<br>
None

# Online Support
    Can Connect?        Yes
    Match with others?  Yes
    Local servers only? No
    Systemlink Working? No
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues
* Game is very unstable on Master.<br>
Play on Canary.

### Recommended Settings
    use_dedicated_xma_thread = false
    use_new_decoder = true
    (Fixes missing or broken audio)

    vsync = false
    framerate_limit = 0
    (Unlocks FPS)

    clear_memory_page_state = true
    (Fixes warped graphics in game)

    protect_zero = false
    (Stops the game from crashing)

    query_occlusion_fake_sample_count = -1
    (stops the lights rendering through the walls)