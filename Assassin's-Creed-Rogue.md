<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/5248e753a98d3de4a6694e91fe90079f.png"><br>
# Description 📄<br>
**In Assassin’s Creed® Rogue, Shay Patrick Cormac, once an Assassin, is betrayed and becomes the most feared Assassin hunter, seeking revenge across New York, the river valley, and the North Atlantic.**<br>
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
* **Heavy pixellation during a cutscene but things return to normal after it ends.**<br>
* **A couple of times loading into gameplay, the terrain and collision doesn't load correctly causing characters and the ship to fall through the map.**<br>
No fixes atm.

### Recommended Settings 🔧
    launch_module = "scimitar_final.xex"
    (launches the singleplayer.)

    occlusion_query = "strict"
    (Fixes lens flares and prevents geometry flickering.)

    readback_resolve = "full"
    (Fixes lighting in Abstergo offices and might be needed in other areas but performance will be heavy.)

    framerate_limit = 120
    (Caps the FPS to 60.)