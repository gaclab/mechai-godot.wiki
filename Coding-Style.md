# Coding Style Guide

A style guide for you to write a code for the project. This coding style is mainly taken from [GDScript coding style](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html). Our goals are **conciseness**, **readability** and **simplicity**.  

## Formatting 
### Indentation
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
   print("hello")     // < 3 spaces

for i in range(10):
       print("hello")     //< 2 tabs

effect.interpolate_property(sprite, "transform/scale",
    sprite.get_scale(), Vector2(2.0, 2.0), 0.3,    // 1 tab
            Tween.TRANS_QUAD, Tween.EASE_OUT)    // 3 tabs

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

### Trailing comma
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

### Multi-lines statements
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

### Boolean Operators 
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

### Comments
- Regular comments (#) and documentation comments (##) should start with a space, but not code that you comment out. 
- Region comments is used to cluster the codes according to their functionalities. The comments (#region/ #endregion) must follow that precise syntax, so they should not start with a space.
- Using a space for regular and documentation comments helps differentiate text comments from disabled code.
- Ctrl + K to toggle commenting of selected code. 

***Good***
```GDScript
# This is a comment.
#print("This is disabled code")
```

***Bad***
```GDScript
#This is a comment.
# print("This is disabled code")
```

### Whitespace 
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
### Numbers 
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




--------------
***Good***
```GDScript

```

***Bad***
```GDScript

```
