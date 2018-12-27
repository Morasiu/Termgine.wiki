# Border

Wraps [`GameObject`](GameObject) with border.

```cs
public class Border : GameObject
```

## Contructors

```cs
public Border(GameObject gameObject, char borderColor)
```

Wraps given [`GameObject`](GameObject) with `Simple` border and given color.


### Parameters

*`gameObject`* [`GameObject`](GameObject)

Gameobject to wrap with border.


*`color`* `char`

Color of the border. See [`ColorMask`](ColorMask) for more information.
<br>

```cs
public Border(GameObject gameObject, char borderColor, BorderType borderType)
```

Wraps given [`GameObject`](GameObject) with `borderType` from enum and given `color`. See [`ColorMask`](ColorMask) for more information.


### Parameters

*`gameObject`* [`GameObject`](GameObject)

Gameobject to wrap with border.


*`color`* `char`

Color of the border. See [`ColorMask`](ColorMask) for more information.

*`borderType`* `BorderType`

Type of border. Available: `Simple`, `Extended`, `DoubleExtended`

## Properties

```cs
public BorderType BorderType { get; }
```

Current `BorderType`.

> Note: See [`GameObject`](GameObject) for more properties.

## Methods

> Note: See [`GameObject`](GameObject) for more methods.


## BorderType

```cs
public enum BorderType {
    Simple,
    Extended,
    DoubleExtended
}
```

Enum that represents types of border.

* `Simple` - simple border with basic ASCII characters.
    Exmaple:
    ```
    +--+
    |  |
    +--+
    ```
* `Extended` - advanced border with extended ASCII characters.
    Exmaple:
    ```cs
    ┌───┐
    │   │
    └───┘
    ```
*  `Simple` - advanced **double** border with extended ASCII characters.
    Exmaple:
    ```
    ╔═══╗
    ║   ║
    ╚═══╝
    ```