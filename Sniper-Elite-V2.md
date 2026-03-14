<img align="right" width="267" height="400" src="https://shared.steamstatic.com/store_item_assets/steam/apps/63380/library_600x900_2x.jpg?t=1561127109"><br>
# Description 📄<br>
**ONE BULLET CAN CHANGE HISTORY. BERLIN 1945... V2 Rockets with deadly nerve gas are primed to launch. An army of German and Russian soldiers stand in your way. Make every single bullet count or the world dies with you. X-RAY KILL CAM see organs tear and burst, bones and teeth shatter, as your bullet passes through your enemy ADVANCED SNIPER SIMULATION allow for gravity, wind, distance, breathing and more. SNIPER'S CHOICE leave yourself exposed with the easy shot, or decide a more difficult but stealthier approach. CO-OP MULTIPLAYER battle through 4 war-torn online modes**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/464F07E8%20-%20Sniper%20Elite%20V2.patch.toml)<br>
[Title Update 2](https://github.com/xenia-canary/game-patches/blob/main/patches/464F07E8%20-%20Sniper%20Elite%20V2%20(TU2).patch.toml)<br>
[GOTY Edition](https://github.com/xenia-canary/game-patches/blob/main/patches/464F07E8%20-%20Sniper%20Elite%20V2%20(SSE%2C%20GOTY).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ❌
    Local Servers Only?       🟡 not tested with public servers.
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Warped graphics.**<br>
Occasionally needs F5 to clear random garbage, especially if run at unlocked FPS. Clear_mem untested.

### Recommended Settings 🔧
    render_target_path_d3d12 = "rov"
    render_target_path_vulkan = "fsi"
    (Fixes the darkness.)

    vsync = false
    framerate_limit = 0
    (Unlocks the FPS.)