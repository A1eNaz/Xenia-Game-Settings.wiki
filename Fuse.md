<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/d789cca34b9c96af9a9c7abd264b2c7b.png"><br>
# Description 📄<br>
**What happens when humans gain access to powerful alien technology they were never meant to have? When a volatile energy source called Fuse falls into the wrong hands, the CIA calls in an elite contact team to retrieve it: Overstrike 9. Join up to three friends in team-based co-op play as you take down the rogue paramilitary corporation behind the theft. Use lethal teamwork, coordinate devastating attacks, and provide cover for one another with fringe-tech weapons and gadgets. The unique LEAP feature lets you instantly shift from agent to agent during combat, allowing you to take advantage of each one’s special arsenal. You’ll need your teammates and their firepower to stop a global arms race from spinning out of control.**<br>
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
* **Graphics get corrupted over time.**<br>
Restarting Xenia fixes it.<br>
* **Game has corrupt text.**<br>
`clear_memory_page_state = true` doesn't fix this issue, you have to keep `pressing F5` everytime.

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Prevents delay between dialogue.)

    occlusion_query = "fast"
    (Fixes hanging.)

    readback_resolve = "full"
    (Stops the game from hanging during the intro.)

    query_occlusion_sample_lower_threshold = 0
    query_occlusion_sample_upper_threshold = 0
    (Fixes lens flares. needs more testing)