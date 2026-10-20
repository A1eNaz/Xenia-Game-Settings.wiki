<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/bdd79bc4508287d24d048b93eb991564.jpg"><br>
# Description 📄<br>
**Put on your helmet and unlock the full Trials HD experience! This physics-based motorcycle game features 50+ tracks, stunning HD graphics, and two game modes. Customize your rider, unlock bikes, climb leaderboards, and compete with friends. Create and share unlimited tracks with the level editor. Trials HD offers a unique, thrilling experience!**<br>
# Tools 🔧<br>
⛔

# Local/Online Multiplayer 🎮
    Split-Screen?             ❔
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Game crashes instantly.**<br>
Using 1 thread on modern CPUs loads the menu then all thread affinity can be restored.

### Recommended Settings 🔧
    readback_resolve = "fast"
    (Fixes brightness at the cost of performance.)

    occlusion_query_viz = true
    (For properly occluding lens flares.)

    draw_resolution_scale_threshold = 512
    (Fixes gaussian blur artifacting when resolution scaling is used.)