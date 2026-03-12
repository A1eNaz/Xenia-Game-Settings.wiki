<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/e652d45ea3178f6c3b465daa32a9e71f.png"><br>
# Description 📄<br>
**What begins as a simple rescue mission becomes the battleground of a new war as alien invaders swarm over a North Korean island chain. Armed with a powerful Nanosuit, become invisible to stalk enemy patrols, or boost your strength to lay waste to vehicles. An advanced AI controls your enemies, so play smart. One wrong move out here could be your last.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/45410968%20-%20Crysis.patch.toml)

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