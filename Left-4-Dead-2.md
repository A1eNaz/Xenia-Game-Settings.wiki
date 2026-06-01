<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/248fc45afe6980b6b520b592ff9de696.jpg"><br>
# Description 📄<br>
**You'll play as one of four new survivors armed with a wide and devastating array of classic and upgraded weapons. In addition to firearms, you'll also get a chance to take out some aggression on infected with a variety of carnage-creating melee weapons, from chainsaws to axes and even the deadly frying pan. You'll be putting these weapons to the test against (or playing as in Versus) three horrific and formidable new Special Infected. You'll also encounter five new uncommon common infected, including the terrifying Mudmen.**<br>
# Tools 🔧<br>
`PLUGINS/TOOLS`<br>
[Mousehook](https://github.com/marinesciencedude/xenia-canary-mousehook/releases)<br>
[Unlock FPS](https://raw.githubusercontent.com/A1eNaz/Xenia-Game-Settings/main/Game%20FIles/L4D2%20Unlock%20FPS.zip)

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ✅
    Local Servers Only?       ❌
    Systemlink Working?       ✅
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Stages set during dark are darker compared to real hardware.**<br>
No fixes for it unfortunately.<br>

### Recommended Settings 🔧
    readback_resolve = "full"
    (Fixes the garbled text.)

    break_on_unimplemented_instructions = false
    (Stops the game from crashing.)

    cl = "+mat_motion_blur_percent_of_screen_max 0 +fps_max 0"
    (Removes motion blur and uncaps the menu FPS.)

    gamma_render_target_as_unorm16 = false
    occlusion_query_sample_count_saturation = 0.7
    (fixes the gamma and lighting accuracy.)

    occlusion_query = "fast" or "strict"
    (fixes lighting and unoccluded lens flares.)

    cl = "-novid"
    (Skips intro.)