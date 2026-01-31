<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/dcb88e77b00e85321d39b4e4097c1107.jpg"><br>
# Description 📄<br>
**A test subject wakes up in a scientific facility controlled by artificial intelligence, isolated from humans, and must navigate through various test chambers to escape, with the help of the only instrument she has- a portal gun.**<br>
# Tools 🔧<br>
`PLUGINS/TOOLS`<br>
[Mousehook](https://github.com/marinesciencedude/xenia-canary-mousehook/releases)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
None afaik

### Recommended Settings 🔧
    cl = "-dvd -game portal"
    (Boots the game)

    cl = "-dvd -game portal +fps_max 0"
    (Boots the game and unlocks the FPS)

    clear_memory_page_state = true
    (Fixes warped graphics in game.)

    readback_resolve = "fast"
    (Fixes the garbled text)

    render_target_path_d3d12 = "rov"
    (Fixes the lighting)

    break_on_unimplemented_instructions = false
    (Stops the game from crashing)

    query_occlusion_sample_lower_threshold = 0
    query_occlusion_sample_upper_threshold = 0
    (stops the lights rendering through the walls)