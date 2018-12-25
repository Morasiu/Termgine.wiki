# Display class

`Display` class is responsible for managing buffer and console window. 

```cs
public class Display
```

> It's recommended to have only one display in game.


`Display` is using `Content` and `ColorMask` from `CurrentScene` to draws everthing and color it with `ColorMask`. See `Colors`(Colors) for more information.

Resolution is measured in `chars`, since console window can only print ASCII symbols. 

## Static

### MaxHeight

Return max height of current console window. It's using [`Console.Console.LargestWindowHeight`](https://docs.microsoft.com/en-us/dotnet/api/system.console.largestwindowheight)

```cs
public static int MaxHeight
```

### MaxWidth

Return max width of current console window. It's using [`Console.Console.LargestWindowWidth`](https://docs.microsoft.com/en-us/dotnet/api/system.console.largestwindowwidth)

```cs
public static int MaxWidth
```

## Properties

### Height

Actual window height.

```cs
public int Height { get; }
```

### Width

Actual widnow width.

```cs
public int Width { get; }
```

### Scenes

List of all scenes assigned to this Display. See [Scene](Scene) for more information.

```cs
public List<Scene> Scenes { get; set; }
```

### CurrentScene

Represents active scene. See [Scene](Scene) for more information.

```cs
public Scene CurrentScene { get; set; }
```

### BackgroundColor

Return current background color as [`ConsoleColor`](https://docs.microsoft.com/en-us/dotnet/api/system.consolecolor)

```cs
public ConsoleColor BackgroundColor { get; }
```

### Center

Returns center of current display. See [Vector2](Vector2) for more information.

```cs
public Vector2 Center { get;}
```

### LeftTopCorner

Return left top corner of the screen. See [Vector2](Vector2) for more information.

```cs
public Vector2 LeftTopCorner { get; }
```

### RightTopCorner

Return right top corner of the screen. See [Vector2](Vector2) for more information.

```cs
public Vector2 RightTopCorner { get; }
```

### LeftBottomCorner

Return left bottom corner of the screen. See [Vector2](Vector2) for more information.

```cs
public Vector2 LeftBottomCorner { get; }
```

### RightBottomCorner

Return right bottom corner of the screen. See [Vector2](Vector2) for more information.

```cs
public Vector2 RightBottomCorner { get; }
```

## Methods

### AddScene()

Add `Scene` to `Scenes` list. If it is first `Scene`, sets `CurrentScene` to this `Scene`

>Remeber to set `CurrentScene` property if you want to change `Scene`.

```cs
public void AddScene(Scene scene)
```

#### Paramters

*`scene`* [`Scene`](Scene)

`Scene`, which will be added to `Scenes` list.

### Show()

Clear console and draws currently active [`Scene`](Scene) on console screen.

```cs
public void Show()
```

#### Exceptions

* `NullReferenceException` - throw, if `CurrentScene` is null.

### Refresh()

Redraws currently active [`Scene`](Scene).

```cs
public void Refresh()
```

#### Exceptions

* `NullReferenceException` - throw, if `CurrentScene` is null.

### ShowCursor()

Show cursor in terminal window.

```cs
public void ShowCursor()
```

### HideCursor()

Hide cursor in terminal window.

```cs
public void HideCursor()
```

### WaitForKey()

Wait for input from player. Catches one key and didn't show it in terminal window.

```cs
public ConsoleKeyInfo WaitForKey()
```

#### Returns

[`ConsoleKeyInfo`](https://docs.microsoft.com/en-us/dotnet/api/system.consolekeyinfo?view=netcore-2.2)

Key pressed by player.

