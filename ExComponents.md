# WPF / XAML
**These Components Are For `WPF / XAML` Only!**
```XAML
xmlns:ex="clr-namespace:ExtraFunctions.ExComponents;assembly=ExtraFunctions"
```

## DigitBox
A Text Box For Numbers.
<br/>
![image](https://user-images.githubusercontent.com/103195673/218009549-42cfc0c8-1ecf-4408-99dc-9a6798bfc2d7.png)
### Implementation
```XAML
<ex:DigitBox Margin="5" Text="-10" Width="120" Height="20"/>
```

## NumericUpDown
An Advanced Model Of The DigitBox With Increase And Decrease Buttons.
<br/>
![image](https://user-images.githubusercontent.com/103195673/218009976-4de64813-abcd-4ddd-8703-78128d075a23.png)
### Implementation
```XAML
<ex:NumericUpDown Margin="5" Width="120" Value="10" MaxValue="20"/>
```

## ImageButton
A Markup Of A Button Including An Image.
<br/>
![image](https://user-images.githubusercontent.com/103195673/218011017-efabb05c-9dd1-49b3-8aaa-49de1da8f856.png)

### Implementation
```XAML
<ex:ImageButton Source="visual-studio-logo.png" ImageAlignment="Left" Text="Image Button" Click="ImageButton_Click"/>
```
```CSharp
private void ImageButton_Click(object sender, RoutedEventArgs e) {}
```

## Switch
An Alternative CheckBox That Fits Newer Applications.
<br/>
![image](https://user-images.githubusercontent.com/103195673/228507043-64fab01c-176c-488e-a43b-4e604872bfd9.png)

### Implementation
```XAML
<ex:Switch isChecked="true"/>
```

## DatePicker
A Better Looking And Working DatePicker That The Build In One.
<br/>
Uses Your Systems Format.
<br/>
![image](https://user-images.githubusercontent.com/103195673/228509061-bfd9919b-c2d8-4aca-8f13-bd6d8b070d16.png)
### Implementation
```XAML
<ex:DatePicker Margin="5" Value="2023/01/01"/>
```

## TimePicker
Pick A Time Any Time And Its There. 
<br/>
hh:mm:ss Format
<br/>
![image](https://user-images.githubusercontent.com/103195673/218012206-d2145803-20cc-43c2-8aba-2a485ef307c2.png)
### Implementation
```XAML
<ex:TimePicker Margin="5" Value="01:00:00"/>
```

## PropertyView
Property Viewer For All Your Property Needs.
<br/>
![image](https://user-images.githubusercontent.com/103195673/218014767-ff327f9b-4290-4b39-8dc0-6c59c4d34d67.png)
### Implementation
```XAML
<ex:PropertyView Margin="5" Width="200" Height="250" Header="Properties">
    <ex:PropertyViewItem Header="Text">
        <TextBox Text="Test"/>
    </ex:PropertyViewItem>
    <ex:PropertyViewItem Header="Combo">
        <ComboBox ItemsSource="{Binding strings.Values, Source={StaticResource Data}}" Padding="1" SelectedIndex="2"/>
    </ex:PropertyViewItem>
</ex:PropertyView>
```

## PropertyViewItem
The Item To Use In The PropertyView.
<br/>
![image](https://user-images.githubusercontent.com/103195673/218015467-061a968f-24d4-4045-b17f-0048d0c2697a.png)
### Implementation
```XAML
<ex:PropertyViewItem Header="Text">
    <TextBox Text="Test"/>
</ex:PropertyViewItem>
<ex:PropertyViewItem Header="Combo">
    <ComboBox ItemsSource="{Binding strings.Values, Source={StaticResource Data}}" Padding="1" SelectedIndex="2"/>
</ex:PropertyViewItem>
```

## CheckBoxTreeViewItem
A TreeViewItem With Check Boxes.
<br/>
![image](https://user-images.githubusercontent.com/103195673/218016389-a44225d2-6dfe-4680-8863-e4411b5951f5.png)
### Implementation
```XAML
<TreeView Margin="0,2" ItemsSource="{Binding SetData, Source={StaticResource Data}}">
    <TreeView.ItemContainerStyle>
        <Style TargetType="{x:Type TreeViewItem}">
            <Setter Property="Focusable" Value="False"/>
            <Setter Property="Template">
                <Setter.Value>
                    <ControlTemplate TargetType="TreeViewItem">
                        <local:CheckBoxTreeViewItem 
                            Header="{Binding}" 
                            ItemsSource="{Binding Children}"
                            IsChecked="{Binding IsChecked, Mode=TwoWay, FallbackValue=True}"/>
                    </ControlTemplate>
                </Setter.Value>
            </Setter>
        </Style>
    </TreeView.ItemContainerStyle>
</TreeView>
```
### Binding Source
```CSharp
public class obj
{
    public obj() { }

    public obj(string Value, bool? Checked = false)
    {
        this.Value = Value;
        IsChecked = Checked;
    }

    public string Value { get; set; } = "";
    public bool? IsChecked { get; set; } = false;
    public List<obj> Children { get; set; } = new();

public override string ToString() => Value;
}

public List<obj> SetData { get; set; } = new()
{
    new("Item 2") { Children = new List<obj>() { new("Child 2.1"), new("Child 2.2"), new("Child 2.3"), } },
    new("Item 3") { Children = new List<obj>() {
        new("Child 3.1") { Children = new(){ new("Content 3.1.1"), } },
        new("Child 3.2") { Children = new(){ new("Content 3.2.1"), } },
    } },
    new("Item 1") { Children = new List<obj>() { new("Child 1.1"), new("Child 1.2"), } },
};

```

## CheckBoxGroup
A Collection Of CheckBoxes.
<br/>
![image](https://user-images.githubusercontent.com/103195673/218017625-a17f0c46-47f5-4141-9154-dab3df6fbf49.png)
### Implementation
```XAML
<ex:CheckBoxGroup Margin="5" Width="200" Height="100" ItemsSource="{Binding strings.Values, Source={StaticResource Data}}" 
                  ColumnCount="2" SelectionChanged="CheckBoxGroup_SelectionChanged"/>
```
```CSharp
private void CheckBoxGroup_SelectionChanged(object sender, RoutedEventArgs e) {}
```

## RadioGroupBox
A Collection Of Radio Buttons.
<br/>
![image](https://user-images.githubusercontent.com/103195673/218018195-ce27968c-6e5b-4411-8bb6-33d41ce55b48.png)
### Implementation
```XAML
<ex:RadioGroupBox Margin="5" Width="200" Height="100" ItemsSource="{Binding strings.Values, Source={StaticResource Data}}" 
                  ColumnCount="2" SelectionChanged="RadioGroupBox_SelectionChanged"/>
```
```CSharp
private void RadioGroupBox_SelectionChanged(object sender, RoutedEventArgs e) {}
```

## FilterButton
A Button To Help Filter A Tree Of Items
<br/>
![image](https://user-images.githubusercontent.com/103195673/218019480-aa7dd511-afc8-4e52-8397-2d2197d5a0a2.png)
### Implementation
```XAML
<ex:FilterButton Margin="200" Height="20" ItemsSource="{Binding SetData, Source={StaticResource Data}}"/>
```

## FindBox
Shows A Search/Find Box In Its Targeted Control.
<br/>
`Value` Is The Text Value Of The Text Box And `ItemsSource` Is The Items For The Category Combo Box. 
<br/>
![image](https://user-images.githubusercontent.com/103195673/218019922-0e73b46f-9dd2-4e5a-906d-5cdfd3f772e3.png)
### Implementation
```XAML
<ex:FindBox Name="FindBox" ItemsSource="{Binding strings.Values, Source={StaticResource Data}}" 
            TargetControl="{Binding ElementName=Main_Window}"/>
```
```CSharp
FindBox.Show();
```

## SearchBox
A Text Box That Looks Like A Search Bar.
<br/>
Pressing Enter Or The Search Icon Will Trigger The OnSearch Event.
<br/>
![image](https://user-images.githubusercontent.com/103195673/218022074-4f0906cc-4063-4172-92f5-4738f5e21543.png)
### Implementation
```XAML
<ex:SearchBox Width="120" Margin="5"  OnSearch="SearchBox_OnSearch"/>
```
```CSharp
private void SearchBox_OnSearch(object sender, RoutedEventArgs e) {}
```

## ResizeGrip
A Fully Working ResizeGrip. Nothing Like The Half Done (Build In) ResizeGrip.
<br/>
`ResizeGripMode` Determents The Axes That Can Be Resized.
<br/>
![image](https://user-images.githubusercontent.com/103195673/218023517-9cc4a342-9607-41fc-aa7d-7e2e769e6b0f.png)
### Implementation
```XAML
<local:ResizeGrip Target="{Binding ElementName=Main_Window}" ResizeGripMode="Vertical"/>
```

# WinForms
***These Components Are For `WinForms` Only!***

## BindableToolStripMenuItem
Its A ToolStripMenuItem With Bindable Properties.