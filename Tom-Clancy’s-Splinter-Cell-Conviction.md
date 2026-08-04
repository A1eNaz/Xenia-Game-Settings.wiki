<img align="right" width="267" height="400" src="https://shared.steamstatic.com/store_item_assets/steam/apps/33220/fc69abd610deb1552cf9ce955acea8a3e7a6cd6c/library_capsule_2x.jpg?t=1757521429"><br>
# Description 📄<br>
**For years, Sam Fisher has been off the grid and on his own, chasing his daughter's murderer. But the trail leads to the last place Sam wants to see again: Washington D.C. Now Sam must work with old friends he can no longer trust, forced to save a country he no longer serves. For unless he can stand against both a vast, faceless enemy and the shadows of the past, he'll never know what happened to his daughter or himself.**<br>
# Tools 🔧<br>
⛔

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Gameplay graphics do not render.**<br>
Using the recommended settings work but setting `render_target_path_d3d12 to "rov"` reduces performance by a lot.<br>
* **Intro videos are fast forwarded.**<br>
No fixes atm.

### Recommended Settings 🔧
    render_target_path_d3d12 = "rov"
    readback_memexport = true
    (Renders graphics but performance will be reduced.)

    break_on_unimplemented_instructions = false
    (Prevents freezing.)

    framerate_limit = 120
    (Caps the FPS to 60.)

    xma_decoder = "old"
    (Fixes the menu music but unsure if it's stable throughout the whole game.)