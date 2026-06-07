<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/2adfdac87e4ebf116543ab5560b7fc19.png"><br>
# Description 📄<br>
**Operating under the National Command Authority, a select group of warriors, known as Tier 1 Operators, are chosen for missions that cannot fail. With only a few hundred in number, they are experts in precision warfare, above even the most elite Special Operations Forces. The new Medal of Honor™ is developed with these Operators, placing players in their boots to fight a new enemy in the harsh conditions of present-day Afghanistan.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/454108F7%20-%20Medal%20of%20Honor.patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* Shadows and particle effects are corrupted (similar to Bad Company 2)<br>
* Some objects display abnormal brightness<br>
* Some textured do not render at all<br>
* Lens flares are unoccluded<br>
Using `render_target_path_d3d12 = "rov"` and `occlusion_query = "strict"` seems to solve most of them. Still saw some flickering and brightness.<br>
using ROV makes the performance bad with lots of stuttering.

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes missing or broken audio.)

    occlusion_query = "strict"
    render_target_path_d3d12 = "rov"
    (Read the known issues, using ROV makes the performance bad.)

    readback_memexport = false
    (Improves performance.)

    framerate_limit = 120
    (Caps the FPS to 60.)