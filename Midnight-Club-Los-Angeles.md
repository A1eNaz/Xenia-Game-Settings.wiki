<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/39df89088e26527b6113a1bb247ba69a.jpg"><br>
# Description 📄<br>
**Midnight Club Los Angeles is an open-world racing game in which players control various vehicles (beater cars, roadsters, sports cars, etc.) while competing against other players in a realistic depiction of the city of Los Angeles.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/545407F8%20-%20Midnight%20Club%20Los%20Angeles.patch.toml)<br>
[Complete Edition](https://github.com/xenia-canary/game-patches/blob/main/patches/545407F8%20-%20Midnight%20Club%20Los%20Angeles%20(Complete%20Edition).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ✅
    Local Servers Only?       ❌
    Systemlink Working?       ✅ No servers required.
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Broken Reflections on cars.**<br>
You need to have an RTX 3070 or higher.

### Recommended Settings 🔧
    Complete Edition recommended

    use_dedicated_xma_thread = false
    use_new_decoder = true
    (Fixes missing or broken audio.)

    d3d12_readback_resolve = true
    (Fixes the broken vinyls at the cost of performance.)

    controller_hotkeys = true
    (Turn off Readback_Resolve with A + Guide Button when the vinyl works.)

    query_occlusion_fake_sample_count = -1
    (stops the lights rendering through the walls)