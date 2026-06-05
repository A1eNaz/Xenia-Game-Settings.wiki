<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/8fe12e945c2464d2598afad1d7229db5.png"><br>
# Description 📄<br>
**Halo: Combat Evolved Anniversary for Xbox 360 delivers enhanced graphics and online co-op of the classic Halo first-person shooter from the original Xbox.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Netplay Patch](https://github.com/AdrianCassar/Xenia-WebServices/blob/main/patches/4D53085B%20-%20Halo%20Reach%20(TU1).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ✅
    Local Servers Only?       ❌
    Systemlink Working?       ✅
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Remastered graphics are broken.**<br>
No fixes for this atm, use the classic graphics instead.

### Recommended Settings 🔧
    clear_memory_page_state = true
    (Fixes warped graphics in game.)

    gamma_render_target_as_unorm16 = false
    readback_resolve = "full"
    (Fixes the flashlight and excessive brightness/darkness.)

    query_occlusion_querybatch_range = 256
    occlusion_query = "fake"
    (Fixes flickering textures.)