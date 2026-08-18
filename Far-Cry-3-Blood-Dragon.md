<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/84aaa84129e365590aeb86b57697edb9.png"><br>
# Description 📄<br>
**Welcome to an 80’s vision of the future. The year is 2007 and you are Sargent Rex Colt, a Mark IV Cyber Commando. Your mission: get the girl, kill the baddies, and save the world.**<br>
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
    vsync = false
    framerate_limit = 0
    (Unlocks FPS.)

    framerate_limit = 120
    (Caps the FPS to 60.)

    clear_memory_page_state = true
    (Fixes the warped graphics.)

    xma_decoder = "old"
    (Fixes missing audio.)

    occlusion_query = "fast" or "strict"
    (fixes tagging/highlighting.)

    readback_resolve = "full"
    (Fixes majority of the graphics at the cost of performance. There's black flickering on the mountains.)

    scribble_heap = true
    scribble_heap_value = 255
    (Can be used as an alternative for performance but some of the graphics aren't accurate.)

    gpu_allow_invalid_upload_range = true
    (Fixes the character models.)

    cl = "-skipintro"
    (Skips intro.)