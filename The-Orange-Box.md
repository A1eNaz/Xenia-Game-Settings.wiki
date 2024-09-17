<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/2615acbb027f705d9468b2d5fec8dbe5.jpg"><br>
# Description 📄<br>
**The Orange Box is a bundle that includes five titles from Valve: Half-Life 2; Half-Life 2: Episode 1; Half-Life 2: Episode Two; Team Fortress 2, the sequel to the game that put class-based, multiplayer team warfare on the map; and Portal, the game that blends puzzles, first person action, and adventure gaming to produce an experience like no other.**<br>
# Tools 🔧<br>
`PATCHES`<br>
**TF2 stuff**<br>
[Patch 1](https://github.com/xenia-canary/game-patches/blob/main/patches/4541080F%20-%20The%20Orange%20Box%20(engine_360.dll).patch.toml)<br>
[Patch 2](https://github.com/xenia-canary/game-patches/blob/main/patches/4541080F%20-%20The%20Orange%20Box%20(tf-bin-Client_360.dll).patch.toml)<br>
[Patch 3](https://github.com/xenia-canary/game-patches/blob/main/patches/4541080F%20-%20The%20Orange%20Box%20(shaderapidx9_360.dll).patch.toml)<br>

`PLUGINS/TOOLS`<br>
[Mousehook](https://github.com/marinesciencedude/xenia-canary-mousehook/releases/)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ✅
    Match with Others?        ✅
    Works on Public Servers?  ✅
    Local Servers Only?       ❌
    Systemlink Working?       ✅ No servers required.
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
None afaik

### Recommended Settings 🔧

    query_occlusion_fake_sample_count = -1
    (fixes bleeding lights from the wall)

    d3d12_readback_resolve = true
    (fixes broken text at the slight cost of performance)

    controller_hotkeys = true
    (Turn off Readback_Resolve with A + Guide Button after a few seconds)

    cl = "-dvd -game hl2"
    (launches Half-Life 2)

    cl = "-dvd -game episodic"
    (launches Half-Life 2 Episode 1)

    cl = "-dvd -game ep2"
    (launches Half-Life 2 Episode 2)

    cl = "-dvd -game tf"
    (launches Team Fortress 2)

    cl = "-dvd -game portal"
    (launches Portal)