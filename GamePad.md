# GamePad

Simput provides a SimpleGamePad class, accessible through Input.GamePad(PlayerIndex). SimpleGamePad contains methods to check for button states, trigger/analog values, connectivity, and to set vibration.

### Buttons

To check for the state of a button use the **Is** and **Was** methods.

* `WasButtonPressed(Button button)`
* `WasButtonReleased(Button button)`
* `IsButtonDown(Button button)`
* `IsButtonUp(Button button)`

### Analog Sticks

To access the values of the analog sticks use the following properties:

* `.LeftThumbstickX`
* `.LeftThumbstickY`
* `.RightThumbstickX`
* `.RightThumbstickY`

Thumbstick properties will return a float between 0 and 1.

##### Deadzones

Analog sticks have a concept of dead zones, where the values fall off to 0 once they get close enough to it. This is to prevent small values from being reported when the stick isn't being touched but isn't quite perfectly center while resting.

Monogame contains three [dead zone types](https://msdn.microsoft.com/en-us/library/microsoft.xna.framework.input.gamepaddeadzone.aspx):

* None
* Independent Axes
* Circular

###### None

As the name suggests, no dead zone will be applied. This is highly discouraged unless custom dead zone processing is required.

###### Independent Axes

This option will compare each direction of the stick to the dead zone independently.

###### Cirular

This option will compare the combined value of both directions to the dead zone. This is recommended for games where the player or view move in all directions (Top-Down, First Person, etc). 

### Triggers

To access the values of the triggers use the following properties:

* `.LeftTrigger`
* `.RightTrigger`

Trigger properties will return a float between 0 and 1.

### Vibration

To control the vibration use the following methods:

* `.Vibrate(leftAmount, rightAmount);`
* `.Vibrate(leftAmount, rightAmount, durationInMilliseconds);`
* `.StopVibrating();`

Setting a vibration while the gamepad is currently vibrating will cause the previous vibration to be overridden with the new vibration and duration.