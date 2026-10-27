<img align="right" width="267" height="400" src="https://shared.steamstatic.com/store_item_assets/steam/apps/201810/library_600x900_2x.jpg?t=1750784489"><br>
# Description 📄<br>
**Europe, 1960. The tide of World War II has been turned using a new kind of mysterious, advanced technology. Using unrelenting force and intimidation, a ruthless world power has brought even the most powerful of nations to their knees. The regime now dominates the globe with an iron fist. You are the only man capable of rewriting history. In Wolfenstein: The New Order, assume the role of super soldier B.J. Blazkowicz as he uses elite combat tactics and an arsenal of uber advanced weaponry to take down the most powerful empire the world has ever known. Join forces with a band of dedicated resistance fighters and launch an offensive battle that spans the globe and beyond, as you seek to uncover the truth behind how this regime conquered the world so quickly. Take on massive mechs, super soldiers, and an army of seemingly unstoppable might as you fight to free the planet from a nightmare of unimaginable tyranny.**<br>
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
* **Occasionally when loading a new level, character model textures will not render.**<br>
Reloading a checkpoint or restarting the emulator fixes it.

### Recommended Settings 🔧
    occlusion_query = "strict"
    (Fixes flickering geometry.)

    readback_resolve = "fast"
    (Renders the textures.)

    texture_point_snap = true
    (Fixes visible texture seams on walls and other surfaces.)

    cl = "+com_skipIntroVideo 1"
    (Skips intro videos.)

    cl = "+g_fov X"
    (Replace the X with a number(s) to change FOV.)