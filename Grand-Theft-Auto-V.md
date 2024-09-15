<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/c255cc8c8622d97196866fd3fb955dce.jpg"><br>
<img align="left" width="48" height="48" src="https://cdn2.steamgriddb.com/icon/7bc92f6201181058e1bcc262894c3d26/32/48x48.png"><br><br>
# Tools<br>
`PATCHES`<br>
[Title Update 26](https://github.com/xenia-canary/game-patches/blob/main/patches/545408A7%20-%20Grand%20Theft%20Auto%20V%20(TU26).patch.toml)<br>
[Title Update 27](https://github.com/xenia-canary/game-patches/blob/main/patches/545408A7%20-%20Grand%20Theft%20Auto%20V%20(TU27).patch.toml)
<br>
[Beta Video Guide](https://www.youtube.com/watch?v=lzDFW_jNAsQ)<br><br>
`PLUGINS/TOOLS`<br>
[No Water Waves TU 26](https://drive.google.com/file/d/1k8_kUjXRChyzqKlMDoGVKAv3vNGlUfN8/view)

# Online Support
    Can Connect?        Only with TU2-13
    Match with others?  Yes
    Local servers only? No
    Systemlink Working? No
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues
* Game crashes randomly during missions<br>
cannot be fixed unfortunately but maybe old builds of canary don't crash.

### Recommended Settings
    Play on Title Update 26

    d3d12_readback_resolve = true
    (Fixes broken gamma at the cost of terrible performance)

    protect_zero = false
    (to access the beta version of Online)

    query_occlusion_fake_sample_count = -1
    (Fixes sunlight appearing from the floor but breaks the phone camera)

    query_occlusion_fake_sample_count = 1000
    (Fixes the phone camera but sunlight starts appearing from the floor)