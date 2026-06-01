<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/374d0ee164c2197c4976ebe31b9f6269.jpg"><br>
# Description 📄<br>
**Set in the immediate aftermath of the zombie apocalypse, L4D's survival co-op mode lets you blast a path through the infected in four unique “movies,” guiding your survivors across the rooftops of an abandoned metropolis, through rural ghost towns and pitch-black forests in your quest to escape a devastated Ground Zero crawling with infected enemies. Each "movie" is comprised of five large maps, and can be played by one to four human players, with an emphasis on team-based strategy and objectives.**<br>
# Tools 🔧<br>
`PLUGINS/TOOLS`<br>
[Mousehook](https://github.com/marinesciencedude/xenia-canary-mousehook/releases)<br>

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
    cl = "-dvd"
    (Boots the game)

    readback_resolve = "full"
    (Fixes the garbled text.)

    break_on_unimplemented_instructions = false
    (Stops the game from crashing.)

    gamma_render_target_as_unorm16 = false
    occlusion_query_sample_count_saturation = 0.7
    (fixes the gamma and lighting accuracy.)

    occlusion_query = "fast" or "strict"
    (fixes lighting and unoccluded lens flares.)