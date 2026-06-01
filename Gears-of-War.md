<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/def3135d5a2340a672eaa0528ff2a119.jpg"><br>
# Description 📄<br>
**Gears of War, which can be played in single or co-operative play, focuses on a squad of troops who assist in completing a desperate, last-ditch attempt to end a war against a genocidal subterranean enemy, the Locust, and save the remaining human inhabitants of their planet Sera. The game's multiplayer mode allows up to eight players to control characters from one of the two factions in a variety of online game modes. Gameplay features players using cover and strategic fire in order to win battles.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/4D5307D5%20-%20Gears%20of%20War.patch.toml)<br>
[Title Update 5](https://github.com/xenia-canary/game-patches/blob/main/patches/4D5307D5%20-%20Gears%20of%20War%20(TU5).patch.toml)<br><br>
`PLUGINS/TOOLS`<br>
[GOW1 Fixes TU5](https://raw.githubusercontent.com/A1eNaz/Xenia-Game-Settings/refs/heads/main/Game%20FIles/GOW1%20Fixes%20TU5.zip)<br>
[FOV Guide (Base Version)](https://youtu.be/giOPQDMfiKI)<br>
[Mouse & Keyboard](https://github.com/marinesciencedude/xenia-canary-mousehook/releases)

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ✅
    Local Servers Only?       ❌
    Systemlink Working?       ✅
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Black Shading issue.**<br>
Use the `PATCHES` to fix it.

### Recommended Settings 🔧
    vsync = false
    framerate_limit = 0
    (Unlocks FPS)

    query_occlusion_querybatch_range = 256
    occlusion_query = "fake"
    (fixes unoccluded lens flares and flickering textures.)

    readback_memexport = false
    (Improves performance.)

    apu_max_queued_frames = 8
    (Stops audio delay)