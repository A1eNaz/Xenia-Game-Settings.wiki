<img align="right" width="267" height="400" src="https://shared.steamstatic.com/store_item_assets/steam/apps/2210/library_600x900_2x.jpg?t=1572894551"><br>
# Description 📄<br>
**In a desperate war for Earth’s survival, against an unrelenting alien enemy, the only way to defeat them is to become one of them. Armed with advanced weaponry and vehicles and aided by an elite squad of marines, you take the battle to the heart of the Strogg home planet and become Earth’s only hope for victory.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/415607D2%20-%20Quake%204.patch.toml)<br>
[Germany Patch](https://github.com/xenia-canary/game-patches/blob/main/patches/415607D7%20-%20Quake%204%20(Germany).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ❌
    Local Servers Only?       🟡 not tested with public servers.
    Systemlink Working?       ✅
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Horrible performance.**<br>
Use the `PATCHES` to fix it or change `cl to "+com_FixedTic 1"`.

### Recommended Settings 🔧
    cl = "+com_FixedTic 1"
    (Fixes the performance.)

    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes the corrupted audio.)

    readback_resolve = "full"
    (Fixes the autosave thumbnail, could reduce performance but not thoroughly tested.)