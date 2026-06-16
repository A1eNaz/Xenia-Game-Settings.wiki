<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/6cc5d42c9ba86838374afe18cf9d821c.jpg"><br>
# Description 📄<br>
**The franchise that has defined a generation of gaming is set to raise the bar once again with the all-new Call of Duty®: Ghosts. Published by Activision and developed by Infinity Ward, the studio that created the original Call of Duty and the critically-acclaimed Call of Duty®: Modern Warfare® series, Call of Duty: Ghosts delivers a riveting all-new gameplay experience built on an entirely new story, setting and cast, all powered by a new next-generation Call of Duty engine.**<br>
# Tools 🔧<br>
⛔

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ❌
    Match with Others?        ✅
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ✅
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Some NPCs flicker and particle effects can break.**<br>
Vulkan seems to reduce the NPC flicker but particle effects still break and sometimes surfaces aren't rendered correctly.<br>
* **Few occasions where events to progress the level didn't happen.**<br>
Setting `xma_decoder to old` fixes it but restarting Canary with new decoder sometimes works as well.

### Recommended Settings 🔧
    xma_decoder = "old"
    (Fixes the events to progress the level.)