<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/4d5b81fec9dffc2cebe304301a2f8651.png"><br>
# Description 📄<br>
**In a city where information is heavily monitored, where crime is just a memory, where most people have sacrificed freedom for a comfortable life, Some choose to live differently. Some. like you, are Runners, phenomenally agile messengers who deliver sensitive information for a price. You are a Runner called Faith. Murder has come to this city. And now you are being hunted.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/45410850%20-%20Mirror's%20Edge.patch.toml)<br>

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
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
    occlusion_query = "strict"
    (fixes unoccluded lens flares.)

    window_offset_in_edram = false
    xenos_sample_positions = true
    (Fixes the MSAA tiling issues.)

    readback_memexport = false
    (Improves performance.)