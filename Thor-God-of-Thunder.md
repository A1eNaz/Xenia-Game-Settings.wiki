<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/851b53a3a78d03013ce9aa205f1ee092.png"><br>
# Description 📄<br>
**Command the lightning and the storm as Thor and wield his legendary hammer Mjölnir to save Asgard from legions of titanic enemies in his first standalone video game adventure. Storm across four different Norse worlds, facing monstrous enemies lifted from the pages of the comics while mastering the elemental powers of lightning, thunder and wind to vanquish hordes of deadly foes.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/53450845%20-%20Thor%20God%20of%20Thunder.patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen              ❌
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Black tiling from broken MSAA.**<br>
Use the `PATCHES` to fix it or change the `internal_display_resolution`.

### Recommended Settings 🔧
    cl = "-nostartupmovies"
    (Skips intro videos.)

    readback_memexport = false
    (Improves performance.)

    internal_display_resolution = 5
    (Fixes the black tiling.)