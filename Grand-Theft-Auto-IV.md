<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/b9763bdff688a0af26e130bab41feb61.jpg"><br>
# Description 📄<br>
**You play as Niko Bellic, an Eastern European immigrant to Liberty City with a murky, violent past. Hoping to start a new life in a new country, Niko arrives on the docks and is met by his cousin, Roman.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/545407F2%20-%20Grand%20Theft%20Auto%20IV.patch.toml)<br>
[Title Update 8](https://github.com/xenia-canary/game-patches/blob/main/patches/545407F2%20-%20Grand%20Theft%20Auto%20IV%20(TU8).patch.toml)<br><br>

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ✅
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Not able to get in the helicopter during the `The Final Commission.`**<br>
Cap the game to `30FPS` in either `Xenia config` or `RivaTurner`.

### Recommended Settings 🔧
    gpu = "vulkan"
    (Use this when the game crashes when using D3D12, Vegetation becomes blocky tho)

    render_target_path_vulkan = "fsi"
    (Fixes the pitch black areas at the cost of performance.)

    apu_max_queued_frames = 8
    (Stops the audio delay)

    mount_cache = true
    (Adds missing objects in the map.)