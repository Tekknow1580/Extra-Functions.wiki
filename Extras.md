# ExFun
Any Signal Function Operators

## Load File
### Function 
It Loads A File From Your Program To Where You Want It.
It Will Create The Directory If Does Not Exist.
If The File Exists Then Nothing Will Happen Otherwise It Will Copy The File Over.
### Usage
```csharp
ExFun.LoadFile(filePathOnClientPC, filePathInProject, toOverwriteClientFile);
```
### Other Notes
Overwrite Will Overwrite The File If It Exists.
Perfect Use For Maintaining A Existents Of A File (In Your Project) Under The Applications Folder.

## Connection Checker
### Function
It Will Check If Your Program Is Connected To A Service Or Internet In General.
### Usage
```csharp
ExFun.ConnectionChecker(failAfterATime, connectionURL);
```
### Other Notes
Useful To Check If Your Project Has Internet Connection On A Client PC.

# ExMath
Any Single Mathematical Functions Operators

## Round
### Function
Used To Round A decimal To Any Flouting Point.
### Usage
```csharp
ExMath.Round(valueToRound, pointToRoundTo);
```
### Other Notes
Fairly Useless Dou To Math.Rount()

# ExSettings
### Object
Used To Maintain A Settings File For Your Program.
### Usage
```csharp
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
If Your IDE Does Not Have One Built In.

# ExLog
### Object
Helps Manage Loging If You Want To Log Errors In The Project.
### Usage
```csharp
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
A Small Object To House Console Commands
### Usage
```csharp
// Create A New Instance
var cmds = new ExCMD(commandName, whatItDoes, userFrendlyHelpText);
```
### Other Notes
Vary Basic But Can Keep All Your Console Commands Organized.

# ExICom
### Object
Create Custom WPF / xaml Commands
### Usage
```csharp
// Example Methods
void button_Click(object sender){ // Do Stuff }
bool click_Valid(object sender) { /* Validate Something */ return true; }

ICommand command = new ExIcom(button_Click, click_Valid);

// Connect Command To Component
```
### Other Notes
Its Wildly Used And Is Very Useful With xaml.

# ExEnumes
### Enumes
All The Libraries Enums Are In Here.
### Other Notes
Some Enums Are Used By Multiple Objects ,But Not All Its Values Are Valid Of Every Object.