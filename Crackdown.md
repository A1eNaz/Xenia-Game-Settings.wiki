<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/thumb/0d866018f63b5c0f9b822175e2c5d72c.jpg"><br>
<img align="left" width="48" height="48" src="https://cdn2.steamgriddb.com/icon/469bb5102adac5e2e718d47cd346cb49/32/48x48.png"><br><br>
# Tools<br>
`PATCHES`<br>
[Base Version](https://github.com/xenia-canary/game-patches/blob/main/patches/4D5307DC%20-%20Crackdown%20(TU0).patch.toml)<br>
[Title Update 2](https://github.com/xenia-canary/game-patches/blob/main/patches/4D5307DC%20-%20Crackdown%20(TU2).patch.toml)
<br>

# Online Support
    Can Connect?        Systemlink Only
    Match with others?  Yes
    Local servers only? No
    Systemlink Working? With Radmin VPN, also doesn't require servers
https://github.com/AdrianCassar/xenia-canary/wiki
    
# Known issues
* lights rendering through the walls<br>
Use the `patches` to fix it.

### Recommended Settings
    use_dedicated_xma_thread = false
    use_new_decoder = true
    (Fixes missing or broken audio)

    d3d12_readback_resolve = true
    (Fixes the bright bloom)

    controller_hotkeys = true
    (Turn off Readback_Resolve with A + Guide Button after a few seconds)