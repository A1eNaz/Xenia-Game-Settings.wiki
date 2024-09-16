<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/952316a1c27f03d5b6cd9d6d530d1ee2.png"><br>
<img align="left" width="48" height="48" src="https://cdn2.steamgriddb.com/icon/0a17a8c84fd8debe87250d1a0e44c7e9/32/48x48.png"><br><br>
# Tools<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/544307D5%20-%20Ninja%20Gaiden%20II%20(World).patch.toml)<br>
[Title Update 2](https://github.com/xenia-canary/game-patches/blob/main/patches/544307D5%20-%20Ninja%20Gaiden%20II%20(World%2C%20TU2).patch.toml)<br>
[Title Update 3 (Japan)](https://github.com/A1eNaz/Xenia-Game-Settings/blob/main/Patches/544307D5%20-%20Ninja%20Gaiden%20II%20(Japan%2C%20TU3).patch.toml)
<br>

# Online Support
    Can Connect?        No
    Match with others?  No
    Local servers only? No
    Systemlink Working? No
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues
* Warped graphics in game.<br>
Set `clear_memory_page_state to true` in the config to fix it.

### Recommended Settings
    use_dedicated_xma_thread = false
    use_new_decoder = true
    (Fixes missing or broken audio)

    protect_zero = false
    (Stops the game from crashing)

    texture_cache_memory_limit_soft = 160
    texture_cache_memory_limit_soft_lifetime = 20
    (Help fixes texture cache related errors, works for majority of stuff except item icons.)

    clear_memory_page_state = true
    (Fixes warped graphics in game)