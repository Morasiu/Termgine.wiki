# Scene

Container, which use many `GameObject` to create `Content` and `ColorMask` based on `GameObjects` `Content`, `ColorMask` and `Position`. See [GameObject](Gameobject) for more information.

```cs
public class Scene
```

## Properties

### Width

Represents current scene width (in [chars](Char)).
Default is `Console.WindowWidth`.

```cs
public int Width { get; set; }
```

### Height

Represents current scene height (in [chars](Char)).
Default is `Console.WindowHeight`.

```cs
public int Height { get; set; }
```

### GameObjects

List of all [`GameObject`](GameObject) attached to this scene.

```cs
public List<GameObject> GameObjects { get; set; }
```

### Content

Returns current scene content based on `Content` and `Position` of all [`GameObject`](GameObject) in `GameObjects` list.

> Note: Every time `get` is called, it recreates content.

```cs
public string Content { get; }
```

### ColorMask

Returns current scene content based on `ColorMask` and `Position` of all [`GameObject`](GameObject) in `GameObjects` list.

> Note: Every time `get` is called, it recreates content.

```cs
public string ColorMask { get; }
```

## Methods

### AddObject()

Adds `GameObject` to scene. Aslo adds it's `Content` and `ColorMask` to scene `Content` and `ColorMask` based on position.

```cs
public void AddObject(GameObject gameObject)
```

#### Paramters

*`gameObject`* [`GameObject`](GameObject)

GameObject. which will be added to scene

#### Exception

* `ArgumentException` - if gameObject position is set outside the scene.