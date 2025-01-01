<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/cc4e7c9bb2d268a78876927c0343ac5c.png"><br>
# Description 📄<br>
**SEGA Superstars™ Tennis, a game that brings together some of the most treasured and well known characters from the SEGA universe, in some of the most unusual courts and outrageous settings ever imagined.**<br>
# Tools 🔧<br>
⛔

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ✅
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Game audio dies after a while.**<br>
even with `new_decoder` enabled, the game audio will die after a while. :(

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    use_new_decoder = true
    (Fixes missing or broken audio for a bit longer.)

    clear_memory_page_state = true
    (Fixes warped graphics in game.)