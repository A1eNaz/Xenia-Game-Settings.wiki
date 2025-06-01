<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/0319d8c48c991a68588b363d776d2720.png"><br>
# Description 📄<br>
**Assuming the role of Starkiller, players go to the iconic clone planet Kamino and come face-to-face with the Ultimate Dark Lord, Darth Vader. Prepare to use even bigger powers and new dual lightsaber moves to survive an onslaught of enemies in the epic saga that is Star Wars: The Force Unleashed II.**<br>
# Tools 🔧<br>
⛔

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
None afaik

### Recommended Settings 🔧
    scribble_heap = true
    (Makes the game start.)

    readback_resolve = true
    (Fixes the textures at the cost of performance.)

    use_dedicated_xma_thread = false
    use_new_decoder = true
    (Fixes missing or broken audio.)

    render_target_path_d3d12 = "rov"
    (Removes the dark tint at the bottom of the screen.)

    query_occlusion_sample_lower_threshold = -1
    (Stops rendering lens flares, requires further testing.)