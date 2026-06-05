<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/69fd92bd85b2c2d1267e63ff1df624ae.jpg"><br>
# Description 📄<br>
**Arkham Asylum is set in the fictional Arkham Asylum, a facility on Arkham Island off the coast of Gotham City that houses criminally insane supervillains. The game features a large ensemble of characters from the history of Batman comics.**<br>
# Tools 🔧<br>
`PATCHES`<br>
[GOTY Edition](https://github.com/xenia-canary/game-patches/blob/main/patches/5343080B%20-%20Batman%20Arkham%20Asylum%20GOTY.patch.toml)

# Local/Online Multiplayer 🎮
    Split-Screen?             ❌
    Connects Online?          ❌
    Match with Others?        ❌
    Works on Public Servers?  ❌
    Local Servers Only?       ❌
    Systemlink Working?       ❌
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues ⚠️
* **Black Shading issue.**<br>
 Use the `PATCHES` provided.

### Recommended Settings 🔧
    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes missing or broken audio.)

    readback_memexport = false
    (Improves performance.)

    async_shader_compilation = false
    (Should prevent object popping. Not tested thoroughly.)

    framerate_limit = 120
    (Caps the FPS to 60)

    internal_display_resolution = 4
    (Fixes the black tiling.)

    disable_context_promotion = true
    (Workaround for AVX-512 hanging in the legal screens, not tested thoroughly so it could present issues.)