<img align="right" width="267" height="400" src="https://cdn.cloudflare.steamstatic.com/steam/apps/55100/library_600x900_2x.jpg?t=1562076864"><br>
# Description 📄<br>
**2027. America has fallen to a savage military occupation. Join the Resistance and fight for freedom in this gripping, cinematic first person shooter.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/54510846%20-%20Homefront.patch.toml)<br>
[Title Update 4](https://github.com/xenia-canary/game-patches/blob/main/patches/54510846%20-%20Homefront%20(TU4).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ✅
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ✅
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Lens Flare bug.**<br>
Use the `PATCHES` to fix it.

### Recommended Settings 🔧
    readback_memexport = false
    (Improves performance.)

    occlusion_query = "strict"
    (fixes unoccluded lens flares.)

    framerate_limit = 120
    (Caps the FPS to 60.)

    cl = "-nostartupmovies"
    (Skips intro.)

    gpu_allow_invalid_fetch_constants = true
    (Renders FMVs.)