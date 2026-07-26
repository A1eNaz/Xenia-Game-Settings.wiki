<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/952316a1c27f03d5b6cd9d6d530d1ee2.png"><br>
# Description 📄<br>
**The events in Ninja Gaiden II take place one year after the events in the first Ninja Gaiden game. It is about an evil emperor named Ashtar who, after hearing of Jaquio's defeat, devises a plan to take over the world and engulf it in darkness through an evil sword called the Dark Sword of Chaos.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/544307D5%20-%20Ninja%20Gaiden%20II%20(World).patch.toml)<br>
[Title Update 2](https://github.com/xenia-canary/game-patches/blob/main/patches/544307D5%20-%20Ninja%20Gaiden%20II%20(World%2C%20TU2).patch.toml)<br>
[Title Update 3](https://github.com/xenia-canary/game-patches/blob/main/patches/544307D5%20-%20Ninja%20Gaiden%20II%20(Japan%2C%20TU3).patch.toml)
<br>

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **There's no need to use the Chapter 12 crash fix patch unless your Xenia build is from early 2025 and older.**
* **Audio breaks even with new decoder.**<br>
Unfortunately, there are no fixes for this. For some people, it's a gamble whether it works or not.<br>
* **Resolution scaling causes artifacts in chapter 1 & 3.**<br>
There's a weird fix for this issue.<br>
1. Remove or disable the 720 patch.<br>
2. Go to audio options and press "test volume" for music.<br>
3. Let the music play for a few seconds and interrupt it by pressing "back."<br>
4. Exit options and load your save.<br>
This needs to be done only once per emulator run, but make sure to do it before loading your save.

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes missing or broken audio for a bit.)

    ⁨readback_memexport = false⁩
    readback_resolve = "none"
    (Improves performance.)

    anisotropic_override = 5
    (Better texture filtering and improves purple artifacts on rails in chapter 4.)

    draw_resolution_scale_threshold = 320 (400 if you use the 720p patch.)
    (Fixes striped res scaling artifacts on lamps and other light sources.)

    protect_zero = false
    (Stops the game from crashing, only for Xenia Master.)

    clear_memory_page_state = true
    (Fixes warped graphics in game.)