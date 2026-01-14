<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/c8d78b45fa50313f2cb4e6089139acb3.png"><br>
# Description 📄<br>
**Lead not only aerial combat units but also naval and ground combat units to victory. Massive conflicts unfold on a “living battlefield” integrated by the “Dynamic Operation System” where up to six independent aerial, ground, and naval battles can break out at once as allies and enemies clash in real-time.**<br>
# Tools 🔧<br>
⛔

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ⚠️ local only.
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Cutscene and Audio are broken.**<br>
Having high FPS breaks them, limiting the game to 60 or 30 FPS fixes it.

### Recommended Settings 🔧
    use_new_decoder = "new"
    use_dedicated_xma_thread = false
    (Fixes audio stuff for the most part)

    ac6_ground_fix = true
    (Fixes the ground textures being black.)

    framerate_limit = 120
    (Caps the FPS to 60)

    vsync = false
    framerate_limit = 0
    (Unlocks FPS)