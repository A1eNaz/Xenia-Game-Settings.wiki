<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/ef7127463e0c35bb98bb00516e3e6853.jpg"><br>
# Description 📄<br>
**Borderlands 2 follows a new group of Vault Hunters who must ally with the Crimson Raiders, a resistance group made up of civilian survivors and guerrilla fighters, to defeat the tyrannical Handsome Jack before he can unlock the power of a new Vault.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/5454087C%20-%20Borderlands%202.patch.toml)<br>
[Title Update 14](https://github.com/xenia-canary/game-patches/blob/main/patches/5454087C%20-%20Borderlands%202%20(TU14).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ❌
    Match with Others?        ✅
    Works on Public Servers?  ❌
    Local Servers Only?       ✅
    Systemlink Working?       ✅
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Some shadows aren't fully occluded with RTV behind Bloodwing's corpse.**<br>
No fixes atm.

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes the game softlocking when Claptrap speaks in the beginning.)

    occlusion_query = "strict"
    (Prevents characters flickering and renders scenery correctly.)

    readback_memexport = true
    (Fixes the pause menu text corrupting.)

    render_target_path_d3d12 = "rov"
    render_target_path_vulkan = "fsi"
    (Fixes decals like the Hyperion logo flicker on some surfaces but severely impacts performance.)

    framerate_limit = 120
    (Caps the FPS to 60.)

    cl = "-NoStartupMovies"
    (Skips intro.)