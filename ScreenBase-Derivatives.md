## Screen Hierarchy
```
ScreenBase
 + ObjectScreen
 |  + BaseGridScreen
 |  + RotatableScreenBase
 |  + BaseTerminalScreen
 |  |  + BaseConsoleScreen
 |  |  |  + SystemConsoleScreen
```
_More screen types coming soon_

For a full method reference, please visit the [FangEngine Documentation](https://cpsuperstore.github.io/FangEngineDocs/index.html).

Note that all the events from `ScreenBase` also apply, but please remember to call the super class' event when overriding a method. Failing to do so may cause various functionality to not work

For example, if overriding the `on_key_up` event in the class called `MyScreen`, you would simply do the following:

```python
def on_key_up(self, key, mod):
    super(MyScreen, self).on_key_up(key, mod)
    ...
```

Note that the super call by no means needs to be the first or last command. It can be called at any point in the method, provided it is called once and only once.

