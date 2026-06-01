<img align="right" width="267" height="400" src="https://cdn.cloudflare.steamstatic.com/steam/apps/50300/library_600x900_2x.jpg?t=1569015969"><br>
# Description 📄<br>
**Set in modern day Dubai, massive sandstorms have buried the city. As Capt. Martin Walker, you're sent in to find any survivors and learn what happened to the original rescue and evacuation team led by Lt. Colonel John Konrad.
Captain Martin Walker is sent in as a leader of a three man recon team into a post disaster Dubai. Upon entering the city Walker and his men embark on a sanity breaking odyssey dealing with a local rebellion led by the FBI and a rogue faction of the US military both desperately fighting over what remains of the disaster torn city.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/54540843%20-%20Spec%20Ops%20The%20Line.patch.toml)<br>
[Title Update 2](https://github.com/xenia-canary/game-patches/blob/main/patches/54540843%20-%20Spec%20Ops%20The%20Line%20(TU2).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ❌
    Local Servers Only?       ⚠️ Only in the same household.
    Systemlink Working?       ✅
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
**Game is very dark.**<br>
Unless you `use NVIDIA Driver 522.25`, it is not recommended to play this game atm.

### Recommended Settings 🔧
    framerate_limit = 0
    vsync = false
    (Unlocks FPS.)

    readback_memexport = false
    (Improves performance.)

    occlusion_query = "fast" or "strict"
    (Fixes unoccluded lens flares.)

    render_target_path_d3d12 = "rov"
    (Fixes the dark brightness but horrible shader compilation.)

    cl = "-nostartupmovies"
    (Skips intros.)