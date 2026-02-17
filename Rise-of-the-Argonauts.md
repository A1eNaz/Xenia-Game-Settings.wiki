<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/3e233646283eeca441c1bb02625bf98a.png"><br>
# Description 📄<br>
**As the King of Iolcus, Jason had everything a prosperous kingdom, the respect of his peers, and a beautiful fiancé. When she was killed on their wedding day, he vowed to do anything to restore her life. Now, in order to accomplish this heroic feat Jason must seek out the Golden Fleece -- and with the help of Greek mythology's greatest heroes -- set sail on the most epic voyage of all.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/434D07DE%20-%20Rise%20of%20the%20Argonauts.patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Black Shading issue.**<br>
 Use the `PATCHES` provided or the `display_resolution setting`.

### Recommended Settings 🔧
    readback_memexport = false
    (Improves performance.)

    internal_display_resolution = 5
    (Fixes the black shading.)

    cl = "-nostartupmovies"
    (Skips intro.)

    time_scalar = 2
    (Prevents the game from crashing due to timing issues.)