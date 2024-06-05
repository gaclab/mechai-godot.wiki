Last edited: June 6 2024

A style guide for you to write a code for the project. This coding style is mainly taken from [GDScript coding style](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html). Our goals are **conciseness**, **readability** and **simplicity**.  

# Formatting 
## Indentation
- Generally, each indent level should be one greater than the block containing it. 
- Use tab instead of four spaces. 
- Use 2 indent levels to distinguish continuation lines from regular code blocks, except arrays, dictionaries, enums. 

***Good***
```GDScript
for i in range(10):
    print("hello") 

effect.interpolate_property(sprite, "transform/scale",
        sprite.get_scale(), Vector2(2.0, 2.0), 0.3,
        Tween.TRANS_QUAD, Tween.EASE_OUT)

var party = [
    "Godot",
    "Godette"
]

var character_dict = {
    "Name": "Bob",
    "Age": 27
}

enum Tiles {
    TILE_BRICK,
    TILE_FLOOR
}
``` 

***Bad***
```GDScript
for i in range(10):
   print("hello")     # < 3 spaces

for i in range(10):
       print("hello")     # < 2 tabs

effect.interpolate_property(sprite, "transform/scale",
    sprite.get_scale(), Vector2(2.0, 2.0), 0.3,    # 1 tab
            Tween.TRANS_QUAD, Tween.EASE_OUT)    # 3 tabs

var party = [
        "Godot",
        "Godette"
]

var character_dict = {
        "Name": "Bob",
        "Age": 27
}

enum Tiles {
        TILE_BRICK,
        TILE_FLOOR
}
``` 

----

## Trailing comma
- Do not use trailing comma on the last element of array, dictionaries, and enums. It will give the sense of where the last element is. 
- This is applied for both multi-lines and single line element.


***Good***
```GDScript
enum Tiles {
    TILE_BRICK,
    TILE_FLOOR
}

enum Tiles { TILE_BRICK, TILE_FLOOR }

```

***Bad***
```GDScript
enum Tiles {
    TILE_BRICK,
    TILE_FLOOR,
}

enum Tiles { TILE_BRICK, TILE_FLOOR, }
```

----

## Multi-lines statements
- Keep individual lines of code under 80 characters. This helps to read the code on small displays and with two scripts opened side-by-side in an external text editor. 
- Never combine multiple statements on a single line, except for ternary operators. 
- Use 2 indent levels for continued lines. Parenthesis `()` could be used. 
- Avoid parentheses in expressions and conditional statements unless necessary for order of operations or wrapping over multiple lines.
- When wrapping multi-lines conditional statement, the `and` & `or` operator should be placed at the end of line. 


***Good***
```GDScript
if position.x > width:
    position.x = 0

if flag:
    print("flagged")

next_state = "idle" if is_on_floor() else "fall"

var angle_degrees = 135
var quadrant = (
        "northeast" if angle_degrees <= 90
        else "southeast" if angle_degrees <= 180
        else "northwest"
)

var position = Vector2(250, 350)
if (
        position.x > 200 and position.x < 400 and 
        position.y > 300 and position.y < 400
):
        pass

if is_colliding():
        queue_free()
```

***Bad***
```GDScript
if position.x > width: position.x = 0

if flag: print("flagged")

var angle_degrees = 135
var quadrant = "northeast" if angle_degrees <= 90 else "southeast" if angle_degrees <= 180 else "northwest"

var position = Vector2(250, 350)
if (position.x > 200 and position.x < 400 
       and position.y > 300 and position.y < 400
): pass

if (is_colliding()):
        queue_free()
```

----

## Boolean Operators 
- Prefer the plain English versions of boolean operators, as they are the most accessible. 
- Use `and` instead of `&&`.
- Use `or` instead of `||`.
- Use `not` instead of `!`.
- Use parentheses around boolean operators to clear any ambiguity.

***Good***
```GDScript
if (foo and bar) or not baz:
        print("condition is true")
```

***Bad***
```GDScript
if foo && bar || !baz:
        print("condition is true")
```

----

