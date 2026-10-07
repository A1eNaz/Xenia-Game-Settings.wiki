<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/ad08f9587a8bd0101df524ea10f421dd.png"><br>
# Description 📄<br>
**Explore the world of Planet 51. Test your skills in a series of action-filled adventures that are out of this world. Try to outrun and outwit the Planet 51 Police and Army, find Chuck’s spaceship and help him return home to Earth. Race and chase as you complete tasks and evade the enemy in an incredible array of hover vehicles, ranging from cars, pick-up trucks and bicycles through to taxis, police cars, heavy trucks and even lawnmowers! Take control of the main characters from the movie utilizing their special abilities and skills as you complete each mission. Advance through the world of Planet 51 by completing numerous story-based missions, or test your skills in the mini games to unlock new vehicles, receive collectables and watch clips from the movie. Players will relive memorable movie moments as well as discovering new environments and missions created exclusively for the videogame.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/5345082B%20-%20Planet%2051%20The%20Game.patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen              ❔
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Black Shading issues.**<br>
Use the `PATCHES` provided or check the recommended settings.

### Recommended Settings 🔧
    cl = "-nostartupmovies"
    (Skips intro videos.)

    window_offset_in_edram = false
    xenos_sample_positions = true
    (Fixes the MSAA tiling issues.)

    readback_memexport = false
    (Improves performance.)