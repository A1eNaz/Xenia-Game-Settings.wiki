<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/3de080c153a4d3d431cd08028f17bf1f.jpg"><br>
# Description 📄<br>
**Frank West and Chuck Greene fight side by side in this explosive addition to Dead Rising 2! Chuck Greene has lost the evidence that would have cleared his name. In his darkest hour Frank West appears and offers one last chance for Chuck to redeem himself. Together, the pair heads to a secret Zombrex research facility where they hope to uncover evidence that will exonerate Chuck, and shed some light on Phenotrans' sinister plot. Case West re-introduces the ability to take pictures in-game. Two players can also play together as Chuck and Frank in the full-featured co-op mode!**<br>
# Tools 🔧<br>
⛔

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ✅
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Cutscenes get stuck eventually and begin to loop.**<br>
Decoder could help but not with longer cutscenes, no fixes atm.
* **Audio in cutscenes are distant.**<br>
no fixes even with new decoder.

### Recommended Settings 🔧
    vsync = false
    framerate_limit = 0
    (Unlocks FPS.)

    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Delays cutscenes from getting stuck but not entirely.)

    readback_resolve = "fast"
    (Required for photos to render at the cost of performance.)

    controller_hotkeys = true
    (Turn off Readback_Resolve with A + Guide Button after a few seconds)