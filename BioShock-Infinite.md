<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/089ded8bb80bdf66a4af08d06ee672b2.png"><br>
# Description 📄<br>
**Indebted to the wrong people, with his life on the line, veteran of the U.S. Cavalry and now hired gun, Booker DeWitt has only one opportunity to wipe his slate clean. He must rescue Elizabeth, a mysterious girl imprisoned since childhood and locked up in the flying city of Columbia. Forced to trust one another, Booker and Elizabeth form a powerful bond during their daring escape. Together, they learn to harness an expanding arsenal of weapons and abilities, as they fight on zeppelins in the clouds, along high-speed Sky-Lines, and down in the streets of Columbia, all while surviving the threats of the air-city and uncovering its dark secret.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/5454085D%20-%20Bioshock%20Infinite.patch.toml)<br>
[Title Update 7](https://github.com/xenia-canary/game-patches/blob/main/patches/5454085D%20-%20Bioshock%20Infinite%20(TU7).patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **lights rendering through the walls.**<br>
Use the `PATCHES` to fix it.

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Stops the game softlocking.)

    occlusion_query = "strict"
    (fixes unoccluded lens flares.)

    readback_memexport = false
    (Improves performance.)