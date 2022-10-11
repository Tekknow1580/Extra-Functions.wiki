# Don't Like My Inputs?
**No Problem! Now From `V 1.3.0` You Can Great Your Own.**

## Using Base Object
You Can Easily Create A Your Own Input With Out All The Fuss.
1. Just Inherit The Base Object (`ExInputBase`) Into A New Class.
```CSharp
public class TextPrompt : ExInputBase
```
2. Add Your Component
```CSharp
readonly TextBox edtInput = new TextBox() { Text = "", Margin = new Thickness(10, 0, 10, 0) };
```
3. Finally A Constructor To Tie It Together
```CSharp
public TextPrompt(string Title, string PromptText, string Value = "", BasicButton[] Buttons = default)
{
    // Assign Properties
    this.Title = Title;
    this.Message = PromptText;
    this.Value = Value;
    // Create Or Add Buttons
    if (Buttons == default)
    {
        lstButtons.Add(new BasicButton(ButtonResult.Accept));
        lstButtons.Add(new BasicButton(ButtonResult.Cancel));
    }
    else
        lstButtons.AddRange(Buttons);
    // Bind Some Properties
    edtInput.SetBinding(TextBox.TextProperty, new Binding(nameof(Value)) { Source = this, Mode = BindingMode.TwoWay });
    if (!string.IsNullOrWhiteSpace(Value))
        edtInput.Text = Value;
    // Import Component
    ExComponent = edtInput;
    // Assign Component To A Empty Slot On The Prompt
    SetSlotB();
}
```

## Using Interface
For More Advanced Customization Use The Interface (`IExInput`)
1. Add The Interface To You New Class
```CSharp
public class ExInputBase : IExInput
```
2. Add All The Properties
```CSharp
public string Title { get; set; } = "Extra Inputs";
public string Message { get; set; } = "Hallo World!";
public List<BasicButton> lstButtons { get; set; } = new List<BasicButton>();
public string Value { get; set; }

public Window Main { get; set; } = new Window()
        {
            Background = Brushes.White,
            ShowInTaskbar = false,
            Width = 400,
            MinHeight = 150,
            ResizeMode = ResizeMode.NoResize,
            SizeToContent = SizeToContent.Height,
            WindowStartupLocation = WindowStartupLocation.CenterOwner,
        };
public DockPanel pnlBTN { get; set; } = new DockPanel()
        {
            Background = Brushes.LightGray,
            Margin = new Thickness(0, 10, 0, 0),
            VerticalAlignment = VerticalAlignment.Bottom,
        };
public TextBlock lblMessage { get; set; } = new TextBlock()
        {
            Margin = new Thickness(10),
            TextWrapping = TextWrapping.Wrap,
            VerticalAlignment = VerticalAlignment.Top
        };
public UIElement ExComponent { get; set; } = new UIElement();
public Grid GridX { get; set; } = new Grid();
```
3. Include Your Show Method (Show() Acts As Your UI Constrauctor)
```CSharp
public bool Show()
{
    // Set Standard Components
    Main.Title = Title;
    lblMessage.Text = Message;
    Grid.SetColumn(lblMessage, 1);
    // Add Buttons
    pnlBTN.Children.Clear();
    lstButtons.Reverse();
    lstButtons.ForEach(x => { pnlBTN.Children.Add(x.Button); });
    Grid.SetColumnSpan(pnlBTN, 2);
    Grid.SetRow(pnlBTN, 2);
    // Great UI Grid
    GridX.Children.Clear();
    GridX.ColumnDefinitions.Add(new ColumnDefinition { Width = GridLength.Auto });
    GridX.ColumnDefinitions.Add(new ColumnDefinition { Width = new GridLength(1, GridUnitType.Star) });
    GridX.RowDefinitions.Add(new RowDefinition { Height = GridLength.Auto });
    GridX.RowDefinitions.Add(new RowDefinition { Height = GridLength.Auto });
    GridX.RowDefinitions.Add(new RowDefinition { Height = GridLength.Auto });
    // Add Components
    GridX.Children.Add(ExComponent); // Extra Or Special Component
    GridX.Children.Add(lblMessage); // Message Component
    GridX.Children.Add(pnlBTN); // Buttons Component
    // Add Grid To Window
    Main.Content = GridX;
    // Show The Prompt
    return Main.ShowDialog() ?? false;
    // Returns True On Accept Button Click And False On Cancel Button Click
}
```
* Now You Have A Base Object.
* Follow [Using Base Object](https://github.com/Tekknow1580/Extra-Functions/wiki/ExInputs-Custom#using-base-object) Instructions To Continue.