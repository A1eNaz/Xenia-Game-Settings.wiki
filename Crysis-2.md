<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/01b0a736edebbeb4d272d3836ccca896.png"><br>
# Description 📄<br>
**The world has been ravaged by a series of climatic disasters and society is on the verge of breakdown. Now the aliens have returned with an invasion force bent on nothing less than the total annihilation of mankind. One supersoldier wielding the Nanosuit 2, will make the last stand to save humanity.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/454108E3%20-%20Crysis%202.patch.toml)<br>
[Title Update 4](https://github.com/xenia-canary/game-patches/blob/main/patches/454108E3%20-%20Crysis%202%20(TU4).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Game is very dark.**<br>
Even with the recommended settings, it's still `not worth playing this game on Xenia for now.`

### Recommended Settings 🔧
    gpu_allow_invalid_fetch_constants = true
    (Fixes transparency effects.)

    disable_context_promotion = true
    (Fixes animations.)

    readback_resolve = "full"
    (Fixes the textures.)

    clear_memory_page_state = true
    (Fixes warped graphics in game.)