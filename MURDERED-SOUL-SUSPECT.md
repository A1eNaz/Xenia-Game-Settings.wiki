<img align="right" width="267" height="400" src="https://raw.githubusercontent.com/A1eNaz/Xenia-Game-Settings/refs/heads/main/Pics/Covers/MURDERED%20SOUL%20SUSPECT.png"><br>
# Description 📄<br>
**Play as Ronan O’Connor, a Salem police detective with a chequered past, whose life is brought to an untimely end by a brutal killer. Trapped in a limbo world called Dusk, he is unable to find peace until he can bring his killer to justice.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/5351081E%20-%20Murdered%20Soul%20Suspect.patch.toml)<br>
[Title Update 1](https://github.com/xenia-canary/game-patches/blob/main/patches/5351081E%20-%20Murdered%20Soul%20Suspect%20(TU1).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❔
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Can see outlines of distant objects.**<br>
* **lights rendering through the walls.**<br>
Use the `PATCHES` to fix it.

### Recommended Settings 🔧
    readback_memexport = false
    (Improves performance.)

    render_target_path_d3d12 = "rov"
    (Fixes the fog issues.)

    cl = "-nostartupmovies"
    (Skips intro.)