## Comments
- Regular comments (#) and documentation comments (##) should start with a space, but not code that you comment out. 
- Region comments is used to cluster the codes according to their functionalities. The comments (#region/ #endregion) must follow that precise syntax, so they should not start with a space.
- Using a space for regular and documentation comments helps differentiate text comments from disabled code.
- Ctrl + K to toggle commenting of selected code. 
- Use a tab or four spaces for inline comment. 

***Good***
```GDScript
# This is a comment.
#print("This is disabled code").   # This is also a comment. 
```

***Bad***
```GDScript
#This is a comment.
# print("This is disabled code") # This is also a bad comment. 
```

----

## Whitespace 
- Always use one space around operators and after commas. Also, avoid extra spaces in dictionary references and function calls.
- If possible, use space to align expressions vertically. 
 
***Good***
```GDScript
position.x = 5
position.y = target_position.y + 10
dict["key"] = 5
my_array    = [4, 5, 6]
print("foo")
```

***Bad***
```GDScript
position.x=5
position.y = mpos.y+10
dict ["key"] = 5
myarray = [4,5,6]
print ("foo")
```

----

## Numbers 
- Don't omit the leading or trailing zero in floating-point numbers. 
- Use lowercase for letters in hexadecimal numbers, as their lower height makes the number easier to read.
- DO not use GDScript's underscores literals to numbers. 

***Good***
```GDScript
var float_number = 0.234
var other_float_number = 13.0
var hex_number = 0xfb8c0b
var small_number = 12345
```

***Bad***
```GDScript
var float_number = .234
var other_float_number = 13.
var hex_number = 0xFB8C0B
var small_number = 12_345
```

----

# Nomenclature 
## File Names
- Use snake_case for file names. For named classes, convert the PascalCase class name to snake_case. 
- This is consistent with how C++ files are named in Godot's source code. This also avoids case sensitivity issues that can crop up when exporting a project from Windows to other platforms.

***Good***
```GDScript
# This file should be saved as `weapon.gd`.
class_name Weapon
extends Node

# This file should be saved as `yaml_parser.gd`.
class_name YAMLParser
extends Object
```

----

## Classes and Nodes
- Use PascalCase for class and node names. 
- Use PascalCase when loading a class into a constant or a variable. 

***Good***
```GDScript
extends CharacterBody3D
const Weapon = preload("res://weapon.gd")
```

----

## Functions and Variables 
- Use snake_case to name functions and variables. 
- Prepend a single underscore (_) to virtual methods functions the user must override, private functions, and private variables. 

***Good***
```GDScript
var particle_effect
func load_level():

var _counter = 0
func _recalculate_path():
```

----

## Signals 
- Use past tense to name signals. 

***Good***
```GDScript
signal door_opened
signal score_changed
```

----

## Constant and Enums 
- Write constants with CONSTANT_CASE, that is to say in all caps with an underscore (_) to separate words. 
- Use PascalCase for enum names and CONSTANT_CASE for their members, as they are constants. 

***Good***
```GDScript
const MAX_SPEED = 200

enum Element {
	EARTH,
	WATER,
	AIR,
	FIRE,
}
```

----

# Code Order 
- This code order follows four rules of thumb:
    1. Properties and signals come first, followed by methods.
    2. Public comes before private.
    3. Virtual callbacks come before the class's interface.
    4. The object's construction and initialization functions, _init and _ready, come before functions that modify the object at runtime.
- Organize GDScript code with the following way on the bottom. It will help developers reading the code for the first time understand how it works, and to avoid errors linked to the order of variable declarations.  

***Good***
```GDScript
01. @tool
02. class_name
03. extends
04. # docstring

05. signals
06. enums
07. constants
08. @export variables
09. public variables
10. private variables
11. @onready variables

12. optional built-in virtual _init method
13. optional built-in virtual _enter_tree() method
14. built-in virtual _ready method
15. remaining built-in virtual methods
16. public methods
17. private methods
18. subclasses
```

---- 

## Class Declaration 
- If the code is meant to run in the editor, place the `@tool` annotation on the first line of the script.
- Follow with the class_name if necessary. You can turn a GDScript file into a global type in your project using this feature. For more information, see [GDScript reference](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html#doc-gdscript).
- Then, add the extends keyword if the class extends a built-in type.
- Following that, you should have the class's optional [documentation comments](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_documentation_comments.html#doc-gdscript-documentation-comments). You can use that to explain the role of your class to your teammates, how it works, and how other developers should use it, for example.

***Good***
```GDScript
class_name MyNode
extends Node
## A brief description of the class's role and functionality.
##
## The description of the script, what it can do,
## and any further detail.
```

----

## Signals and Properties 
- Write signal declarations, followed by properties, that is to say, member variables, after the docstring.
- Enums should come after signals, as you can use them as export hints for other properties.
- Then, write constants, exported variables, public, private, and onready variables, in that order. 
- Note: the GDScript compiler evaluates `onready` variables right before the `_ready` callback. You can use that to cache node dependencies, that is to say, to get child nodes in the scene that your class relies on.

```GDScript
signal player_spawned(position)

enum Jobs {KNIGHT, WIZARD, ROGUE, HEALER, SHAMAN}

const MAX_LIVES = 3

@export var job: Jobs = Jobs.KNIGHT
@export var max_health = 50
@export var attack = 5

var health = max_health:
	set(new_health):
		health = new_health

var _speed = 300.0

@onready var sword = get_node("Sword")
@onready var gun = get_node("Gun")
```

----

## Variables
- Declare variables as close as possible to their first use (keep it ~loyal~ local). This makes it easier to follow the code, without having to scroll too much. 

----

## Methods and Static Functions
- After the class's properties come the methods.
- Start with the `_init()` callback method, that the engine will call upon creating the object in memory. Follow with the `_ready()` callback, that Godot calls when it adds a node to the scene tree.
- These functions should come first because they show how the object is initialized.
- Other built-in virtual callbacks, like `_unhandled_input()` and `_physics_process`, should come next. These control the object's main loop and interactions with the game engine.
- The rest of the class's interface, public and private methods, come after that, in that order.

***Good***
```GDScript
func _init():
	add_to_group("state_machine")


func _ready():
	state_changed.connect(_on_state_changed)
	_state.enter()


func _unhandled_input(event):
	_state.unhandled_input(event)


func transition_to(target_state_path, msg={}):
	if not has_node(target_state_path):
		return

	var target_state = get_node(target_state_path)
	assert(target_state.is_composite == false)

	_state.exit()
	self._state = target_state
	_state.enter(msg)
	Events.player_state_changed.emit(_state.name)


func _on_state_changed(previous, new):
	print("state changed")
	state_changed.emit()
```

---- 

## Static Typing
- To declare a variable's type, use `<variable>: <type>`. 
- To declare the return type of a function, use `-> <type>`.
- In most cases you can let the compiler infer the type, using `:=`. Prefer `:=` when the type is written on the same line as the assignment, otherwise prefer writing the type explicitly.
- In some cases, the type must be stated explicitly. For example, `get_node()` cannot infer a type unless the scene or file of the node is loaded in memory. In this case, you should set the type explicitly. Alternatively, use the `as` keyword to cast the return type, and that type will be used to infer the type of the var. This option is also considered more [type-safe](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/static_typing.html#doc-gdscript-static-typing-safe-lines) than the first.

***Good***
```GDScript
var health: int = 0

func heal(amount: int) -> void:

var health: int = 0 # The type can be int or float, and thus should be stated explicitly.
var direction := Vector3(1, 2, 3) # The type is clearly inferred as Vector3.

@onready var health_bar: ProgressBar = get_node("UI/LifeBar")
@onready var health_bar := get_node("UI/LifeBar") as ProgressBar   # health_bar will be typed as ProgressBar

```

***Bad***
```GDScript
var health := 0 # Typed as int, but it could be that float was intended.
var direction: Vector3 = Vector3(1, 2, 3) # The type hint has redundant information.

# What type is this? It's not immediately clear to the reader, so it's bad.
var value := complex_function()

# The compiler can't infer the exact type and will use Node
# instead of ProgressBar.
@onready var health_bar := get_node("UI/LifeBar")
```