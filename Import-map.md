1. Create a scene and create inside a new node with class `VMFNode`. 
2. Choose a VMF file to import. Enable the "Use External File" checkbox if you need to browse to a file outside of the Godot resources.
3. Click `import` in the inspector panel or click `Full` in the 3D scene view at the top tool bar.
4. Wait a while...
5. Done!

If you found that something going wrong, check the Output panel first. 
In some cases you can see in the Output panel messages tagged with `[Godot VMF]`. 

## Resources
The "Resource Generation" properties in VMFNode control whether the generated meshes or collision shapes are stored as binary resources inside the project directory (configured via `import.geometry_folder`).
This helps with scene file size and complexity, and improves editor load times.

## Surface props
The collision of the imported map is separated by surface props. It needed in case you want to add different footstep sounds for each surface prop for example. Each StaticBody3D has defined `surface_prop` field in the [metadata](https://docs.godotengine.org/en/stable/classes/class_object.html#class-object-method-get-meta) that you can read via raycasting. 
> [!important]
> Add `$surfaceprop` field into VMT or `surfaceprop` into the metadata section of a Godot material before import a map. 

## Material's compile properties (since 2.1)
Some materials can have `compile` properties starts with `%` (%compilenodraw, %compileclip and so on). You can modify the import behavior by adding a global [singleton](https://docs.godotengine.org/en/stable/tutorials/scripting/singletons_autoload.html) called `VMFExtendTransformer` in `@tool` mode.

```gdscript
@tool
extends Node

var norender_compileclip = true; # All faces with this compile property will be ignored.
var norender_compilenodraw = true;
var norender_compilesky = true;
var norender_compileplayerclip = true;
var norender_compilenpcclip = true;

var nocollision_compilesky = true; # Collision for material that has this compile property will be removed

## Modify solid node that has compileplayerclip property
func compileplayerclip(solid: StaticBody3D):
	solid.collision_layer = 1 << 1
	solid.collision_mask = 1 << 1

func compilenpcclip(solid: StaticBody3D):
	solid.collision_layer = 1 << 2
	solid.collision_mask = 1 << 2
```
