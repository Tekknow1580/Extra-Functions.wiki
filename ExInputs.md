* All Kinds Of Extra Ways To Get Inputs From The User Using Popup Prompts. 
* No Need To Dedicate A Small Part Of Your GUI For One Time Inputs. 
* Now Including Custom Buttons!
* Bonus : Even More [Customizable!](https://github.com/Tekknow1580/Extra-Functions/wiki/ExInputs-Custom)

# Basic Buttons
Its Basically A Button, With Basic Customizations
<br/>
Used In This Popup Prompts.
<br/>
Now Supporting Custom Click Events.
## Initialize
```csharp
// Create A New Instance
var customButton = new BasicButton(buttonText, theFunOfTheButtnon);
// Create Via A Preset
var customButton = new BasicButton(theFunOfTheButtnon);
```

# Text Input Prompt
A Simple Popup Prompt That Asks For A Text Input.
<br/>
Standard Text Input Prompt.
## Initialize
```csharp
IExInput Input = new TextPrompt(title, promptMessage, defaultValue, basicButtonArray);
```
## Usage
```csharp
// Shows The Prompt And Returns Whether The User Accepted The Prompt Or Canceled
var userRes = Input.Show();
// Value That The User Typed In Or Your Default Value
var value = Input.Value;
```

# Combo Input Prompt
A Text Input Prompt, But With Choices.
## Initialize
```csharp
IExInput Input = new ComboPrompt(title, promptMessage, displayValues, defaultIndex, editable, basicButtonArray);
```
## Usage
```csharp
// Shows The Prompt And Returns Whether The User Accepted The Prompt Or Canceled
var userRes = Input.Show();
// Value That The User Typed In Or Your Default Value
var value = Input.Value;
```

# Number Input Prompt
A Popup Prompt That Asks For A Numeric Input.
<br/>
This Uses A Very Smart [NumericUpDown](https://github.com/Tekknow1580/Extra-Functions/wiki/ExComponents#numericupdown) Component.
## Initialize
```csharp
IExInput Input = new NumberPrompt(title, promptMessage, defaultValue, minValu, MaxValue, basicButtonArray);
```
## Usage
```csharp
// Shows The Prompt And Returns Whether The User Accepted The Prompt Or Canceled
var userRes = Input.Show();
// Value That The User Typed In Or Your Default Value
var value = Input.Value;
```

# DateTime Input Prompt
A Popup Prompt That Asks For A Date.
<br/>
Does Not Support Time Input.
## Initialize
```csharp
IExInput Input = new DateTimePrompt(title, promptMessage, defaultValue, basicButtonArray);
```
## Usage
```csharp
// Shows The Prompt And Returns Whether The User Accepted The Prompt Or Canceled
var userRes = Input.Show();
// Value That The User Typed In Or Your Default Value
var value = Input.Value;
```

# Message Input Prompt
A Message Box.
<br/>
Not Much Different Than MessagBox.Show() Other Than The Custom Buttons And Icons.
## Initialize
```csharp
IExInput Input = new MessagePrompt(title, promptMessage, icon, basicButtonArray);
```
## Usage
```csharp
// Shows The Prompt And Returns Whether The User Accepted The Prompt Or Canceled
var userRes = Input.Show();
```