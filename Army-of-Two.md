<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/4ad9f5add488c97992ec7730571850b7.png"><br>
# Description 📄<br>
**The game is centered upon two mercenaries fighting through war, political turmoil, and a conspiracy from 1993 to 2009. Focusing on cooperative strategies, Army of Two's main feature is the necessity to use coordinated teamwork to accomplish the game's goals. While the game is meant to be played with another human as a partner, a "Partner Artificial Intelligence" (PAI) is also included and programmed to follow the player's strategies. Dependence on a partner (whether human or PAI) is so pronounced that most objectives are impossible to complete without it.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[USA Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/454107F8%20-%20Army%20of%20Two%20(USA).patch.toml)<br>
[USA Title Update 2](https://github.com/xenia-canary/game-patches/blob/main/patches/454107F8%20-%20Army%20of%20Two%20(USA)(TU2).patch.toml)<br>
[Europe Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/4541084C%20-%20Army%20of%20Two%20(Europe).patch.toml)<br>
[Europe Title Update 2](https://github.com/xenia-canary/game-patches/blob/main/patches/4541084C%20-%20Army%20of%20Two%20(Europe)(TU2).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Black Shading issue.**<br>
Use the `PATCHES` provided.

### Recommended Settings 🔧
    clear_memory_page_state = true
    (Fixes the warped graphics in game.)

    internal_display_resolution = 4
    (Fixes the black shading on characters.)

    query_occlusion_fake_sample_count = 1
    (Fixes the lights shining through the walls.)

    readback_resolve = true
    (Fixes the bright bloom at the cost of performance.)