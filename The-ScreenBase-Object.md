The `ScreenBase` object is the class which all screens inherit from. If is a very empty class with a few helper methods. This emptiness is so you can  create your own room types or start with an empty slate. The `ScreenBase` does not even support `GameObjects`. For that you will need the `ObjectBaseScreen`.

It is **Very** important that you always call the super method when overloading an event. While this does not matter too much for the `ScreenBase`, some child classes need to be informed of different events to work properly.

## Abstract (Mandatory) Methods
The following are the list of events which you MUST implement in order to instantiate a room:
- `handle_input(keys: list, mouse: tuple, delta_t: float)` - This method is executed every frame and contains the current state of the keyboard (the index of a key is its ASCII value. You can use the Pygame key constants for this), the state of the mouse, and the number of seconds since the last time this event was triggered (for time-based movement)
* `update(self, delta_t: float)` - This method should handle the updating of states in the screen. `delta_t` is the number of seconds since the last time this event was triggered (for time-based movement)
* `render(self, buffer: pygame.Surface)` is called each frame. It should handle all drawing events. The buffer which is passed as a parameter is a Pygame Surface which you should do all the drawing with

## Available Events
The following is a list of events available in the `ScreenBase` class, and all its child classes/derivatives (excluding the ones listed above). Most of these events are ones emitted by Pygame. For more information on those events, please visit https://www.pygame.org/docs/ref/event.html
- `on_create(self)` - This event is run once and only once when the screen is registered into the `GameManager`
- `on_message_receive(self, message: str, sender)` - This event is triggered when something in the screen broadcasts a message.
- `on_key_down(self, unicode, key, mod)` - This event is triggered when a key on the keyboard changes to the down state
- `on_key_up(self, key, mod)` - This event is triggered when a key on the keyboard changes to the up state
- `on_mouse_motion(self, pos, rel, buttons)` - This event is triggered whenever the user moves the mouse cursor
- `on_mouse_button_up(self, pos, button)` - This event is triggered when a button on the mouse changes to the up state
- `on_mouse_button_down(self, pos, button)` - This event is triggered when a button on the mouse changes to the down state
- `on_joystick_axis_motion(self, joystick, axis, value)` - Joystick event
- `on_joystick_ball_motion(self, joystick, ball, rel)` - Joystick event
- `on_joystick_hat_motion(self, joystick, hat, value)` - Joystick event
- `on_joystick_button_up(self, joystick, button)` - Joystick event
- `on_joystick_button_down(self, joystick, button)` - Joystick event
- `on_screen_enter(self, previous_screen: str)` - This event is triggered whenever this screen is entered. `previous_screen` will be `None` if this is the first screen to be opened
- `on_screen_leave(self, next_screen: str)` - This event is triggered when this screen is left. The `on_screen_leave` event is triggered before the `on_screen_enter` event of the next room
 
## Other Methods
In addition to those events, there are additional helper methods you can use. For this, you can check out the official documentation on the ScreenBase object over at https://cpsuperstore.github.io/FangEngineDocs/FangEngine.screen_manager.base_screen.html.
