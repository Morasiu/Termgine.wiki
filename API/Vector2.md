# Vector2

Struct, that represends coordinates.

```cs
public struct Vector2
```

## Constructor

Creates new `Vector2` with given coorindates

```cs
public Vector2(int x, int y)
```

### Paramters

*`x`* `int`

Horizontal coordinate.

*`y`* `int`

Vertical coordinate.


## Static


### Zero

`Vector2.Zero`

Repreents `Vector2` with coordinates (0, 0).

```cs
public static Vector2 Zero
```

### Up

`Vector2.Up`

Repreents `Vector2` with coordinates (0, 1), because screen starts at left top corner.

```cs
public static Vector2 Up
```

### Down

`Vector2.Down`

Repreents `Vector2` with coordinates (0, 1).

```cs
public static Vector2 Down
```

### Left

`Vector2.Left`

Repreents `Vector2` with coordinates (-1, 0).

```cs
public static Vector2 Left
```

### Right

`Vector2.Right`

Repreents `Vector2` with coordinates (1, 0).

```cs
public static Vector2 Right
```

### One

`Vector2.One`

Repreents `Vector2` with coordinates (1, 1).

```cs
public static Vector2 One
```

## Properties

### X

Represents horizontal coordinate.

```cs
public int X { get; set; }
```

### Y

Represents vertical coordinate.

```cs
public int Y { get; set; }
```

### Operators

`Vector2` works with `int` and `tuples`


#### Exmaple

```cs
myImage.Position += Vector2.Right * 5; // move image to right by 5 "chars"
```

```cs
var myVector+= new Vector2(1, 1) - (5, 5); // Quickly substract something from Vector2
```