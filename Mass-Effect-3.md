<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/657f09649e3d970e31e55b2df23886c7.png"><br>
# Description 📄<br>
**Earth is burning. The Reapers have taken over, and other civilizations are falling like dominoes. Lead the final fight to save humanity and take back Earth from these terrifying machines, Commander Shepard. You’ll need backup for these battles. Fortunately, the galaxy has a habit of sending unexpected species your way. Recruit team members and forge new alliances, but be prepared to say goodbye at any time as partners make the ultimate sacrifice. It’s time for Commander Shepard to fight for the fate of the human race and save the galaxy. No pressure, Commander.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/4541095D%20-%20Mass%20Effect%203.patch.toml)<br>
[Title Update 6](https://github.com/xenia-canary/game-patches/blob/main/patches/4541095D%20-%20Mass%20Effect%203%20(TU6).patch.toml)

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
    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes missing or broken audio.)

    readback_memexport = false
    (Improves performance.)

    framerate_limit = 120
    (Caps the FPS to 60.)

    occlusion_query = "strict"
    (fixes unoccluded lens flares.)

    gpu_allow_invalid_fetch_constants = true
    (Renders FMVs and Shepard's face.)

    render_target_path_d3d12 = "rov"
    (Fixes missing textures/decals at the cost of performance.)