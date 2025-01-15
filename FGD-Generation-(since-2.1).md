By turning on plugin `GodotVMF - FGD Generator` you'll be able to generate FGD files based on your implemented entities. To get the implemented appeared in the FGD you need to define some constants in the script.

```gdscript
@tool
class_name func_some_entity
extends ValveIONode

# This line makes this entity exposed into the FGD file.
# SolidClass means it's a brush entity
# PointClass meants it's a point entity
const ENTITY_DEFINE = "SolidClass"
const ENTITY_DESCRIPTION = "Description of the entity"

# Defines base properties for the entity
const ENTITY_BASE = "Targetname, Origin, Angles"
```

## Flags

All constants started with prefix `FLAG_` will be identified as flags

```gdscript
# func_some_entity.gd

const FLAG_START_DISABLED = 1
const FLAG_SOME_FLAG = 2
const FLAG_ANOTHER_ONE = 4
```

## Properties
Property names that are in `ENTITY_EXPOSED_PROPERTIES` array will be exposed into the FGD file with specified types:
```gdscript
# func_some_entity.gd

const ENTITY_EXPOSED_PROPERTIES = ["property_1", "property_2", "property_3"];

# Will be presented in the FGD as "integer"
var property_1: int = 10;

# Will be presented in the FGD as "float"
var property_2: float = 10.0;

# Will be presented in the FGD as target_destination
var property_3: Node;

# Will be presented in the FGD as choices with 0 and 1 values
var property_4: bool;
```

## Outputs
Signals will be presented as outputs
```gdscript
# func_some_entity.gd

signal OnBreak()
signal OnStartTouch()
```

## Inputs
Methods named in PascalCase will be identified as **inputs**
```gdscript
# func_some_entity.gd

# Argument started with "_" will be identified as "void"
func Enable(_param): pass;
func Disable(_param): pass;
func Toggle(_param): pass;

# If target_destination defined then in the value field in hammer will be an entity selector
func RemoveEntity(target_destination): pass;
```