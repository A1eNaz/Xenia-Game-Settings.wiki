<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/c935ae5eb3f0ae34220b8ea163a59d43.png"><br>
<img align="left" width="48" height="48" src="https://cdn2.steamgriddb.com/icon/5162c8e2f5e54609e7f32ae984efe16a/32/48x48.png"><br><br>
# Tools<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/4D5307FA%20-%20Lost%20Odyssey.patch.toml)<br>
[Japanese Version](https://github.com/xenia-canary/game-patches/blob/main/patches/4D5307FA%20-%20Lost%20Odyssey%20(NTSC-J).patch.toml)<br>

# Online Support
    Can Connect?        No
    Match with others?  No
    Local servers only? No
    Systemlink Working? No
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues
* Game crashes on certain discs<br>
no fix that i know of unfortunately.

### Recommended Settings

    draw_resolution_scale_x = 2
    draw_resolution_scale_y = 2
    (Upscales the game to 1440p)

    apu_max_queued_frames = 16
    (Stops the audio delay)

    render_target_path_d3d12 = "rov"
    (Stops the black boxes flickering over character models)