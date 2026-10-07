<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/4dd7b34753e452d6f8e73d6fc31e79e8.png"><br>
# Description 📄<br>
**Step into ‘the Void’…. A sinister parallel world of hostile aliens, powerful weapons and deep mystery....<br>
Dark Void’s unique combination of jet-pack powered dog-fighting and ground-based combat brings a thrilling new dynamic to video-gaming.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/434307E0%20-%20Dark%20Void.patch.toml)<br>
[Title Update 1](https://github.com/xenia-canary/game-patches/blob/main/patches/434307E0%20-%20Dark%20Void%20(TU1).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Black Shading issues.**<br>
Use the `PATCHES` provided or check the recommended settings.

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Prevents corrupted audio for a little longer before failing.)

    window_offset_in_edram = false
    xenos_sample_positions = true
    (Fixes the MSAA tiling issues.)

    readback_memexport = false
    (Improves performance.)