This plugin has almost full native support for MDL files in Godot, with some known issues:
1. Non-static prop models may have incorrect orientation.
2. The collision model may also have incorrect orientation.

## How to import MDL?
All you need to do is copy the MDL file itself along with its additional files `*.dx90.vtx` (or just `*.vtx`), `.vvd`, `.phy` into the target folder specified in the config - `models.target_folder` field. By default, it is `res://` (since all `prop_*` entities already include the `models` folder at the beginning of the path).

## How to create MDL files?
There are several options to create MDL files:
- [GodotMDL](https://github.com/TheBreadPerson/godotmdl/) - MDL Creation by one click by [@TheBreadPerson](https://github.com/TheBreadPerson)
- [Crowbar Tool](https://github.com/ZeqMacaw/Crowbar) - For manual creation by [@ZeqMacaw](https://github.com/ZeqMacaw)
- [AutoMDL](https://github.com/NvC-DmN-CH/AutoMDL) - A Blender plugin for autocompiling MDL files by [@NvC-DmN-CH](https://github.com/NvC-DmN-CH)
- [SourceOps](https://github.com/bonjorno7/SourceOps) - A Blender plugin for MDL creation by [@bonjorno7](https://github.com/bonjorno7)

## Import options
You can modify import options for each model.
<p align="center">
<img src="https://github.com/user-attachments/assets/03f3a406-948e-4607-adca-b1ab63ea5551" />
</p>

### Use global scale
If enabled, the importer will use the scale from the config; otherwise, it will use the scale from the field below.

### Additional rotation
If you notice that the imported model has incorrect orientation, you can fix it by adjusting this field and reimporting.

### Occlusion culling
If you use occlusion culling, you can enable the occluder for the model. It uses the collision model for occluder generation if `Primitive Occluder` is disabled. If `Primitive Occluder` is enabled, instead of using the collision model, it creates a cube with the specified `Primitive Occluder Scale`.

## Skins
You can apply a skin only via GDScript by using `MDLCombiner.apply_skin(mesh_instance: MeshInstance3D, skin_index: int)`. This method can be applied only to MeshInstances3D created by the importer. See an example [here](https://github.com/H2xDev/GodotVMF/blob/master/addons/godotvmf/entities/prop_studio.gd#L47).


>[!important]
> In versions below 2.1.7, use `MDLMeshGenerator` instead of `MDLCombiner`.