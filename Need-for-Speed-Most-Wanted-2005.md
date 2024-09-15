<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/a86cc0b404ab003e0badb9ed96b55ace.png"><br>
<img align="left" width="48" height="48" src="https://cdn2.steamgriddb.com/icon/bd3718ad4dd5db3dfa2037ccd7e52309/32/48x48.png"><br><br>
# Tools<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/454107D9%20-%20Need%20for%20Speed%20Most%20Wanted%20(2005).patch.toml)

# Online Support
    Can Connect?        No
    Match with others?  No
    Local servers only? No
    Systemlink Working? No
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues
* Bright bloom issue<br>
Either turn off `post processing with patches` or turn on `d3d12_readback_resolve`

### Recommended Settings

    vsync = false
    framerate_limit = 0
    (Unlocks FPS)

    enable_host_guest_stack_synchronization = false
    (+4% FPS increase)

    internal_display_resolution = 2-5
    (+20% FPS increase)

    use_dedicated_xma_thread = false
    use_new_decoder = true
    (Fixes audio stuff for the most part but not fully)

    d3d12_readback_resolve = true
    (Fixes the bright bloom at the cost of performance)