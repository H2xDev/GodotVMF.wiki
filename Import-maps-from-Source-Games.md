For example we're going to import a maps from Half-life 2.

1. Unpack materials VMT/VTF and models from the game's VPKs. You can do this with [GCFScape](https://nemstools.github.io/pages/GCFScape-Download.html)  
    1.1. Open this tool and unpack VPKs that have postfix *name*_dir.vpk. Usually you need `*_misc` and `*_textures`.

2. Open the project settings (don't forget to enable `Advanced settings`) and update the following fields:
- GodotVMF -> Import -> Gameinfo Path - `SteamFolder/steamapps/common/Half-Life 2/hl2`
- GodotVMF -> Materials -> Import mode - `Import from the gameinfo folder`
- GodotVMF -> Models -> Import - `true`

3. Decompile some map from the game or create a new one.
4. Try to import it in the godot project with `VMFNode`