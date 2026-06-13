<img align="right" width="267" height="400" src="https://cdn2.steamgriddb.com/grid/d4a65d5fdc8766cf2c55e8267c5d7c72.png"><br>
# Description 📄<br>
**DARK SOULS™ II brings the franchise’s renowned obscurity & gripping gameplay innovations to both single and multiplayer experiences.
Join the dark journey and experience overwhelming enemy encounters, diabolical hazards, and the unrelenting challenge that only FROM SOFTWARE can deliver.**<br>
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
None afaik

### Recommended Settings 🔧
    readback_resolve = "fast"
    (Needed for save game and NPC summons portraits to render correctly.)

    occlusion_query = "strict"
    (Prevents flickering and stops scenery popping in and out of view.)

    render_target_path_d3d12 = "rov"
    (Fixes some walls near bonfires, walls in McDuff's room and some surfaces in No Man's Wharf when illuminated flicker but performance will drop.)

    use_dedicated_xma_thread = false
    xma_decoder = "new"
    (Fixes audio stuff.)