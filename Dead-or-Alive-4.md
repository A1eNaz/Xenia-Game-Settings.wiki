<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/b56c2d3a321669ec1862fedc372ec521.jpg"><br>
<img align="left" width="48" height="48" src="https://cdn2.steamgriddb.com/icon/7f55ac7af35fb9a841b0b2cb1423d937/32/48x48.png"><br><br>
# Tools<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/544307D1%20-%20DEAD%20OR%20ALIVE%204.patch.toml)<br>
[Title Update 1](https://github.com/xenia-canary/game-patches/blob/main/patches/544307D1%20-%20DEAD%20OR%20ALIVE%204%20(TU1).patch.toml)<br>
[Rev 1](https://github.com/xenia-canary/game-patches/blob/main/patches/544307D1%20-%20DEAD%20OR%20ALIVE%204%20(Rev1).patch.toml)<br>
[Prototype](https://github.com/xenia-canary/game-patches/blob/main/patches/544307D1%20-%20DEAD%20OR%20ALIVE%204%20(PROTOTYPE).patch.toml)

# Online Support
    Can Connect?        Yes
    Match with others?  Yes
    Local servers only? Yes
    Systemlink Working? No
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues
* Some costume colors like the Spartan's doesnn't load properly<br>
`Pressing F5` works, clear memory doesn't unfortunately.

### Recommended Settings

    apu_max_queued_frames = 16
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