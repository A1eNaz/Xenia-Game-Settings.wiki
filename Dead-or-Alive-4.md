<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/b56c2d3a321669ec1862fedc372ec521.jpg"><br>
# Description 📄<br>
**It is the fourth main entry in the Dead or Alive fighting series. The story of the game focuses on the continuing war between the Mugen Tenshin Ninja Clan and DOATEC, and Helena Douglas taking over the mantle of DOATEC as its new president, determined to fight against the corruption within the enormous organization.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/544307D1%20-%20DEAD%20OR%20ALIVE%204.patch.toml)<br>
[Title Update 1](https://github.com/xenia-canary/game-patches/blob/main/patches/544307D1%20-%20DEAD%20OR%20ALIVE%204%20(TU1).patch.toml)<br>
[Rev 1](https://github.com/xenia-canary/game-patches/blob/main/patches/544307D1%20-%20DEAD%20OR%20ALIVE%204%20(Rev1).patch.toml)<br>
[Prototype](https://github.com/xenia-canary/game-patches/blob/main/patches/544307D1%20-%20DEAD%20OR%20ALIVE%204%20(PROTOTYPE).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ❌
    Local Servers Only?       ✅
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Some costume colors like the Spartan's doesnn't load properly.**<br>
`Pressing F5` works, clear memory doesn't unfortunately.

### Recommended Settings 🔧

    apu_max_queued_frames = 8
    (Fixes audio delay)

    use_new_decoder = true
    use_dedicated_xma_thread = false
    (Fixes music not playing in the background)

    clear_memory_page_state = true
    (Fixes warped graphics on characters)

    protect_zero = false
    (Stops crashing when booting into the menu on Netplay Build)

    framerate_limit = 120
    (Mitigates the slow effect while playing Online with a player far away)

    gpu_allow_invalid_fetch_constants = true
    (Fixes transparency stuff)

    draw_resolution_scale_x = 2
    draw_resolution_scale_y = 2
    (Upscales the game to 1440p)