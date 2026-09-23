<img align="right" width="267" height="400" src="https://cdn.cloudflare.steamstatic.com/steam/apps/24880/library_600x900_2x.jpg?t=1709684931"><br>
# Description 📄<br>
**Fight, climb, and race your way through Nazi-occupied Paris to destroy the lives of those that have taken everything from you. For the first time ever in a video game, enter the seedy world of a saboteur living in a stylized 1940s Paris, where the women are sexy, the missions are epic, and the revenge is satisfying.**<br>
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
* **A few lens flares are unoccluded.**<br>
No fix even with `occlusion_query = "strict"` or full_counters.<br>
* **Start menu is randomly glitched sometimes and doesn't render properly.**<br>
* **Late game missions suffer from bad frame timing with a lot of action on screen.**<br>
No fix atm.

### Recommended Settings 🔧
    readback_resolve = "fast"
    (Fixes excessive brightness.)

    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes missing or broken audio.)

    vsync = false
    framerate_limit = 0
    (Unlocks the FPS.)