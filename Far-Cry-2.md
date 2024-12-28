<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/64afb346ce729c37acd43dcabd7648e6.png"><br>
# Description 📄<br>
**You are a gun for hire, trapped in a war-torn African state, stricken with malaria and forced to make deals with corrupt warlords on both sides of the conflict in order to make this country your home.**<br>
# Tools 🔧<br>
⛔

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ✅
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ✅ No servers required.
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Bouncing NPC glitch.**<br>
FPS higher than 90 causes this, it's recommended to play on 60 instead.

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    use_new_decoder = true
    (Fixes missing or broken audio.)

    vsync = false
    framerate_limit = 0
    (Unlocks FPS)

    framerate_limit = 120
    (Caps the FPS to 60)

    d3d12_readback_resolve = true
    (Fixes the bright bloom and generates the save thumbnail at the cost of performance)

    scribble_heap = true
    (Fixes the bright bloom)

    clear_memory_page_state = true
    (Fixes warped graphics in game)