<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/24be7c4485d63a3d70e038692172adce.jpg"><br>
# Description 📄<br>
**Portal 2 challenges the player to use teleportation to traverse obstacle courses. The player's speed does not change upon passing through portals. In this example, the vertical velocity of the falling character is converted into horizontal velocity by the portal. Portal 2 is a first-person perspective puzzle game.**<br>
# Tools 🔧<br>
`PLUGINS/TOOLS`<br>
[Mousehook](https://github.com/marinesciencedude/xenia-canary-mousehook/releases)

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ✅
    Local Servers Only?       ❌
    Systemlink Working?       ✅
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Occasionally a few textures wouldn't load and would default to black.**<br>
Rebooting xenia fixes it.

### Recommended Settings 🔧
    gamma_render_target_as_unorm16 = false
    (Corrects gamma but GLaDOS's particle effects become corrupted.)

    readback_resolve = "full"
    (Fixes missing text.)

    cl = "-novid"
    (Skips intro.)