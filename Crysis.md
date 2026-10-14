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
* **Mid mission checkpoints are not reliable, loading into them through the "Resume Game" option in the main menu might result in infinite loading.**<br>
No fixes atm, best option is to play the whole chapter through.<br>
* **Level geometry will erratically pop in and out when loading the next chapter via gameplay progression.**<br>
Return to the menu and load the aforementioned chapter.<br>
* **Some levels experience excessive bloom and/or brightness.**<br>
* **In-game music will sometimes cut off abruptly.**<br>
No fixes atm.

### Recommended Settings 🔧
    gpu_allow_invalid_fetch_constants = true
    (Fixes transparency effects.)

    readback_memexport = true
    (Fixes vertex explosions.)