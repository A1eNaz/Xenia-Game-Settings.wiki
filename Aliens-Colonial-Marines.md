<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/eb414a86ec0575dc801691b76791a24d.png"><br>
# Description 📄<br>
**Buckle up, soldier! Welcome to Aliens™: Colonial Marines. Created by Gearbox, the critically acclaimed and fan-favourite developers of Borderlands and Brothers In Arms, you and your friends will become the most badass military outfit in the galaxy – the US Colonial Marines. It’s up to you to not just survive, but wipe out the Xeno infestation.**<br>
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
None afaik

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes missing or broken audio.)

    window_offset_in_edram = true
    (Fixes flickering and other depth bugs on the bottom half of the screen.)

    vsync = false
    framerate_limit = 0
    (Unlocks FPS.)

    occlusion_query = "strict"
    (Prevents geometry flickering.)

    readback_memexport = false
    (Improves performance.)