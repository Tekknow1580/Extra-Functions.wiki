## **⚠️Warning: This Object Only Exists In V1.4.1 And Below⚠️**
* This Page Will Be Removed.
* All Kinds Of Extra Ways To Get Inputs From The User Using Popup Prompts. 
* No Need To Dedicate A Small Part Of Your GUI For One Time Inputs. 
* Now Including Custom Buttons!

# Basic Buttons
Its Basically A Button, With Basic Customizations
## Initialize
```csharp
// Create A New Instance
var customButton = new BasicButton(buttonText, theFunOfTheButtnon);
// Create Via A Preset
var customButton = new BasicButton(theFunOfTheButtnon);
```
## Other Notes
Used In This Popup Prompts.

# Text Input Prompt
A Popup Prompt That Asks For A Text Input.
## Initialize
```csharp
var input = ExInput(windowParent, title, propmptText, defaultValue, basicButtonsArray)
```
## Usage
```csharp
// Shows The Prompt And Returns Whether The User Accepted The Prompt Or Canceled
var userRes = input.Show();
// Value That The User Typed In Or Your Default Value
var value = input.Value;
```
## Other Notes
Standard Text Input Prompt.

# Combo Input Prompt
A Text Input Prompt, But With Choices
## Initialize
```csharp
var input = ExInput(window Parent, title, propmptText, values[], defaultIndex, ifUserCanInput, basicButtons[])
```
## Usage
```csharp
// Shows The Prompt And Returns Whether The User Accepted The Prompt Or Canceled
var userRes = input.Show();
// Value That The User Typed In Or Selected Or Your Default Value
var value = input.Value;
```
## Other Notes
Useful If You Want The User To Pick A Option.
An Advanced Model Of The Text Input Prompt.

# Message Input Prompt
A Message Box.
## Initialize
```csharp
var input = ExInput(window Parent, title, propmptText, icon, basicButtons[])
```
## Usage
```csharp
// Shows The Prompt And Returns Whether The User Accepted The Prompt Or Canceled
var userRes = input.Show();
```
## Other Notes
Not Much Different Than MessagBox.Show() Other Than The Custom Buttons.

