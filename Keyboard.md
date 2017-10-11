# Keyboard

Simput provides a SimpleKeyboard class, accessible through `Input.Keyboard`. SimpleKeyboard contains methods to check for key states, as well as a way of receiving character level input. 

### Keys

To check for the state of a Key use the **Is** and **Was** methods. 

**Is** methods determine the state of a key currently.

**Was** methods determine if the state of a key changed this frame.

* `WasKeyPressed(Keys key);`
* `WasKeyReleased(Keys key);`
* `IsKeyDown(Keys key);`
* `IsKeyUp(Keys key);`

### Character Input (*Windows/Linux Only*)

*Character input currently uses Monogame's Game.Window.TextInput which only supports Windows/Linux*

To receive character input as it occurs you can assign an object as the CharInputSubscriber.

The CharInputSubscriber must implement IKeyboardSubscriber. It will be passed characters or control commands as they are entered by the user.

```csharp
var textBox = new TextBox(); //Implements IKeyboardSubscriber
Input.Keyboard.CharInputSubscriber = textbox;

class TextBox() : IKeyboardSubscriber
{
	string Text;
  	public void OnCharEntered(char character, Keys key)
  	{
  		Text += character;
  	}
  
  	public void OnControlEntered(ControlCode code)
  	{
    	if(code == ControlCode.Ctrl_A)
    	{
          	SelectAll();
    	}
  	}
}
```

*Note: IKeyboardSubscriber currently is only sent ctrl codes and characters. You must handle backspace and other non-character keys separately.*

###### Why not an event?

1. Monogame already contains Game.Window.TextInput if you need an event to subscribe to.
2. An interface is used to support the idea that only one object should be receiving character-level input at a time.

A good example is GUI systems. You only ever want one GUI element receiving text input at a time, (text-box, text-area, etc). Using the CharInputSubscriber it's as easy as assigning the text-box with focus as the subscriber, which will remove the previous text-box.

