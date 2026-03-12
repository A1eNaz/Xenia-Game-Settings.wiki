<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/b8a09e3368e35ed888526190b3c79d07.png"><br>
# Description 📄<br>
**The fate of the world is in your hands. New and old enemies threaten the peace you worked so hard to achieve 24 years ago. It won't be easy, but your Nanosuit helps you clear a path to victory. Craft a stealthy attack to defeat your opponents quietly, or decimate the enemy with a blaze of brute force. There's no wrong way to save the world.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/4541098E%20-%20Crysis%203.patch.toml)<br>
[Title Update 3](https://github.com/xenia-canary/game-patches/blob/main/patches/4541098E%20-%20Crysis%203%20(TU3).patch.toml)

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