<img align="right" width="267" height="400" src="https://cdn.cloudflare.steamstatic.com/steam/apps/298110/library_600x900_2x.jpg?t=1575376935"><br>
# Description 📄<br>
**In Far Cry 4, players find themselves in Kyrat, a breathtaking, perilous and wild region of the Himalayas struggling under the regime of a despotic self-appointed king. Using a vast array of weapons, vehicles, and animals, players will write their own story across an exotic open-world landscape.**<br>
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