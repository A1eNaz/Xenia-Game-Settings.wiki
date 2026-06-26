<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/4cc2eb6121744f32b97778356fd64c8c.png"><br>
# Description 📄<br>
**The Master Chief returns to battle an ancient evil bent on vengeance and annihilation. Shipwrecked on a mysterious world, faced with new enemies and deadly technology, the universe will never be the same. Enlist aboard the Infinity to experience Halo’s original multiplayer and Spartan Ops - innovative episodic fiction-based co-op missions.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Netplay Patch](https://github.com/AdrianCassar/Xenia-WebServices/blob/c24a62e475d5ecdeb55823f1d5c0d720e63a9f2e/patches/4D530919%20-%20Halo%204.patch.toml)<br>
[Netplay Patch TU10](https://github.com/AdrianCassar/Xenia-WebServices/blob/c24a62e475d5ecdeb55823f1d5c0d720e63a9f2e/patches/4D530919%20-%20Halo%204%20(TU10).patch.toml)<br><br>
`PLUGINS/TOOLS`<br>
[Mouse & Keyboard](https://github.com/marinesciencedude/xenia-canary-mousehook/releases)

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ❌
    Match with Others?        ✅
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ⚠️ Servers required. (Netplay Patch required)
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Texture flickering in the lower portion of the screen.**<br>
No fixes atm.

### Recommended Settings 🔧
    occlusion_query = "fast
    (Fixes unoccluded lens flares.)

    disable_context_promotion = true
    (Fixes the models flipped upside down.)

    readback_resolve = "full"
    (Fixes the darker gamma at the cost of performance.)