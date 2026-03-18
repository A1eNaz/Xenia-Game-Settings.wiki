<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/44adaadb095f40b587f4b409ac55799b.png"><br>
# Description 📄<br>
**FINALLY. 2K Sports' lineup of premier simulation titles expands with the company's first release in the flagship WWE videogame franchise, WWE 2K14. The most electrifying, authentic and comprehensive WWE video game experience to date has arrived. Become Immortal.**<br>
# Tools 🔧<br>
⛔

# Local/Online Multiplayer 🎮
    Split-Screen?             ✅
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Wrestlers are invisible during certain parts.**<br>
could be an issue with vulkan afaik.<br>
* **Game has corrupt text.**<br>
`clear_memory_page_state = true` doesn't fix this issue, you have to keep `pressing F5` everytime.

### Recommended Settings 🔧
    gpu = "vulkan"
    ignore_offset_for_ranged_allocations = true
    (Prevents the game from crashing.)

    readback_resolve = "fast"
    (Fixes the wrestlers/managers outfits.)

    gpu_allow_invalid_fetch_constants = true
    (Fixes transparency effects.)