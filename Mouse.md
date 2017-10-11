# Mouse

Simput provides a SimpleMouse class, accessible through Input.Mouse. SimpleMouse contains methods to check for button states, constrain the cursor to the window, use a virtual cursor, and get the cursor position coordinates.

### Mouse Buttons

To check for the state of a Button use the **Is** and **Was** methods.

* WasButtonPressed(MouseButtons button);
* WasButtonReleased(MouseButtons button);
* IsButtonDown(MouseButtons button);
* IsButtonUp(MouseButtons button);

### Position

To get the position of the cursor on the screen, relative to the GameWindow, use the X, and Y fields

```csharp
var cursorX = Input.Mouse.X;
var cursorY = Input.Mouse.Y;
```

##### Cursor Locking

The cursor can be locked so that it always remains in the center of the GameWindow as long as the window is in Focus.

```csharp
Input.Mouse.LockMouseToWindow = true;
```

##### Virtual Cursor

Cursor *locking* uses a virtual cursor to move about while it keeps the actual cursor steady in the center of the window. The *virtual cursor* can be turned on separately in order to contain the cursor within the window, but allow the real cursor to move freely in and out of the window.

```csharp
Input.Mouse.UseVirtualCursor = true;
```

*When Cursor Locking and Virtual Cursor are both enabled the effect is just Cursor Locking.*



