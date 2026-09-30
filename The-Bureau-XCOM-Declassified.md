<img align="right" width="267" height="400" src="https://raw.githubusercontent.com/A1eNaz/Xenia-Game-Settings/refs/heads/main/Pics/Covers/The%20Bureau%20XCOM%20Declassified.png"><br>
# Description 📄<br>
**The year is 1962. JFK is President and the Cold War has the nation gripped by fear – but a far more powerful and insidious enemy than communism is threatening America. Known only to a select few, a top-secret government unit called The Bureau begins investigating and concealing a series of mysterious attacks by an otherworldly enemy. As special agent William Carter, call the shots, pull the trigger and lead your squad in a gripping third-person tactical shooter set within a high-stakes, covert war to defend humanity. The Bureau’s mission is clear – survive, adapt and overcome the enemy threat to protect the citizens from the truth.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/545407DD%20-%20The%20Bureau%20XCOM%20Declassified.patch.toml)<br>
[Title Update 1](https://github.com/xenia-canary/game-patches/blob/main/patches/545407DD%20-%20The%20Bureau%20XCOM%20Declassified%20(TU1).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❔
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **lights rendering through the walls.**<br>
Use the `PATCHES` to fix it.

### Recommended Settings 🔧
    readback_memexport = false
    (Improves performance.)

    occlusion_query = "fast"
    (Prevents unoccluded lens flares.)

    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes missing or broken audio.)

    readback_resolve = "full"
    (Fixes the save data image, could reduce performance but not thoroughly tested.)

    cl = "-nostartupmovies"
    (Skips intro.)