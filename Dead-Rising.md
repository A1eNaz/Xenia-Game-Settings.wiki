<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/d5fab51e3632dd1249205b49f43c5c68.png"><br>
# Description 📄<br>
**Frank West, a freelance photojournalist on the hunt for the scoop of a lifetime, pursues a juicy lead to a small suburban town only to find that it is being overrun by zombies! He escapes to the local shopping mall thinking it will be a bastion of safety, but it turns out to be anything but. It's a true struggle to survive the endless stream of enemies, but with full reign over an entire shopping center, Frank can utilize anything to fight off the flesh-hungry mob and search for the truth behind the horrendous epidemic.**<br>
# Tools 🔧<br>
⛔

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Graphics are broken.**<br>
Even with `clear_memory_page_state = true`, It'll break either way.<br>
* **Broken audio.**<br>
Even when using new decoder, audio inevitably dies.

### Recommended Settings 🔧

    use_dedicated_xma_thread = false
    use_new_decoder = true
    (Fixes missing or broken audio)

    render_target_path_d3d12 = "rov"
    (Fixes broken character models)

    clear_memory_page_state = true
    (Fixes warped graphics in game)