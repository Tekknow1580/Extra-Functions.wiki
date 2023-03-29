# Extra Styles - For Existing Components
## Implementation
```XAML
<Window.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <!--The Style. For Ex:-->
            <!--<ResourceDictionary Source="/ExtraFunctions;component/ExStyles/Win10DataGridStyle.xaml"/>-->
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
</Window.Resources>
```
## WPF DataGrid
Some Styles Prevents The Use Of SelectedItems Property. To Get The Selected Items Use This Instead : 
```CSharp
myDataGrid.SelectedCells.Select(Cell => Cell.Item).ToList();
```
### Not Windows 7 Style
Vary Basic Style. It's Good For Demos Or Unknow Styles That Isn't Win 7.
```XAML
<ResourceDictionary Source="/ExtraFunctions;component/ExStyles/NotWin7DataGridStyle.xaml"/>
```
![image](https://user-images.githubusercontent.com/103195673/211571268-5d89c019-72ec-4f59-a543-87219da42c32.png)

### Windows 10 Style
A Somewhat Close Attempt In A Windows 10 Style. For Win 10 Themed Applications.
```XAML
<ResourceDictionary Source="/ExtraFunctions;component/ExStyles/Win10DataGridStyle.xaml"/>
```
![image](https://user-images.githubusercontent.com/103195673/211568134-925e5f47-9815-4137-8635-9ea4f44b9b38.png)

### Windows 11 Style
A Somewhat Close Attempt In A Windows 11 Style. For Win 11 Themed Applications.
```XAML
<ResourceDictionary Source="/ExtraFunctions;component/ExStyles/Win11DataGridStyle.xaml"/>
```
![image](https://user-images.githubusercontent.com/103195673/211568286-b6c1af19-5d8c-4591-a4e4-4755956369f9.png)

### Excel Style
A Style That Looks And Feels Like Excel.
```XAML
<ResourceDictionary Source="/ExtraFunctions;component/ExStyles/ExcelDataGridStyle.xaml"/>
```
![image](https://user-images.githubusercontent.com/103195673/218006569-f7890818-d969-4d2b-8e02-d1617ee7c9e0.png)

## WPF ListBox
### Windows 10 Style
A Somewhat Close Attempt In A Windows 10 Style. For Win 10 Themed Applications.
```XAML
<ResourceDictionary Source="/ExtraFunctions;component/ExStyles/Win10ListBoxStyle.xaml"/>
```
![image](https://user-images.githubusercontent.com/103195673/218006640-06122750-1325-4eff-a673-4f622eefb645.png)

### Windows 11 Style
A Somewhat Close Attempt In A Windows 11 Style. For Win 11 Themed Applications.
```XAML
<ResourceDictionary Source="/ExtraFunctions;component/ExStyles/Win11ListBoxStyle.xaml"/>
```
![image](https://user-images.githubusercontent.com/103195673/218007569-1678c1cf-8c57-491d-9d03-ad1a08310007.png)

## WPF ListView
### Windows 10 Style
A Somewhat Close Attempt In A Windows 10 Style. For Win 10 Themed Applications.
```XAML
<ResourceDictionary Source="/ExtraFunctions;component/ExStyles/Win10ListViewStyle.xaml"/>
```
![image](https://user-images.githubusercontent.com/103195673/218006734-ea5e086d-eba1-4d44-984a-e13dd7b4298e.png)

### Windows 11 Style
A Somewhat Close Attempt In A Windows 11 Style. For Win 11 Themed Applications.
```XAML
<ResourceDictionary Source="/ExtraFunctions;component/ExStyles/Win11ListViewStyle.xaml"/>
```
![image](https://user-images.githubusercontent.com/103195673/218007611-ec4490d1-174c-4081-93a8-d8a4ac708739.png)

## WPF ScrollBar
### Windows 11 Style
A Near Perfect Attempt In A Windows 11 Style. For Win 11 Themed Applications.
<br/>
Based On Windows 11 File Explorers Scroll Bar.
<br/>
Does Include A Style For `ScrollViewer`.
```XAML
<ResourceDictionary Source="/ExtraFunctions;component/ExStyles/Win11ScrollaBarStyle.xaml"/>
```
![image](https://user-images.githubusercontent.com/103195673/218008237-05090c7a-15f1-408e-9313-461cbda9177f.png)
![image](https://user-images.githubusercontent.com/103195673/218008334-a49f5bba-440f-4bb9-b08e-b41a95e6a28c.png)

## WPF ComboBox
**Warning Do Not Use Both Styles With Each Other. The ComboBox Styles Conflicts With Each Other**
### Windows 10 Style
A Somewhat Close Attempt In A Windows 10 Style. For Win 10 Themed Applications.
```XAML
<ResourceDictionary Source="/ExtraFunctions;component/ExStyles/Win10ComboBoxStyle.xaml"/>
```
![image](https://user-images.githubusercontent.com/103195673/218006238-a8e05c5b-f91f-49ac-abf0-4739cae8ab86.png)

### Windows 11 Style
A Somewhat Close Attempt In A Windows 11 Style. For Win 11 Themed Applications.
```XAML
<ResourceDictionary Source="/ExtraFunctions;component/ExStyles/Win11ComboBoxStyle.xaml"/>
```
![image](https://user-images.githubusercontent.com/103195673/228508533-761b9be9-7a8e-40b7-890c-370c49d77b00.png)

## WPF TextBox
### Windows 11 Style
A Somewhat Close Attempt In A Windows 11 Style. For Win 11 Themed Applications.
```XAML
<ResourceDictionary Source="/ExtraFunctions;component/ExStyles/Win11TextBoxStyle.xaml"/>
```
![image](https://user-images.githubusercontent.com/103195673/228508607-ab3c7c74-dba6-4bb3-aed7-84eecb5c9d4e.png)