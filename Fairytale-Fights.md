<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/be115ac70f4dc8a37702e132ca6e5ec4.png"><br>
# Description 📄<br>
**Using the Unreal Engine 3 like you've never seen it, Fairytale Fights takes popular characters and tales from the pantheon of well known fairytales and turns them on their heads as players must fight their way through hordes of enemies on a quest to restore their own personal honor and re-establish peace in the land of fairytales. Inspired by twisted cartoons like Happy Tree Friends and Itchy and Scratchy, and featuring a wildly colorful and distinct art style, players can cooperatively complete quests in the single-player storyline or compete in chaotic multiplayer battle with up to 4 players online or offline.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/504307D1%20-%20Fairytale%20Fights.patch.toml)<br>
[Title Update 1](https://github.com/xenia-canary/game-patches/blob/main/patches/504307D1%20-%20Fairytale%20Fights%20(TU1).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen              ✅
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ❌
    Local Servers Only?       🟡 not tested with public servers.
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Game has broken MSAA.**<br>
Use the `PATCHES` to fix it.

### Recommended Settings 🔧
    cl = "-nostartupmovies"
    (Skips intro videos.)

    readback_memexport = false
    (Improves performance.)