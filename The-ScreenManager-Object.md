The `ScreenManager` is the backbone of any game written in the FangEngine. This class handles all the screens, dialog boxes, events and graphics options in your game.

## Constructor
To instantiate the `ScreenManager`, simply run the following code snippet:
```python
import FangEngine

game = FangEngine.ScreenManager()
```

The `ScreenManager` constructor can take any of the following arguments. Note that each of them are optional and the default value is in parentheses.
- `screen_w` (800) - The width of the screen (note that if the user resizes the screen or enters full screen mode, this will be scaled automatically)
- `screen_h` (450) - The height of the screen (note that if the user resizes the screen or enters full screen mode, this will be scaled automatically)
- `fullscreen` (False) - If the application should start in fullscreen mode
- `monitor` (0) - If fullscreen is enabled, this number determines which monitor the window will open on
- `show_cursor` (True) - If the cursor should be shown. This can easily be changed later
- `caption` ("FangEngine Application") - The window title
- `framerate_cap` (60) - The maximum framerate. Note that all movement should be time based and this should not have an impact on the speed at which objects move.
- `icon_path` (None) - The path to the window icon (.png format)

## Graphics Options
I would strongly advise against setting the `fullscreen`, `monitor` and `framerate_cap` parameters. This should be something the user is allowed to pick. To make this as convenient as possible, we created a method called `show_graphics_options` which launches a form so the user can set this to whatever they wish. To use, simply call:
```python
game.show_graphics_options()
```

This method takes the following two optional parameters. If unspecified, the same values will be used from the constructor.
- `caption` - The window title
- `icon_path` - The path to the window icon (.png format)

It is recommended that this is the last method to be called, right before calling the `start` method for a more consistent loading sequence.