<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/537be42935b21c04fac5d9913777f7ee.jpg"><br>
# Description 📄<br>
**In Gears of War 2, the COG continues its fight against the Locust, who are attempting to sink all of the cities on the planet Sera. Sergeant Marcus Fenix leads Delta Squad into the depths of the planet to try to stop the Locust during the assault upon Locust territory. The player controls Fenix in the main mission campaign, with the ability to play cooperatively with a second player controlling Fenix's best friend and fellow Squad member Dominic "Dom" Santiago.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/4D53082D%20-%20Gears%20of%20War%202.patch.toml)<br>
[Title Update 6](https://github.com/xenia-canary/game-patches/blob/main/patches/4D53082D%20-%20Gears%20of%20War%202%20(TU6).patch.toml)<br><br>
`PLUGINS/TOOLS`<br>
[GOW2 Fixes TU6](https://raw.githubusercontent.com/A1eNaz/Xenia-Game-Settings/refs/heads/main/Game%20FIles/GOW2%20Fixes%20TU6.zip)<br>
[FOV Guide (Base Version)](https://youtu.be/giOPQDMfiKI)<br>
[Mouse & Keyboard](https://github.com/marinesciencedude/xenia-canary-mousehook/releases)

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ✅
    Local Servers Only?       ✅
    Systemlink Working?       ✅
https://github.com/AdrianCassar/xenia-canary/wiki

# Known issues ⚠️
* **Black Shading issues.**<br>
Check the recommended settings.

### Recommended Settings 🔧
    vsync = false
    framerate_limit = 0
    (Unlocks FPS.)

    occlusion_query = "strict"
    (fixes unoccluded lens flares.)

    window_offset_in_edram = false
    xenos_sample_positions = true
    (Fixes the MSAA tiling issues.)

    readback_memexport = false
    (Improves performance.)

    cl = "-NoStartupMovies"
    (Skips intro.)