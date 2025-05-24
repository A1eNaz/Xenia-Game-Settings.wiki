<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/c255cc8c8622d97196866fd3fb955dce.jpg"><br>
# Description 📄<br>
**When a young street hustler, a retired bank robber and a terrifying psychopath find themselves entangled with some of the most frightening and deranged elements of the criminal underworld, the U.S. government and the entertainment industry, they must pull off a series of dangerous heists to survive in a ruthless city.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Title Update 10](https://github.com/xenia-canary/game-patches/blob/main/patches/545408A7%20-%20Grand%20Theft%20Auto%20V%20(TU10).patch.toml)<br>
[Title Update 18](https://github.com/xenia-canary/game-patches/blob/main/patches/545408A7%20-%20Grand%20Theft%20Auto%20V%20(TU18).patch.toml)<br>
[Title Update 26](https://github.com/xenia-canary/game-patches/blob/main/patches/545408A7%20-%20Grand%20Theft%20Auto%20V%20(TU26).patch.toml)<br>
[Title Update 27](https://github.com/xenia-canary/game-patches/blob/main/patches/545408A7%20-%20Grand%20Theft%20Auto%20V%20(TU27).patch.toml)
<br>
[Beta Video Guide](https://www.youtube.com/watch?v=lzDFW_jNAsQ)<br><br>
`PLUGINS/TOOLS`<br>
[No Water Waves TU 26](https://drive.google.com/file/d/1k8_kUjXRChyzqKlMDoGVKAv3vNGlUfN8/view)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ✅
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Game crashes randomly during missions.**<br>
cannot be fixed unfortunately but maybe old builds of canary don't crash.<br>
* **Game keeps crashing at prologue.**<br>
you need to have a `TU installed.`

### Recommended Settings 🔧
    readback_resolve = true
    (Fixes water transparency, preview of phone camera and reduce shading in dark areas at the cost of performance)

    protect_zero = false
    (to access the beta version of Online)

    query_occlusion_sample_lower_threshold = 1
    (Makes the sunlight invisible for the most part.)

    gpu = vulkan
    render_target_path_vulkan = "FSI"
    (Use Vulkan for missions that have broken thermals, this isn't recommended other than those missions.)

    no_discard_stencil_in_transfer_pipelines
    (Breaks fog but lowers GPU load and improves FPS by about 5-10% if GPU limited, this won't work on AMD GPUs.)

    emit_source_annotations = true
    (Prevents vertex explosions when using FPS patches for the most part.)