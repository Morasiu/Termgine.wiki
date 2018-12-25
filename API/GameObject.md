# GameObject

Class that represents object in scene. Contains:

* `Position`
* `Content`
* `ColorMask`

```cs
public class GameObject
```

## Constructors

* Creates empty game object at position [`Vector2.Zero`](Vector2) (0, 0).

```cs
public GameObject()
```
* Crates game object at `position` with given `content` and **default** (`white`) `colorMask`.

```cs
public GameObject(Vector2 position, string content)
```

* Crates game object at `position` with given `content` and `colorMask`. See [`ColorMask`](ColorMask) for more information.

```cs 
public GameObject(Vector2 position, string content, string colorMask)
```

* Crates game object at `position` with given `content` and `colorMask` sets to given [`Color`](ColorMask). See [`ColorMask`](ColorMask) for more information.

```cs 
public GameObject(Vector2 position, string content, char color)
```

## Properties

### Position

Represents current `GameObject` position. It cannot be less that (0, 0)

```cs
public Vector2 Position { get; set; }
```

#### Exception

* `ArgumentOutOfRangeException` - throw, when at least one of coordinates is less than 0.
  
### Content

Repreents GameObject content in `string`.

```cs
public string Content { get; set; }
```

### ColorMask

Represents GameObject color mask in `string`, which ***should*** have same size as `Content`.

```cs
public string ColorMask { get; set; }
```

// TODO Finish it