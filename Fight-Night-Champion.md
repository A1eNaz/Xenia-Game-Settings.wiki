<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/ab3c42259b393fa11e2f4cf0142bab8b.png"><br>
# Description 📄<br>
**The story follows the career of Andre Bishop, a talented boxer, who is forced to overcome great setbacks including a prison sentence and a corrupt fight promoter.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/45410915%20-%20Fight%20Night%20Champion%20(TU0).patch.toml)<br>
[Title Update 1](https://github.com/xenia-canary/game-patches/blob/main/patches/45410915%20-%20Fight%20Night%20Champion%20(TU1).patch.toml)<br>
[Title Update 2](https://github.com/xenia-canary/game-patches/blob/main/patches/45410915%20-%20Fight%20Night%20Champion%20(TU2).patch.toml)<br>

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki

# Known issues ⚠️
* **Game hangs during the EA logo.**<br>
Having DLC installed with the game fixes this issue.<br>
* **Bare Knuckles is missing.**<br>
Use the `Netplay Build` and set `license_mask to -1.`

### Recommended Settings 🔧
    mount_cache = true
    mount_scratch = true
    (Needed for instant replays.)

    vsync = false
    framerate_limit = 0
    (Unlocks FPS with the patch.)

    clear_memory_page_state = true
    (Fixes warped graphics ingame.)

    apu_max_queued_frames = 8
    (Stops the audio delay.)

    readback_resolve = "full"
    (Fixes the textures.)