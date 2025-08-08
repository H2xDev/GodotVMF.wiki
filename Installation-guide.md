[Quick Setup Tutorial](https://www.youtube.com/watch?v=QqeAfOaABUI)

## First step - installing main part of the plugin
There are two options:
* quick and easy installation via AssetLib (stable version);
* manual installation from Github (you can get experimental versions of the plugin).

### AssetLib way:
1. Open your Godot project, go to AssetLib tab, click on the GodotVMF and click download:

![изображение](https://github.com/user-attachments/assets/17338d8a-e24e-4597-b37a-c3eff2293935)

2. Wait until the plugin finishes loading:

![изображение](https://github.com/user-attachments/assets/6afc1361-1551-4727-a2ad-5beb79e811d4)

3. When the download is complete, you will see a window like this with a scary red inscription.

**Don't worry, this is completely fine!**

**Just click the "Install" button.**

![изображение](https://github.com/user-attachments/assets/903ef56b-bafb-4314-a0e6-8f99d693ea6a)

4. After installation you will see a window about successful installation, but at the same time you will see a bunch of terrible red errors in the console.

**Don't worry, this is also normal :)**

![изображение](https://github.com/user-attachments/assets/bb605b7e-e71b-42c5-8b24-f53890d5675b)

5. But that's not all! Now we need to go and enable plugins.
Go to the Project -> Project Settings tab.

![изображение](https://github.com/user-attachments/assets/cb0c42f5-86b9-41ff-9db2-422b7af98d25)

In the window that opens, go to the Plugins tab and enable the checkboxes you need.

> [!IMPORTANT]
> Material Sync is an optional helper tool.
> 
> It is not needed for the main part of the plugin to work.
> 
> See more: https://github.com/H2xDev/GodotVMF/wiki/Materials#Material-sync

> [!IMPORTANT]
> FGD Generator is an optional helper tool.
> 
> It is not needed for the main part of the plugin to work.


![изображение](https://github.com/user-attachments/assets/05209eba-7806-4d3c-9ef3-6e3885ac709e)


You will see windows with reimporting assets - this is normal, wait for the download to finish.

![изображение](https://github.com/user-attachments/assets/ade1325c-aeb3-4fe1-b415-d86bb0e5c16a)

6. Now we save all scenes and restart the project.

7. After restarting the project, the example scene should open without any problems:

![изображение](https://github.com/user-attachments/assets/8a70cbc5-d4fd-4680-bb5c-0834056d31dc)

8. Great, we've installed the plugin itself!
At this point, you can already use it with the default settings, but it is recommended to read the rest of the article about configuring Hammer and the plugin config file.

9. If you see this error in the console:

`ERROR: core/variant/variant_utility.cpp:1098 - vtfcmd not set in vmf.config.json`

Then you need to add a line with the path to vtfcmd to the plugin config file.
This happens if you have enabled the material-sync tool.
More info here: https://github.com/H2xDev/GodotVMF/wiki/Materials#Material-sync


### Manual-Github way:

Move the `addons/godotvmf` folder into the same folder of your project and activate it in your project settings. 
> [!IMPORTANT]
> Possibly you'll have errors once you installed the plugin. Just restart the project.  
> Project -> Reload Current Project

GodotVMF - Material Sync - is a plugin that automatically converts all godot materials in `target_folder` into VMT/VTF. Don't turn it on if you don't need this feature. [See more](Materials#Material-sync)

## Second step - Hammer configuration
1. Download Source SDK Base 2013 (Singleplayer or Multiplayer).

2. Download [Hammer++](https://ficool2.github.io/HammerPlusPlus-Website/) and put all files into SDK Base 'hl2/bin' folder, for example: `SteamFolder/steamapps/common/Source SDK Base 2013 Singleplayer/hl2/bin`
> [!IMPORTANT]
> A regular Hammer should work too, but stability is not guaranteed.
> 
> The processing speed will be slower, the quality of the final geometry will be worse (vertex locations). This is because the brush geometry data format in the VMF file is slightly different.

3. Download [the blank mod folder](https://drive.google.com/drive/folders/1Vitm-praILoZvS5oDnv6yxtsW7pLSBtq) and put everything inside your project.
>[!WARNING]
> If you have issues with Hammer work - it may be related to shaders from the blank mod.
> 
> To fix these issues, replace the shaders from the blank mod with the current shaders of the project's 'hl2_misc_dir.vpk' from which you take Hammer.
> 
> For example, 'Team Fortress 2\hl2\hl2_misc_dir.vpk\shaders' or 'Half-Life 2\hl2\hl2_misc_dir.vpk\shaders'
> 
> To open .vpk files you can use [GCFScape](https://nemstools.github.io/pages/GCFScape-Download.html) or [VPKEdit](https://github.com/craftablescience/VPKEdit/releases/latest) (recommended).

4. Launch Hammer++ and configure it (Tools -> Options):
- Game Executable Directory - `path_to_your_project`
- Game Directory - `path_to_your_project`
- Hammer VMF Directory - `path_to_your_project/mapsrc` - usually some Source Engine developers create `mapsrc` folder where sources of maps are placed
- Prefab Directory - `path_to_your_project/mapsrc/prefabs`

5. That's it!

>[!IMPORTANT]
> You can also set Run Map settings to launch levels for testing directly without leaving Hammer:
> 
> https://github.com/H2xDev/GodotVMF/wiki/Launch-maps-from-hammer

## Third step - Config file
Before work with the plugin you can create in the root of the project a file `vmf.config.json`.
>[!IMPORTANT]
> In the latest versions of the plugin (and without using materials-sync), the presence of this file is not required - default settings will be taken.

Default config:  
```jsonc
{
	"gameinfo_path": "res://",
        "vtfcmd": "res://tools/vtfcmd/VTFCmd.exe", // ONLY IF YOU USE THE MATERIAL-SYNC TOOL!

	"import": {
		"scale": 0.02,
		"generate_collision": true,
		"generate_lightmap_uv2": true,
		"lightmap_texel_size": 0.4,
		"instances_folder": "res://instances",
		"entities_folder": "res://entities",
		"geometry_folder": "res://geometry",
		"use_navigation_mesh": true,
		"navigation_mesh_preset": "res://presets/navigation_mesh.tres",
		"entity_aliases": {
			"npc_ghost": "res://objects/npc_ghost/npc_ghost.tscn"
		}
	},

	"models": {
		"import": true,
		"lightmap_texel_size": 0.4,
		"target_folder": "res://"
	},

	"materials": {
		"import_mode": 1,
		"ignore": [
			"TOOLS/TOOLSNODRAW",
			"TOOLS/TOOLSSKYBOX",
			"TOOLS/TOOLSINVISIBLE"
		],
		"fallback_material": null,
		"default_texture_size": 512,
		"target_folder": "res://materials"
	}
}

```

- `gameinfo_path` - The source mod path where resources placed to work with hammer.

- `import`
    - `scale` - In case you need to convert Valve's metrics to yours.
    - `generate_collision` - If `true` then generates `CollisionShape3D` for imported geometry (except brush entities) by using trimesh shape.
    - `generate_lightmap_uv2` - If `true` then generates UV2 to enable light baking.
    - `lightmap_texel_size` - Size of each texel in the lightmap for more precise light baking (use with caution, very low values can cause crash).
    - `instances_folder` - Path inside the project where imported instances be placed.
    - `entities_folder` - Path inside the project where importer will grab entities during import.
    - `geometry_folder` - Path where the importer will store any mesh or collision resource that is generated.
    - `use_navigation_mesh` - If true, then generates navigation mesh for the generated geometry
    - `navigation_mesh_preset` - Path to the [NavigationMesh](https://docs.godotengine.org/en/stable/classes/class_navigationmesh.html#class-navigationmesh) resource that will be used for generated navigation mesh instead of default settings
    - `entity_aliases` - In case you don't want to place some entities inside the entities folder you can use aliases
- `models`
    - `import` - If `true` then importer will try to import models from the mod's folder.
    - `lightmap_texel_size` - If `true` then generates UV2 for static props for light baking (global default value, can be overridden by eponymous keyvalue in `prop_static` entity, which can be manually added using `Add` button in object properties).
    - `target_folder` - Path inside the project where imported models be placed. In default config it's root because all model paths in `prop_static` already have `models` folder specified
- `material`
    - `import_mode` - The mode of importing materials
        - 0 - Use existing
        - 1 - Import directly from mod folder. Already imported materials will be ignored.
    - `ignore` - List of materials that should be ignored during import.
    - `fallback_material` - Path to the material *.tres that will be used as a fallback for ignored materials.
    - `default_texture_size` - The size of the texture that will be used in case of missing texture.
    - `target_folder` - Path inside the project where imported materials be placed.

