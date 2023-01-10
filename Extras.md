# ExFun
Any Single Function Operators.

## Load File
### Function 
* It Loads A File From Your Program To Where You Want It.
* It Will Create The Directory If Does Not Exist.
* If The File Exists Then Nothing Will Happen Otherwise It Will Copy The File Over.
### Usage
```CSharp
ExFun.LoadFile(filePathOnClientPC, filePathInProject, toOverwriteClientFile);
```
### Other Notes
Overwrite Will Overwrite The File If It Exists.
<br/>
Perfect Use For Maintaining Existents Of A File (In Your Project) Under The Applications Folder.

## Copy Directory
### Function 
* Copies A Directory (Folder) To A New Location.
### Usage
```CSharp
ExFun.CopyDir(sourceDirPath, destDirPath, toCopySubDir);
```
### Other Notes
Will Copy The Directory And All Its Contents.
<br/>
Source Directory Will Be Copied Into The Destination Directory Including The Source Directory Name.
<br/>
Useful To Copy A Bunch Of Files At Ones.

## Connection Checker
### Function
* It Will Check If Your Program Is Connected To A Service Or The Internet In General.
### Usage
```CSharp
ExFun.ConnectionChecker(failAfterATime, connectionURL);
```
### Other Notes
Useful To Check If Your Project Has An Internet Connection On A Client PC.

## List To ObservaleCollection
### Function
* Converts A List To ObservableCollection
### Usage
```CSharp
ExFun.ListToObservableCollection(list);
ExFun.ListToObservableCollection(list, ref observableCollection);
```
### Other Notes
ObservableCollection Does Not Have A AddRange Function.

## Index Of Dictionary
### Function
* Gets The Index Of A Element In A Dictionary Based On Its Key Or Value
### Usage
```CSharp
ExFun.IndexOfDictionary(dictionary, key);
ExFun.IndexOfDictionary(dictionary, value);
```
### Other Notes
Dictionary Does Not Have A IndexOf Function.

## ToWeek
### Function
* Converts A DateTime OR Integer To The Name Of The Week.
### Usage
```CSharp
ExFun.ToWeek(week, longString);
```
### Other Notes
Returns A String Ex. "Fry" : (Long = true) "Fryday".

## ToMonth
### Function
* Converts A DateTime OR Integer To The Name Of The Month.
### Usage
```CSharp
ExFun.ToMonth(week, longString);
```
### Other Notes
Returns A String Ex. "Feb" : (Long = true) "February".

## ClearCurrentConsoleLine
### Function
* Clears The Current Line In The Console.
### Usage
```CSharp
ExFun.ClearCurrentConsoleLine();
```
### Other Notes
Only use Is In A Console App.

# ExMath
Any Single Mathematical Functions Operators

## Round
### Function
* Used To Round A decimal / Double To Any Floating Point.
### Usage
```CSharp
ExMath.Round(valueToRound, pointToRoundTo);
```
### Other Notes
Fairly Useless Dou To Math.Rount(). But Does Feel More Reliable.

# ExSettings
### Object
* Used To Maintain A Settings File For Your Program.
### Usage
```CSharp
// Create A New Instance
var settings = new ExSettings(directoryToSaveSettingsFile, extensionToUse); // Create A New Settings File If Not Exist
var settings = new ExSettings(fullPathToSettingsFile); // Load In A Existing File;

// Add A New Setting
settings.Add(newSettingName, settingValue);

// Remove A Setting
settings.Remove(settingName);
settings.RemoveAt(settingIndex);

// Set A New Value
settings.SetSetting(settingName, newValue);

// Rename A Setting
setting.Rename(oldSettingName, newSettingName);

// Get All The Settings
settings.GetNames(); // Returns All Setting Names
settings.GetValues(setting Name); // Returns Setting Value
settings.GetSettings(); // Returns All Setting Names + Values
settings.Load(); // Returns All Settings Directly From The Settings File

// Save All Changes
settings.Save();
```
### Other Notes
Supper Useful If You Want To Have A Easy And Simple Way To Store User Settings,
<br/>
If Your IDE Does Not Have One Built In.

# ExLog
### Object
* Helps Manage Logging If You Want To Log Errors In The Project.
### Usage
```CSharp
// Create A New Instance
var log = ExLog(fileName, directoryToStoreTheLogFile, extensionType); 

// Log Something
log.Log(theMessageToLog);

// Read The Log File
ExLog.ReadLog(fullPathOfLogFile);
```
### Other Notes
Not That Useful, But Good For Server Software On A Schedule Where You Need To Log Errors And Not Crash Or Break.

# ExCMD
### Object
* A Small Object To House Console Commands
### Usage
```CSharp
// Create A New Instance
var cmds = new ExCMD(commandName, whatItDoes, userFrendlyHelpText);
```
### Other Notes
Vary Basic But Can Keep All Your Console Commands Organized.

# ExICom
### Object
* Create Custom WPF / XAML Commands
### Usage
```csharp
// Example Methods
void button_Click(object sender){ // Do Stuff }
bool click_Valid(object sender) { /* Validate Something */ return true; }

ICommand command = new ExIcom(button_Click, click_Valid);

// Connect Command To Component
```
### Other Notes
It's Wildly Used And Very Useful With XAML.

# ExCom
### Object
* A List Of Routable Commands For WPF.
### Usage
```CSharp
// WIP
```
### Other Notes
WIP