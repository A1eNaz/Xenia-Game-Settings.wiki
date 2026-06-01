<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/0d866018f63b5c0f9b822175e2c5d72c.jpg"><br>
# Description 📄<br>
**In Crackdown, the Agent can use many super-human powers, including enhanced strength, to defeat his enemies. Much like other sandbox games, the player uses melee attacks, guns, and explosives to fight the opposing forces, and can run, climb buildings, jump across rooftops, or use vehicles to navigate the city.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/4D5307DC%20-%20Crackdown%20(TU0).patch.toml)<br>
[Title Update 2](https://github.com/xenia-canary/game-patches/blob/main/patches/4D5307DC%20-%20Crackdown%20(TU2).patch.toml)
<br>

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ✅
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ✅
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **lights rendering through the walls.**<br>
Use the `patches` to fix it.<br>
* **Music is broken.**<br>
Even with new decoder, music isn't fixed.

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes missing or broken audio for the most part.)

    occlusion_query = "fast" or "strict"
    (fixes unoccluded lens flares.)

    readback_resolve = "full"
    (Fixes the bright bloom at the cost of performance.)

    controller_hotkeys = true
    (Turn off Readback_Resolve with A + Guide Button after a few seconds.)