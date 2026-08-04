<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/e3798cedd56de01caaa3ce86e2e2c32b.png"><br>
# Description 📄<br>
**Marvel Comics' greatest superheroes must band together to uncover the mystery behind Doctor Doom's blatant attack on S.H.I.E.L.D. headquarters. Marvel Comics' greatest superheroes must band together to uncover the mystery behind Doctor Doom's blatant attack on S.H.I.E.L.D.**<br>
# Tools 🔧<br>
⛔

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ✅
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Game isn't stable.**<br>
* **Glitchy audio.**<br>
Even with new decoder, audio still becomes glitchy then the game crashes eventually.

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    xma_decoder = "old"
    (Prevents the game from crashing after a bit but music still disappears.)

    clear_memory_page_state = true
    (Fixes warped graphics in game.)

    protect_zero = false
    (Stops the game from crashing.)

    query_occlusion_sample_lower_threshold = -1
    (Stops the lights rendering through the walls.)