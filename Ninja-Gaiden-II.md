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
* **Chapter 12 crashing.**<br>
Use the `Skip Chapter 12 Crash Workaround patch.`<br>
**(ONLY USE THE PATCH DURING THAT CHAPTER.)**<br>
* **Audio breaks even with new decoder.**<br>
Unfortunately, there are no fixes for this. For some people, it's a gamble whether it works or not.<br>
**Supposedly keeping the display resolution at 720p fixes this issue, not confirmed but worth a try.**<br>
* **Resolution scaling causes artifacts in chapter 1 & 3.**<br>
Upscaling your game is never recommended for majority of games.<br>
**There's a weird fix for this issue.<br>**
1. Remove or disable the 720 patch.<br>
2. Go to audio options and press "test volume" for music.<br>
3. Let the music play for a few seconds and interrupt it by pressing "back."<br>
4. Exit options and load your save.<br>
This needs to be done only once per emulator run, but make sure to do it before loading your save.

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    use_new_decoder = true
    (Fixes missing or broken audio)

    apu_max_queued_frames = 4
    (Stops the audio delay.)

    protect_zero = false
    (Stops the game from crashing, only for Xenia Master)

    texture_cache_memory_limit_soft = 192
    (Help fixes texture cache related errors, works for majority of stuff except item icons.)

    clear_memory_page_state = true
    (Fixes warped graphics in game)