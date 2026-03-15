<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/17fa24a1f9bbbb9f645c74a209e33254.png"><br>
# Description 📄<br>
**TRON: Evolution is an immersive action game set on the digital grid. Explore TRON’s cities using free running and battle a dictator’s seemingly unstoppable army as the powerful System Monitor.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/425607ED%20-%20Tron%20Evolution.patch.toml)<br>
[Title Update 1](https://github.com/xenia-canary/game-patches/blob/main/patches/425607ED%20-%20Tron%20Evolution%20(TU1).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen              ✅
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ❌
    Local Servers Only?       🟡 not tested with public servers.
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Unoccluded Flares.**<br>
Use the `PATCHES` to fix it.

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Prevents softlocks.)

    readback_memexport = false
    (Improves performance.)

    cl = "-nostartupmovies"
    (Skips intro videos.)