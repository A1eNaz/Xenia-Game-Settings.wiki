<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/9fc58509b8580ed54ea5baa80e1a8ff1.png"><br>
# Description 📄<br>
**No escape from Arkham City… the sprawling super-prison in the heart of Gotham City, home to its most violent thugs and infamous super villains. With the lives of the innocent at stake, only one man can save them and bring justice to the streets of Gotham City… The Batman.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[GOTY Edition](https://github.com/xenia-canary/game-patches/blob/main/patches/57520802%20-%20Batman%20Arkham%20City%20GOTY.patch.toml)<br>
[Title Update 6](https://github.com/xenia-canary/game-patches/blob/main/patches/57520802%20-%20Batman%20Arkham%20City%20(TU6).patch.toml)<br><br>
`PLUGINS/TOOLS`<br>
[Arkham City GOTY Fixes](https://raw.githubusercontent.com/A1eNaz/Xenia-Game-Settings/refs/heads/main/Game%20FIles/Arkham%20City%20GOTY%20Fixes.zip)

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
Check the recommended settings.

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes missing or broken audio.)

    window_offset_in_edram = false
    xenos_sample_positions = true
    (Fixes the MSAA tiling issues.)

    async_shader_compilation = false
    (Fixes rendering issues.)

    occlusion_query = "strict"
    (fixes unoccluded lens flares.)

    readback_memexport = false
    (Improves performance.)

    framerate_limit = 120
    (Caps the FPS to 60)