Let's assume you want to launch a map you made like on Source Engine. Create a scene `scenes/map.tscn`, script `map.gd` (the code below) and assign the script onto the scene root node.

## Additional setup for Hammer
1. Open Tools -> Options -> Build programs tab. In `Game Executable` specify path to the Godot Engine launcher.

For example:

`$SteamUserDir\Godot Engine\Godot_v4.4.1-stable_win64.exe`

1. Open Run Map window (F9).
    - Click "Edit" and add new configuration.
    - Select the created configuration in `Configurations` field
    - Click "New" and add into `Command` field this - `$game_exe`
    - Add into `Parameters` field this `--path $gamedir scenes/map.tscn --vmf $file`

## Code

```gdscript
# map.gd

extends Node3D;
class_name MapScene;

@export var default_map_name: String = "hammerous_course_v01";

const PROCESS_FILE = ".current_process";

static var instance: MapScene;
static func log(text: String):
	if instance: return;
	instance.message(text);

func kill_existing_process():
	var pid = FileAccess.open(PROCESS_FILE, FileAccess.READ);
	if pid:
		var processToKill = int(pid.get_line());

		if processToKill:
			print("Killing existing process: {0}".format([pid.get_line()]));
			OS.kill(processToKill);

		pid.close();

	var file = FileAccess.open(PROCESS_FILE, FileAccess.WRITE);
	file.store_string(str(OS.get_process_id()));
	file.close();

func launch_map():
	var args = OS.get_cmdline_args();
	var vmf_arg = args.find("--vmf");
	var map_name = default_map_name;

	if vmf_arg != -1:
		map_name = args[vmf_arg + 1];
	
	var map_path = "res://maps/{0}.vmf".format([map_name]);

	if (FileAccess.file_exists(map_path) == false):
		push_error("Map file not found: {0}".format([map_path]));
		return;

	print("Loading map: {0}".format([map_path]));

	var vmf = VMFNode.new();
	var scene = get_tree().current_scene;

	scene.add_child(vmf);

	vmf.vmf = map_path;
	vmf.name = map_name;
	vmf.save_geometry = false;
	vmf.save_collision = false;
	vmf.is_runtime = true;
	vmf.import_map();
	vmf.set_owner(scene);

func _ready():
	instance = self;

	kill_existing_process();
	launch_map();

func _process(_delta):
	if Input.is_action_just_pressed("ui_cancel"):
		DirAccess.remove_absolute(PROCESS_FILE);
		get_tree().quit();

```