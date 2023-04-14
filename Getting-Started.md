# What is Slimefun Server Essentials?
Slimefun Server Essentials, or SSE, is a server-side plugin used to provide information to Minecraft Clients with the Slimefun Essentials, or SE, mod installed.

### What does it do? (All options are configurable)
- SSE can send what Slimefun Addons a Server has installed
- SSE can tell the client what blocks are slimefun blocks, allowing for custom block textures
- SSE can export Slimefun Items & Recipes to .json files for the SE mod to load.

# Usage
SSE can be used to export all of the Slimefun Items & Recipes for said Items through it's commands
For a detailed walk through see: [Exporting](https://github.com/JustAHuman-xD/SlimefunServerEssentials/wiki/Exporting)

# Configuration
SSE's `config.yml` comes equipped with options to enable or disable all of SSE's functionality! <br> <br>

```yaml
# Should SSE tell Clients what Addons are Installed? (default: true)
automatic-addons: true

# Any addons SSE should not tell Addons are Installed, Only applied if automatic-addons is set to true
addon-blacklist: []

# Should SSE tell Clients what blocks are Slimefun Blocks? (default: true)
custom-block-textures: true
```