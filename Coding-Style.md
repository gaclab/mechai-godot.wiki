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

### Line Length 
- Keep individual lines of code under 80 characters. This helps to read the code on small displays and with two scripts opened side-by-side in an external text editor. 
- Never combine multiple statements on a single line, except for ternary operators. 

***Good***
```GDScript
if position.x > width:
    position.x = 0

if flag:
    print("flagged")

next_state = "idle" if is_on_floor() else "fall"    \\ Ternary condition
```

***Bad***
```GDScript
if position.x > width: position.x = 0

if flag: print("flagged")
```
Use 2 indent levels for continued lines. Parenthesis "()" could be used. 
When wrapping multi-lines conditional statement, the `and` & `or` operator should be placed at the end of line. 

***Good***
```GDScript

```

***Bad***
```GDScript

```




## Table of Contents

- [Nomenclature](#nomenclature)
  + [Namespaces](#namespaces)
  + [Classes & Interfaces](#classes--interfaces)
  + [Methods](#methods)
  + [Fields](#fields)
  + [Parameters](#parameters--parameters)
  + [Delegates](#delegates--delegates)
  + [Events](#events--events)
  + [Misc](#misc)
- [Declarations](#declarations)
  + [Access Level Modifiers](#access-level-modifiers)
  + [Fields & Variables](#fields--variables)
  + [Classes](#classes)
  + [Interfaces](#interfaces)
- [Spacing](#spacing)
  + [Indentation](#indentation)
  + [Line Length](#line-length)
  + [Vertical Spacing](#vertical-spacing)
- [Brace Style](#brace-style)
- [Switch Statements](#switch-statements)
- [Language](#language)
- [Copyright Statement](#copyright-statement)
- [Smiley Face](#smiley-face)
- [Credit](#credits)


## Nomenclature

On the whole, naming should follow GDScript standards. First rule in this coding style: please, name things in English.

### Namespaces

Namespaces are all **PascalCase**, multiple words concatenated together, without hyphens ( - ) or underscores ( \_ ). The exception to this rule are acronyms like GUI or HUD, which can be uppercase:

**AVOID**:

```csharp
com.pandonga.vrgame.UI.timer
```

**PREFER**:

```csharp
Pandonga.VRGame.UI.Timer
```

### Classes & Interfaces

Classes and interfaces are written in **PascalCase**. For example `MannaSlider`.

### Methods

Methods are written in **PascalCase**. For example `MethodName()`. 

### Fields

All non-static fields are written **camelCase**. Per Unity convention, this includes **public fields** as well. Except for private. 

For example:

```csharp
public class MyClass {
    public int publicField;
    int packagePrivate;
    private int _myPrivate;
    protected int myProtected;
}
```

**AVOID:**

```csharp
private int myPrivateVariable
```

**PREFER:**

```csharp
private int _myPrivateVariable
```

Static fields are the exception and should be written in **PascalCase**:

```csharp
public static int TheAnswer = 42;
```
### Properties

All properties are written in **PascalCase**. For example:

```csharp
public int PageNumber {
    get { return pageNumber; }
    set { pageNumber = value; }
}
```

### Parameters

Parameters are written in **camelCase**.

**AVOID:**

```csharp
void DoSomething(Vector3 Location)
```

**PREFER:**

```csharp
void DoSomething(Vector3 location)
```

Single character values are to be avoided except for temporary looping variables.

### Actions

Actions are written in **PascalCase**. For example:

```csharp
public event Action<int> ValueChanged;
```

### Misc

In code, acronyms should be treated as words. For example:

**AVOID:**

```csharp
XMLHTTPRequest
String URL
findPostByID
```  

**PREFER:**

```csharp
XmlHttpRequest
String url
findPostById
```

## Declarations

### Access Level Modifiers

Access level modifiers should be explicitly defined for classes, methods and member variables.

### Fields & Variables

Prefer single declaration per line.

**AVOID:**

```csharp
string username, twitterHandle;
```

**PREFER:**

```csharp
string username;
string twitterHandle;
```

### Classes

Exactly one class per source file, although inner classes are encouraged where scoping appropriate.

### Interfaces

All interfaces should be prefaced with the letter **I**. 

**AVOID:**

```csharp
MannaSlider
```

**PREFER:**

```csharp
IMannaSlider
```

## Spacing

Spacing is absolutely important for an easy read. 

**AVOID:**

```csharp
class  Manna;
x = y+z;
Damage = damageArray[i +1];
```

**PREFER:**

```csharp
class Manna;
x = y + z;
Damage = damageArray[i+1];
```

### Indentation

Indentation should be done using tabs, not spaces.  

### Line Length

Lines should be no longer than **100** characters long.

### Vertical Spacing

There should be exactly one blank line between methods to aid in visual clarity 
and organization. Whitespace within methods should separate functionality, but 
having too many sections in a method often means you should refactor into
several methods.


## Brace Style

All braces get their own line as it is a C# convention:

**AVOID:**

```csharp
class MyClass
{
    void DoSomething()
    {
        if (someTest)
        {
          // ...
        }
        else
        {
          // ...
        }
    }
}
```

**PREFER:**

```csharp
class MyClass {
    void DoSomething() {
        if (someTest) {
          // ...
        } else {
          // ...
        }
    }
}
```

Conditional statements are always required to be enclosed with braces,
irrespective of the number of lines required.

**AVOID:**

```csharp
if (someTest)
    doSomething();  

if (someTest) doSomethingElse();
```

**PREFER:**

```csharp
if (someTest) {
    DoSomething();
}  

if (someTest){
    DoSomethingElse();
}
```
## Switch Statements

Switch-statements come with `default` case by default. If the `default` case is never reached, be sure to remove it.

**AVOID:**  
  
```csharp
switch (variable) {
    case 1:
        break;
    case 2:
        break;
    default:
        break;
}
```

**PREFER:**  
  
```csharp
switch (variable) {
    case 1:
        break;
    case 2:
        break;
}
```

## Language

Use US English spelling.

**AVOID:**

```csharp
string colour = "red";
```

**PREFER:**

```csharp
string color = "red";
```

The exception here is `MonoBehaviour` as that's what the class is actually called.

## Copyright Statement


    /*
     * Copyright (c) Pandonga Creatives
     * 
     * Permission is hereby granted, free of charge, to any person obtaining a copy
     * of this documentation files, to deal restriction, including without 
     * limitation the rights to use, copy, modify, merge, publish, distribute, 
     * sublicense, and/or sell copies of the Software, and to permit persons to 
     * whom the Software is furnished to do so.
     */

## Credits

This style guide is edited by [kertaskids](https://github.com/kertaskids) from [Ray Wenderlich](https://github.com/rwenderlich).

