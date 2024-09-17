<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/db9d51709661c2a50a3f8f56117b994d.png"><br>
# Description 📄<br>
**Tenchu Z is the largest game in the series to date, containing 50 missions with different difficulty settings and objectives. Characters also have different attributes (which are strength, agility, and health) which can be altered.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/465307D7%20-%20Tenchu%20Z.patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **White Noise on characters.**<br>
Set `use_fuzzy_alpha_epsilon to true`

### Recommended Settings 🔧
    protect_zero = false
    (Stops the game from crashing)

    scribble_heap = true
    (Fixes something of some sort maybe?)

    use_fuzzy_alpha_epsilon = true
    (Fixes the noise in game.)

    clear_memory_page_state = true
    (Fixes warped graphics in game)