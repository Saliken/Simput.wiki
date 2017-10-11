# Simput Wiki
Simput is easy to use but comes packed with a lot of useful features.

## Design
Simput is split up into two major sections: **Input**, and **PlayerInput**.
* **Input** gives you access to keyboard, mouse, and gamepad features.
* **PlayerInput** let's you map input types to named actions for each player.

In order to begin using either you must Initialize Input and update it every frame.

```csharp
using Simput;
...
void Initialize()
{
  Input.Initialize(game);
}
void Update()
{
  Input.Update();
}
```



### Input

Input is the entry point for accessing information about the keyboard, mouse, or gamepads. It contains an instance of SimpleKeyboard (Keyboard), SimpleMouse (Mouse), and four SimpleGamePad (GamePad).

* Input.Mouse
* Input.Keyboard
* Input.GamePad(PlayerIndex)

Input also contains methods to check if an input was touched; if the values were changed.

* AnyGamePadTouched()
* MouseTouched()
* KeyboardTouched()



### PlayerInput

PlayerInput is a wrapper for four InputMaps, each corresponding to a specific PlayerIndex. 

Each InputMap can be accessed by calling `PlayerInput.Player(PlayerIndex)`  and `PlayerInput.Player_One` is available for easy access to the first player's InputMap (for single player games).

Each InputMap contains methods for querying the state of the various InputActions it contains. PlayerInput also contains methods to query for InputActions:

*Queries player one's InputMap*

* WasActionPressed(ActionName)
* WasActionReleased(ActionName)
* IsActionDown(ActionName)
* IsActionUp(ActionName)

*Queries a specific player's InputMap*

* WasActionPressed(ActionName, PlayerIndex)
* WasActionReleased(ActionName, PlayerIndex)
* IsActionDown(ActionName, PlayerIndex)
* IsActionUp(ActionName, PlayerIndex)