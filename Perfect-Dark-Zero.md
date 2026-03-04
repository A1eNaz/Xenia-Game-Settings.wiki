<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/6757c5d828a29b814e9992332f70b2b7.jpg"><br>
# Description 📄<br>
**Perfect Dark Zero is set in an alternate 2020, where a large percentage of the world is controlled by corporations. The most notable of these are dataDyne, headed by Zhang Li, and the Carrington Institute, headed by Daniel Carrington.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/4D5307D3%20-%20Perfect%20Dark%20Zero.patch.toml)<br>
[Title Update 3](https://github.com/xenia-canary/game-patches/blob/main/patches/4D5307D3%20-%20Perfect%20Dark%20Zero%20(TU3).patch.toml)<br>
[Platinum Hits](https://github.com/xenia-canary/game-patches/blob/main/patches/4D5307D3%20-%20Perfect%20Dark%20Zero%20(Platinum%20Hits).patch.toml)<br>

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ✅
    Local Servers Only?       ❌
    Systemlink Working?       ✅
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Choppy Audio.**<br>
Pause the game for ~5 seconds.

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes missing or broken audio.)

    framerate_limit = 120
    (Caps the FPS to 60.)