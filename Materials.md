This plugin adds almost full VMT/VTF file support with some extensions. VMT files will be imported as regular StandardMaterial3D except some cases.  

[Quick Video Tutorial](https://www.youtube.com/watch?v=6anSX-sWgW0)

> [!NOTE]
> If you create a Godot Material (`*.tres`) that has the same name and path as some `*.vmt` file then the importer will use **the Godot's one instead.**

## VMT/VTF Creation
|Option|Demo|
|-|-|  
|Convert TRES material into VMT and VTF:|![convert-to-vmt](https://github.com/user-attachments/assets/e3c6a02e-3b7c-4b48-9b31-7cf3b918c2e4)|
|Create a VMT and VTF file from some source image:| ![creating-vmt](https://github.com/user-attachments/assets/2fef12bc-9680-42e5-a599-aef72f54b5ea)|
|Create a blend material from two VMT files:| ![creating-blend-material](https://github.com/user-attachments/assets/9d7f23d1-2f7a-4ebf-bf3c-a62649276ce8)|


## Additional properties for VMT for use in Godot
```VDF
"LightmappedGeneric"
{
  $roughnesstexture "path_to_vtf"
  $metalnesstexture "path_to_vtf"
  $ambientocclusiontexture "path_to_vtf"
  $roughnessfactor 0.7
  $metallnessfactor 0.3
  $specularfactor 0.6
  $ambientocclusionlightaffect 0.43
  $detailblendmode 1 // See blend modes for detail textures of Godot Material
  $emissioncolor "0 255 0 255"
  $emissionenergy 10.3
  $emissionoperator 0 // 0 - add, 1 - multiply
  $texturefilter LINEAR_WITH_MIPMAPS // or NEAREST, LINEAR, NEAREST_WITH_MIPMAPS, NEAREST_WITH_MIPMAPS_ANISOTROPIC, LINEAR_WITH_MIPMAPS_ANISOTROPIC

  $shader "path_to_shader" // This path already includes res:// and by specifying this VMT becomes a ShaderMaterial instead of StandardMaterial3D (example: '"$shader" "shaders/gds/spatial_generic.gdshader"')
  $nextpass "path_to_next_pass_shader" // This path already includes res:// adds VMTShaderBasedMaterial into the `next_pass` property
}
```

## Want to add support a new field for the material?
Create a singleton class named `VMTExtend` in `@tool` mode and define a function with a name of the property you need to have or override.

```gdscript
@tool
extends Node

func basetexture(material: Material, value: Variant):
  if "albedo_texture" not in material: return;
  material.albedo_texture = VTFLoader.get_texture(value);

func emissionenergy(material: Material, value: Variant):
  material.emission_energy_multiplier = value;
```

## Shader materials
For ShaderMaterials (VMTs with `$shader`) all fields from VMT will be moved directly into uniforms:

```glsl
shader_type spatial;

uniform sampler2D basetexture; // albedo
uniform sampler2D selfillummask; // emission map

void fragment() {
  ALBEDO = texture(basetexture, UV).rgb;
  EMISSION = texture(selfillummask, UV).rgb;
}
```
