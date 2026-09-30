<img align="right" width="267" height="400" src="https://cdn.cloudflare.steamstatic.com/steam/apps/20500/library_600x900_2x.jpg?t=1561967977"><br>
# Description 📄<br>
**Lured by the rich veins of Martian ore, miner Alec Mason arrives on Mars hungry for a new life. But the promise of a brighter future for Mason quickly fades. The Earth Defense Force, once protectors of Martian colonists, have adopted heavy-handed checkpoints and omnipresent armed patrols. As violence escalates, an underground resistance known as the Red Faction is swiftly gathering strength to combat the EDF. Mason’s quest for a new life has become a battle for survival, and the fate of the planet now rests with him and the Red Faction.**<br>
# Tools 🔧<br>
⛔

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ✅
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ✅
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
None afaik.

### Recommended Settings 🔧
    vsync = false
    framerate_limit = 0
    (Unlocks FPS.)

    mulsc_round_toward_zero = true
    (Fixes vertex explosions.)

    draw_resolution_scale_threshold = 320
    (Fixes distorted flares but causes some flickering in D3D12, seems good in Vulkan.)

    occlusion_query = "strict"
    (Fixes flickering geometry and unoccluded lens flares.)