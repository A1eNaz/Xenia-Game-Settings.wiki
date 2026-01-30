<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/5f8e33133f4873736c7f496ce18b4c34.png"><br>
# Description 📄<br>
**Experience Middle-earth like never before in The Lord of the Rings: The Battle for Middle-Earth, the first The Lord of the Rings game that puts you in command of a real-time, open world. Control the legendary heroes, massive armies, and epic campaigns of Middle-earth in over 25 missions based on all three films of The Lord of the Rings trilogy. From waging all-out combat among the vast forces of good and evil to controlling your favorite heroes and characters to managing the troops and resources of your side, the fate of a living, breathing Middle-earth is in your hands.**<br>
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
* **Game Audio abruptly dies after 30 seconds.**<br>
try the new decoder, this game is `very unstable on xenia` atm.

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    use_new_decoder = "new"
    (Fixes missing or broken audio.)

    gpu = "vulkan"
    (Use this when the game crashes when using D3D12.)