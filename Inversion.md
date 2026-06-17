<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/fe75268bb28b40ef89979d0ec2c54497.jpg"><br>
# Description 📄<br>
**COMMAND GRAVITY! Armed with guns and a Gravlink, Davis Russell will learn to master the fundamental forces of gravity to find his daughter and save the world.**<br>
# Tools 🔧<br>
⛔

# Local/Online Multiplayer 🎮
    Split-Screen?             ❔
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  🟠 Tested locally.
    Local Servers Only?       ❌
    Systemlink Working?       ✅
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Crashing after 2nd level and can't progress.**<br>
Use a [save file](https://github.com/user-attachments/files/26935480/savegame_file.zip) to bypass it for now but this could also happen in other parts of the game.

### Recommended Settings 🔧
    query_occlusion_sample_lower_threshold = 1
    query_occlusion_sample_upper_threshold = 2
    (Fixes unoccluded light sources.)

    readback_resolve = "fast"
    query_occlusion_querybatch_range = 64
    (Fixes flickering textures.)

    vsync = false
    framerate_limit = 0
    (Unlocks the FPS.)