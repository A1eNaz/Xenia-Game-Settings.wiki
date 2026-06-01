<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/7c78b12691f2b2a94639b7674eba07e4.png"><br>
# Description 📄<br>
**Players assume the role of Deadpool, a mercenary on a mission to hunt down and capture an evil millionaire. As players traverse enemy strongholds, they use an assortment of melee weapons (swords, sais, giant hammers) and firearms (pistols, machine guns, shotguns) to kill human soldiers and mutant enemies.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/415608EC%20-%20Deadpool.patch.toml)<br><br>
`PLUGINS/TOOLS`<br>
[Deadpool Fixes](https://raw.githubusercontent.com/A1eNaz/Xenia-Game-Settings/refs/heads/main/Game%20FIles/Deadpool%20Fixes.zip)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Game randomly crashes with the new decoder.**<br>
No fixes i know of unfortunately.<br>
* **Physics are broken at high FPS.**<br>
Recommended to cap the game to 60 FPS.<br>
* **Chests are difficult to open.**<br>
Cap the FPS to 30 with RivaTuner.

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes missing or broken audio.)

    occlusion_query = "strict"
    (fixes unoccluded lens flares.)

    readback_memexport = false
    (Improves performance.)