# Display class

Display class is responsible for managing buffer and console window.

Exmaple:

```C#
      var mario = "     ██████████        \n" +
                  "    ██████████████████  \n" +
                  "    ██████████████      \n" +
                  "  ████████████████████  \n" +
                  "  ██████████████████████\n" +
                  "  ████████████████████  \n" +
                  "      ██████████████    \n" +
                  "    ██████████████      \n" +
                  "  ████████████████████  \n" +
                  "████████████████████████\n" +
                  "████████████████████████\n" +
                  "████████████████████████\n" +
                  "████████████████████████\n" +
                  "    ██████    ███████   \n" +
                  "  ██████         █████  \n" +
                  "████████         ███████\n";

      var marioColorMask = "      1111111111        \n" +
                           "    111111111111111111  \n" +
                           "    88888833338833      \n" +
                           "  88338833333388333333  \n" +
                           "  8833888833333388333333\n" +
                           "  88883333333388888888  \n" +
                           "      33333333333333    \n" +
                           "    11114411111111      \n" +
                           "  11111144111144111111  \n" +
                           "111111114444444411111111\n" +
                           "333311443344443344113333\n" +
                           "333333444444444444333333\n" +
                           "333344444444444444443333\n" +
                           "    444444    4444444   \n" +
                           "  888888         88888  \n" +
                           "88888888         8888888\n";

    var display = new Display(Display.MaxWidth/2, Display.MaxHeight/2);
    var scene = new Scene();
    var marioImage = new Image(new Vector2(0, 0), mario, marioColorMask);
    scene.AddObject(marioImage);
    display.Show();
   
   // Should print colourful Mario in console.

```

## Constructors

```C#
public Display() // Creates Display with default console size
```
```C#
public Display(int width, int height) // Creates Display with given size. 
```