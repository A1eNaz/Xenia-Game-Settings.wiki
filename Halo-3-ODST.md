<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/d9389446a1913d57dc4a62bb3115aacd.png"><br>
# Description 📄<br>
**experience the events preceding Halo 3 through the eyes of Orbital Drop Shock Troopers (ODST) as they return to familiar ground and attempt to uncover the motivations behind the Covenant’s invasion of New Mombasa. Isolated and vulnerable, use stealth and precision to survive the dangers of the Covenant occupation in a gripping new take on combat in the Halo universe.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/4D530877%20-%20Halo%203%20ODST.patch.toml)<br>
[Netplay Patch](https://github.com/AdrianCassar/Xenia-WebServices/blob/main/patches/4D530877%20-%20Halo%203%20ODST.patch.toml)<br><br>
`PLUGINS/TOOLS`<br>
[Mouse & Keyboard](https://github.com/marinesciencedude/xenia-canary-mousehook/releases)

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ❌
    Match with Others?        ✅
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ⚠️ Servers required. (Netplay Patch required)
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **In some cutscenes, the music volume behaves strangely.**<br>
* **Flickering decals while the player is moving.**<br>
no fixes for these issues atm.

### Recommended Settings 🔧
    mount_cache = false
    (Game will be stuck in a black screen if it's set to true)

    readback_resolve = "full"
    (fixes the brightness/gamma.)

    occlusion_query = "fast" or "strict"
    (fixes unoccluded lens flares.)

    protect_zero = false
    (Stops the crashing in the menu.)