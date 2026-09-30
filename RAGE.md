<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/8292c2c5afbab7549123a2640e22044a.jpg"><br>
# Description 📄<br>
**After an asteroid impacts Earth, humanity attempts to rebuild. Sheltered in cryogenic lifeboats, survivors emerge years after impact to a devastated planet where some of mankind survived in struggling settlements or murderous bandit clans, while horrific mutants roam the dead cities. And a mysterious tyrannical government is on the hunt… for you.**<br>
# Tools 🔧<br>
⛔

# Local/Online Multiplayer 🎮
    Split-Screen              ✅
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues⚠️
* **Vertex explosions after the buggy was made up.**<br>
Pressing F5 fixes it, `clear_memory_page_state = true` should also prevent this too but not tested thoroughly.

### Recommended Settings 🔧
    readback_resolve = "fast"
    (Fixes the broken graphics.)

    gpu_allow_invalid_upload_range = true
    (Fixes missing HUD elements, objects and enemies in some areas.)

    occlusion_query = "strict"
    (Fixes the textures flickering in and out constantly.)

    cl = "+com_skipIntroVideo 1"
    (Skips intro.)

    +r_skipglare 1
    (Disables post-processing.)

    +g_fov X
    (Changes FOV to set number.)