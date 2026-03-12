<img align="right" width="267" height="400" src="https://shared.steamstatic.com/store_item_assets/steam/apps/240460/library_600x900_2x.jpg?t=1569014345"><br>
# Description 📄<br>
**The first wrestling game to be featured on Next-Gen platforms, WWE 2K15 will introduce the most authentic WWE gameplay to date, closer than ever to what fans see on WWE TV. With a host of gameplay advancements and to-be-announced features, WWE 2K15 will bring the atmosphere of WWE to your home! For the first time ever, play as the iconic Sting, this year’s pre-order launch exclusive! Feel every blow, hear every impact. WWE 2K15. Feel It..**<br>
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

    gpu_allow_invalid_fetch_constants = true
    (Fixes transparency effects.)