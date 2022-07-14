# Intro
Welcome to the DRGLib documentation! This page is always a WIP, but I'll do my best to keep it up to date and relevant.

The source used to generate reference images can be found at [the TutorialSources repo, under the Documentation project](https://github.com/SamsDRGMods/TutorialSources/tree/main/DRGLibTutorials/Documentation)

# Function Libraries

## Intro
There are a few function libraries built in to help with specific, difficult to manage tasks, as well as interface with the game in a useful way. They are separated into categories, as listed in the image below. All of these functions should be callable from any actor
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/RightClickMenu.png?raw=true">
</p>

## Uncategorized

These functions relate directly to DRGLib, helping your mod interface with it

### GetDRGLibVersion

| Function name | GetDRGLibVersion |
| --- | --- |
| Function Library | Content/DRGLib/Main/LIB_F_Main |
| Outputs | `Major(Integer)`</br>`Minor(Integer)`</br>`Patch(Integer)`</br>`FormattedString(String)` |

This function gets the currently installed version of DRGLib. Honestly not super useful outside of DRGLib itself, but hey knock yourself out

FormattedString outputs as `Major`+`.`+`Minor`+`.`+`Patch`

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Uncategorized/GetDRGLibVersionImage.png?raw=true">
</p>

### GetLIB_A_MainRef

| Function name | GetLIB_A_MainRef |
| --- | --- |
| Function Library | Content/DRGLib/Main/LIB_F_Main |
| Outputs | `ReturnValue(LIB_A_Main Object reference)` Returns a reference to the LIB_A_Main |

Many functions require a LIB_A_Main reference. This node lets you get one. Recommended usage is to store to a variable, since the reference will stay valid until the mission ends

Example usage: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Uncategorized/GetLIB_A_MainRefUsage.png?raw=true">
</p>

### IsDRGLibReady

| Function name | IsDRGLibReady |
| --- | --- |
| Function Library | Content/DRGLib/Main/LIB_F_Main |
| Outputs | `ReturnValue(bool)` Returns true if DRGLib is ready for commands relating to the managers |

Any function requiring a "Lib_A_MainRef" will need to wait for DRGLib to prepare the various feature managers. This function helps simplify that process. 

Example usage: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Uncategorized/IsDRGLibReadyUsage.png?raw=true">
</p>

### ValidateLIB_A_MainRef

| Function name | ValidateLIB_A_MainRef |
| --- | --- |
| Function Library | Content/DRGLib/Main/LIB_F_Main |
| Inputs | `LIB_A_MainRef(LIB_A_Main object reference)` A reference in need of validation |
| Outputs | `ValidatedReference(LIB_A_Main object reference)` A validated reference to LIB_A_Main |

**This node is intended for internal usage**  
This function will take a LIB_A_Main reference and check whether it is valid. If it is not valid, the function will create a valid reference and return it
If it is valid, then the function just returns the original input

The intended usage of the function is inside a function that requires a LIB_A_MainRef. This is largely a convenience feature, making it so that you don't have to plug anything into a node's LIB_A_MainRef input. This makes prototyping faster at the cost of some performance, and it is recommended to use a saved variable reference when finalizing code

Node appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Uncategorized/ValidateLIB_A_MainRefImage.png?raw=true">
</p>

## CustomSave
These functions allow for loading and saving of a LIB_SAV_O_CustomSaveObject

### FromString(LIB_SAV_E_HostType)

| Function name | FromString(LIB_SAV_E_HostType) |
| --- | --- |
| Function Library | Content/DRGLib/DRGLibSettings/LIB_SAV_F_SaveFunctions |
| Inputs | `String(String)` |
| Outputs | `Enum(LIB_SAV_E_HostType)` |

Used to convert a string into an enum index for LIB_SAV_E_HostType

### FromString(LIB_SAV_E_PropertyType)

| Function name | FromString(LIB_SAV_E_PropertyType) |
| --- | --- |
| Function Library | Content/DRGLib/DRGLibSettings/LIB_SAV_F_SaveFunctions |
| Inputs | `String(String)` |
| Outputs | `Enum(LIB_SAV_E_PropertyType)` |

Used to convert a string into an enum index for LIB_SAV_E_PropertyType

### LoadFromTextFile

| Function name | LoadFromTextFile |
| --- | --- |
| Function Library | Content/DRGLib/DRGLibSettings/LIB_SAV_F_SaveFunctions |
| Inputs | `Location(String)` |
| Outputs | `Object(LIB_SAV_O_CustomSaveObject reference)`<br/>`Success(Boolean)` Returns true if the save was successfully located and loaded |

Loads a custom save object from the disk

### SaveToTextFile

| Function name | SaveToTextFile |
| --- | --- |
| Function Library | Content/DRGLib/DRGLibSettings/LIB_SAV_F_SaveFunctions |
| Inputs | `SaveObject(LIB_SAV_O_CustomSaveObject reference)` |
| Outputs | `Success(Boolean)` Returns true if the save was successfully saved to disk |

Saves a custom save object to the disk. Uses the location defined inside the save object

### UpdateSaveObject

| Function name | UpdateSaveObject |
| --- | --- |
| Function Library | Content/DRGLib/DRGLibSettings/LIB_SAV_F_SaveFunctions |
| Inputs | `Base(LIB_SAV_O_CustomSaveObject reference)`<br/>`New(LIB_SAV_O_CustomSaveObject reference)`<br/>`CullUnusedOldValues(Boolean)` If true, remove all properties from base that did not exist in new<br/>`EnforceNewSettingsOptions(Boolean)` When true, replaces all settings options from base with the options from new <br/>`EnforceNewLimits(Boolean)` When true, forces the limits for integers and floats to match the limits from new |
| Outputs | `ReturnValue(LIB_SAV_O_CustomSaveObject reference)` |

Allows you to update a save to add new properties without losing old values that the user entered. Assembles a new LIB_SAV_O_CustomSaveObject using the values and properties from base wherever possible, falling back to new when required. 

For further details on recommended usage check out the save object tutorial here SaveObjectLink <-todo

**note:** destructively modifies the input objects "base" and "new"

## DRG
These functions provide some useful interfacing with Deep Rock Galactic in specific ways

### GetLocalPlayerController

| Function name | GetLocalPlayerController |
| --- | --- |
| Function Library | Content/DRGLib/DRGFunctions/LIB_F_DRG |
| Outputs | `ReturnValue(PlayerController object reference)` Returns the local player controller |

This function gets the local player controller (i.e. the one controlled on this PC). 

Note this returns the player *controller*, not the Dwarf actor. To get a reference to that you can use "Get Controlled Pawn" off of the PlayerController reference

Example usage: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/DRG/GetLocalPlayerControllerUsage.png?raw=true">
</p>

### IsOnSpacerig

| Function name | IsOnSpacerig |
| --- | --- |
| Function Library | Content/DRGLib/DRGFunctions/LIB_F_DRG |
| Outputs | `IsOnSpacerig(bool)` Returns true if on the Spacerig |

This function can be used to determine whether the current game level is the Spacerig.

Example usage: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/DRG/IsOnSpacerigUsage.png?raw=true">
</p>

### WidgetsAreReady

| Function name | WidgetsAreReady |
| --- | --- |
| Function Library | Content/DRGLib/DRGFunctions/LIB_F_DRG |
| Outputs | `Ready(bool)` Returns true if widgets can be placed onscreen |

This function tells you whether the game is currently accepting onscreen widgets. While initially loading into a level, it is not possible to add widgets to the viewport. 

Example usage: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/DRG/WidgetsAreReadyImage.png?raw=true">
</p>

## DRG > Mods

### GetModVersion

| Function name | GetModVersion |
| --- | --- |
| Function Library | Content/DRGLib/DRGFunctions/LIB_F_Main |
| Inputs | `ModID(String)` The modID of the mod we want to check (Can be found on ModIO page) |
| Outputs | `Version(String)` Returns the version string that the game has installed for that ModID |

Node appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/DRG/Mods/GetModVersionImage.png?raw=true">
</p>

## Input
The input functions are useful to set up or read custom inputs for your mod. All inputs are handled directly through DRGLib's input manager.

### ActionMappingAsChord

| Function name | ActionMappingAsChord |
| --- | --- |
| Function Library | Content/DRGLib/InputFunctions/LIB_F_Input |
| Inputs | `ActionMapping(InputActionKeyMapping Structure)` The action to be translated |
| Outputs | `Chord(InputChord Structure)` The action translated into a chord |

This function simply strips an action mapping of it's name in order to translate it into an input chord

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Input/ActionMappingAsChordImage.png?raw=true">
</p>

### AddCustomActionMapping

| Function name | AddCustomActionMapping |
| --- | --- |
| Function Library | Content/DRGLib/InputFunctions/LIB_F_Input |
| Inputs | `LIB_A_MainRef(LIB_A_Main Object reference)`<br/>`ActionName(Name)` The name of the custom action<br/>`DefaultChord(InputChord Structure)` The key combo needed to trigger the action by default<br/>`OverlapBehavior(LIB_E_InputOverlap Enum)` Whether/how the custom action is permitted to overlap with other inputs<br/>`ActionDescription(String)` A short description of what the action does |

The meat and potatoes of the Input library. Sets up a custom input with DRGLib, avoiding a lot of the grunt work. If a custom action with the same name already exists in DRGLib, do nothing

**Note:** OverlapBehavior is only considered in the LIB_WT_InputKeySelector. The RemapCustomActionMapping node doesn't care

For full notes on usage refer to this tutorial:`InsertLinkToInputTutorial`

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Input/AddCustomActionMappingImage.png?raw=true">
</p>


### ChordAsActionMapping

| Function name | ChordAsActionMapping |
| --- | --- |
| Function Library | Content/DRGLib/InputFunctions/LIB_F_Input |
| Inputs | `ActionName(Name)`The name to add to the chord</br>`InputChord(InputChord Structure)`The chord to convert to an action mapping |
| Outputs | `ActionMapping(InputActionMapping Structure)` The translated chord |

Adds a name to an Input Chord in order to translate it into an Action Mapping

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Input/ChordAsActionMappingImage.png?raw=true">
</p>

### FindConflictingInputs

| Function name | FindConflictingInputs |
| --- | --- |
| Function Library | Content/DRGLib/InputFunctions/LIB_F_Input |
| Inputs | `LIB_A_MainRef(LIB_A_Main Object reference)`<br/>`Ignore(Name)` A single action to ignore when searching<br/>`Chord(InputChord Structure)` The Chord/key to search for overlapping actions |
| Outputs | `CustomActions(Array of LIB_S_CustomInputStruct Structures` All custom actions that conflict with the input chord</br>`GameActions(Array of Names)` All base game actions that conflict with the input chord |

Searches through the input settings to find all actions that use the same or similar keys as the input chord

Behavior differs slightly between game and custom actions
`Game actions:` Considered as overlapping if the same key is used. Modifier keys not considered
`Custom actions:` Only considered as overlapping if the full input chord matches, modifiers included
This is due to the fact that game actions do not allow modifier keys at all

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Input/FindConflictingInputsImage.png?raw=true">
</p>

### FindCustomAction

| Function name | FindCustomAction |
| --- | --- |
| Function Library | Content/DRGLib/InputFunctions/LIB_F_Input |
| Inputs | `LIB_A_MainRef(LIB_A_Main Object reference)`<br/>`ActionName(Name)` The name of the custom action |
| Outputs | `CustomActions(LIB_S_CustomInputStruct Structure` The found action |

Searches through the custom action settings for an action with a specific name, then returns the found action

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Input/FindCustomActionImage.png?raw=true">
</p>

### NameArrayAsStringArray

| Function name | NameArrayAsStringArray |
| --- | --- |
| Function Library | Content/DRGLib/InputFunctions/LIB_F_Input |
| Inputs | `Array{Array of Names)` The name array to be translated |
| Outputs | `StringArray(Array of Strings)` The translated array |

Translates an array of names into an array of strings. What else would it do with a name like that \:P

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Input/NameArrayAsStringArrayImage.png?raw=true">
</p>

### RefreshGameBindings

| Function name | RefreshGameBindings |
| --- | --- |
| Function Library | Content/DRGLib/InputFunctions/LIB_F_Input |

Forces the game to refresh all input bindings. Anytime "Force rebuild keymaps" is used then you need to refresh the game mappings

**Note:** this node accomplishes it's goal by creating and closing an options menu widget. This probably has side effects, but whatever ¯\\\_(ツ)\_/¯

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Input/RefreshGameBindingsImage.png?raw=true">
</p>

### RemapCustomActionMapping

| Function name | RemapCustomActionMapping |
| --- | --- |
| Function Library | Content/DRGLib/InputFunctions/LIB_F_Input |
| Inputs | `LIB_A_MainRef(LIB_A_Main Object reference)`<br/>`ActionName(Name)` The name of the custom action<br/>`NewMapping(InputChord Structure)` The new mapping for the custom action to use |

Changes a custom action mapping to use a new input chord

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Input/RemapCustomActionMappingImage.png?raw=true">
</p>

## JSON > Translations

This category is for functions that translate to and from JSON objects, for when you need that sort of thing

## JSON

### CreateJSONStream

| Function name | CreateJSONStream |
| --- | --- |
| Function Library | Content/DRGLib/JSON/LIB_F_JSON |
| Inputs | `Outer(Object object reference)`<br/>`SourceString(String)` |
| Outputs | `Return(LIB_JSON_O_Stream reference))` |

**This node is intended for internal usage**

Generates and populates a LIB_JSON_O_Stream, which is integral to the FromString function. Other than that it isn't much use

### DeepEquals

| Function name | DeepEquals |
| --- | --- |
| Function Library | Content/DRGLib/JSON/LIB_F_JSON |
| Inputs | `A(LIB_JSON_O_Value object reference)`<br/>`b(LIB_JSON_O_Value object reference)` |
| Outputs | `Equal(Boolean)` |

Compares two JSON objects and tests if they contain equal values

When fed a value containing further values, also tests contained values

### Make*

| Function name | Make* |
| --- | --- |
| Function Library | Content/DRGLib/JSON/LIB_F_JSON |
| Inputs | `Value(Changes depending on which make node is being used)`<br/>`Outer(Object reference)` |
| Outputs | `Return(LIB_JSON_O_Value object reference)` |

This family of nodes allows for generating and populating a new JSON value object. It encompasses the following functions:

- MakeArray
- MakeBoolean
- MakeEmpty
  - Slightly different, requests a type and does not populate the value
- MakeNull
  - Does not request a value, and generates an object of type null
- MakeNumber
- MakeObject
- MakeString

### NewSortOrder

| Function name | NewSortOrder |
| --- | --- |
| Function Library | Content/DRGLib/JSON/LIB_F_JSON |
| Inputs | `Outer(Object reference)`<br/>`SortOrder(Array of Strings)` |
| Outputs | `Return(LIB_JSON_O_SortOrder object reference)` |

Uses an array of strings to generate a sort order, Which is used in conjunction with a SortOrders object inside LIB_JSON_O_Value's ToString functions

### NewSortOrdersFromMap

| Function name | NewSortOrdersFromMap |
| --- | --- |
| Function Library | Content/DRGLib/JSON/LIB_F_JSON |
| Inputs | `Outer(Object reference)`<br/>`SortOrder(Map of LIB_JSON_O_Value object references to LIB_JSON_O_SortOrder object references)` |
| Outputs | `Return(LIB_JSON_O_SortOrder object reference)` |

Used to generate a new sort orders object, the object defining how to sort a LIB_JSON_O_Value when using the ToString methods it has

## Log

### AddLogEntry

| Function name | AddLogEntry |
| --- | --- |
| Function Library | Content/DRGLib/LoggingFunctions/LIB_F_Log |
| Inputs | `LIB_A_MainRef(LIB_A_Main Object reference)`<br/>`LogSeverity(LIB_E_LogSeverity Enum)` The severity level of the log entry<br/>`Prefix(String)` A prefix to place before the log entry<br/>`LogEntry(String)` The log entry |

Adds an entry to the log saved by DRGLib. Prefix is intended as your mod's name

Entry format: `LogSeverity` + ": " + `Prefix` + ": " + `LogEntry`

Node Usage: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Log/AddLogEntryUsage.png?raw=true">
</p>

### AddLogEntryRaw

| Function name | AddLogEntryRaw |
| --- | --- |
| Function Library | Content/DRGLib/LoggingFunctions/LIB_F_Log |
| Inputs | `LIB_A_MainRef(LIB_A_Main Object reference)`<br/>`LogSeverity(LIB_E_LogSeverity Enum)` The severity level of the log entry<br/>`LogEntry(String)` The log entry |

Adds a log entry without any fancy formatting, outside of a newline being added.
Usefull if you're dumping a lot of info all at once and don't want to worry about those dang prefixes

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Log/AddLogEntryRawImage.png?raw=true">
</p>

## Misc

These functions don't deserve their own category, usually because they're one-offs without any relatives

### AddDraggableWindow

| Function name | AddDraggableWindow |
| --- | --- |
| Function Library | Content/DRGLib/DraggableWindow/LIB_F_DraggableWindow |
| Inputs | `LIB_A_MainRef(LIB_A_Main Object Reference)`<br/>`Widget(UserWidget object reference)` The widget to put inside the window<br/>`DesiredPosition(Vector2D Structure)` The position to place the window onscreen<br/>`Alignment(Vector2D Structure)` How to align the window against the desired position<br/>`StartingWindowSize(Vector2D Structure)` How big the window should be when originally placed<br/>`IsResizable(Boolean)` Whether we allow the window to be resized by the end user. <br/>`WindowName(Text)` The name to appear in the title bar of the window |
| Outputs | `Window(LIB_W_DraggableWindow Object Reference)` The generated window|

This function generates and places a draggable window on screen

`DesiredPosition` and `StartingWindowSize` will both treat values from 0-1 as *fractions* of the total viewport size. This is per-axis, so it's possible to do something like `StartingWindowSize=[200,0.5]`, with those values representing a window that is *half* of the total height of the viewport while only being 200 slate units wide

`Alignment` Will always treat the inputed value as a fraction of the window's initial size onscreen

`IsResizable` Handles whether the user is allowed to resize the window. This will *not* block the SetWindowSize function. Accomplished by showing/hiding the appropriate buttons

`Widget` is your custom widget you wish to place inside the draggable window

The below diagram explains the relations between the different variables. If you're familiar with CanvasPanels, think of DesiredPosition as the anchor point

<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/Diagrams/WindowPlacementDiagram.png?raw=true">
</p>

Example usage: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Misc/AddDraggableWindowUsage.png?raw=true">
</p>

### DateTimeToString

| Function name | DateTimeToString |
| --- | --- |
| Function Library | Content/DRGLib/Main/LIB_F_Main |
| Inputs | `Format(String)` A string reflecting your desired format<br/>`DateTime(DateTime Structure)` The date you wish to format |
| Outputs | `ReturnValue(String)` A string with all keys replaced by the proper values from the DateTime input|

This node is designed to let you easily convert a DateTime object into readable text through a key value system
| Key | Value |
| --- | --- |
| `D` | Day of the month |
| `M` | Month of the year |
| `Y` | Year |
| `h` | Hour of the day |
| `m` | Minute of the hour |
| `s` | Second of the minute |
| `n` | Millisecond of the second |
| `\` | Escape character |

For example, a string like `D:M:Y h.m.s` would return a result similar to `01:13:2022 02.56.35`. If you want to include characters that are also keys in your output string, simply use the escape character. E.G. `T\he bell dot\h toll h` would return something like `The bell doth toll 02` 

Time entries will have leading zeroes to ensure a constant length

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Misc/DateTimeToStringImage.png?raw=true">
</p>

### IntToStringWithLeadingZeroes

| Function name | IntToStringWithLeadingZeroes |
| --- | --- |
| Function Library | Content/DRGLib/Main/LIB_F_Main |
| Inputs | `Int(Integer)`</br>`SignificantFigures(Integer)` |
| Outputs | `ReturnValue(String)` A string with the leading zeroes added|

This node allows for placing the leading zeroes in front of an integer to make sure it looks good on screen. 

For example, an input of `Int=34` and `SignificantFigures=5` would return `00034`

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Misc/IntToStringWithLeadingZeroesImage.png?raw=true">
</p>

### TimeSpanToString

| Function name | TimeSpanToString |
| --- | --- |
| Function Library | Content/DRGLib/Main/LIB_F_Main |
| Inputs | `Format(String)` A string reflecting your desired format<br/>`TimeSpan(Timespan Structure)` The timespan you wish to format |
| Outputs | `ReturnValue(String)` A string with all keys replaced by the proper values from the TimeSpan input|

This node is designed to let you easily convert a DateTime object into readable text through a key value system
| Key | Value |
| --- | --- |
| `h` | Hours |
| `m` | Minutes off the hour |
| `s` | Seconds off the minute |
| `n` | Milliseconds off the second |
| `\` | Escape character |

Similar to DateTimeToString, but for a timespan structure

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Misc/TimespanToStringImage.png?raw=true">
</p>

## Macros

Macros are distinctly different from function libraries, but serve a similar purpose so I'm putting them here

### EnumToStringArray

| Function name | EnumToStringArray |
| --- | --- |
| Function Library | Content/DRGLib/Main/LIB_M_BasicMacros |
| Inputs | `ResetArray(Exec)` Empties the stored array<br/>`LoopBody(Exec)`<br/>`EnumValue(String)` |
| Outputs | `PostReset(Exec)`<br/>`Variable(Array of Strings)` |

When used in concert with a ForEach\<EnumName\>, allows for easy generation of a string array containing the name of each enum entry. Useful for populating a combobox with enum values

Node Usage: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Macros/EnumToStringArrayUsage.png?raw=true">
</p>

### FindObjectWithClass

| Function name | FindObjectWithClass |
| --- | --- |
| Function Library | Content/DRGLib/Main/LIB_M_BasicMacros |
| Inputs | `Class(Object Class Reference)` The class to search for<br/>`Array(Array of Object references)` The array to find the object in |
| Outputs | `Return(Object reference)` The found object, requires casting to be useful<br/>`Found(Boolean)` Whether an object was found |

This macro locates an object of a specific class in an array. Useful for when an array has mixed object types.

Node Usage: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Macros/FindObjectWithClassUsage.png?raw=true">
</p>

### SelectUsingExecLine

| Function name | SelectUsingExecLine |
| --- | --- |
| Function Library | Content/DRGLib/Main/LIB_M_BasicMacros |
| Inputs | `PickA(Exec)`<br/>`PickB(Exec)`<br/>`A(Wildcard)`<br/>`B(WildCard)` |
| Outputs | `then(exec)`<br/>`Output(Wildcard)` |

Similar to a normal select node, but allows for picking based on execution lines

### StoreTempArray

| Function name | StoreTempArray |
| --- | --- |
| Function Library | Content/DRGLib/Main/LIB_M_BasicMacros |
| Inputs | `InValue(Array of wildcards)` |
| Outputs | `OutValue(Array of wildcards)` |

Temporarily stores a variable using macro "local variable" nodes. Recommended for very short term uses, just use a normal variable if you can't fit it all on one screen

### StoreTempVariable

| Function name | StoreTempVariable |
| --- | --- |
| Function Library | Content/DRGLib/Main/LIB_M_BasicMacros |
| Inputs | `InValue(wildcard)` |
| Outputs | `OutValue(wildcard)` |

Temporarily stores a variable using macro "local variable" nodes. Recommended for very short term uses, just use a normal variable if you can't fit it all on one screen

### WaitForWidgetsReady

| Function name | WaitForWidgetsReady |
| --- | --- |
| Function Library | Content/DRGLib/Main/LIB_M_BasicActorMacros |
| Outputs | `Now(exec)` Fires immediately<br/>`WidgetsReady(exec)` Fires when widgets are ready to be added to the viewport |

A simple loop to spin until the viewport accepts widgets

Node Usage: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Macros/WaitForWidgetsReadyUsage.png?raw=true">
</p>

## Print

### PrintString

| Function name | PrintString |
| --- | --- |
| Function Library | Content/DRGLib/PrintFunctions/LIB_F_Print |
| Inputs | `LIB_A_MainRef(LIB_A_Main Object Reference)`<br/>`Text(String)` The string to print<br/>`Color(LinearColor Structure)` The color of the text to print<br/>`Lifetime(Float)` How many seconds the string stays onscreen|

A simple node to print out things. Note that `Text(String)` is a `String`, and not `Text`. Don't be fooled by the name.

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Print/PrintStringImage.png?raw=true">
</p>

## Sort

These functions deal with sorting arrays and keeping them sorted. Why isn't this built in for UE blueprints? Good question!

### SubFunctions

__Everything in the SubFunctions category is intended for INTERNAL usage.__

Call them if you want, but they really aren't much use on their own. They all get called by the main sorting functions so they can do their jobs

### CompareString

| Function name | CompareString |
| --- | --- |
| Function Library | Content/DRGLib/Sorting/LIB_F_Sort |
| Inputs | `A(String)`<br/>`B(String)` |
| Outputs | `A>B(Boolean)` |

Allows you to compare two strings alphabetically. Case insensetive.

Under the hood strings are converted to lowercase then compare the Unicode numbers per character. So this should in theory sort any set of strings, but no promises on how it will handle non-english text

Truth table:
| Comparison | Result |
| --- | --- |
| A="a"<br/>B="a" | False |
| A="b"<br/>B="a" | True |
| A="a"<br/>B="b" | False |
| A="a"<br/>B="A" | False |
| A="aa"<br/>B="a" | True |
| A="Aa"<br/>B="a" | True |

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Sort/CompareStringImage.png?raw=true">
</p>

### FloatQuickSort

| Function name | FloatQuickSort |
| --- | --- |
| Function Library | Content/DRGLib/Sorting/LIB_F_Sort |
| Inputs | `FloatArray(Array of Strings)` |

Sorts an array of floats with the quicksort algorithm

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Sort/FloatQuickSortImage.png?raw=true">
</p>

### ObjectInsertIntoSortedArray

| Function name | ObjectInsertIntoSortedArray |
| --- | --- |
| Function Library | Content/DRGLib/Sorting/LIB_F_Sort |
| Inputs | `ObjectArray(Array of Object References)`<br/>`ObjectToInsert(Object Reference)`<br/>`SortInterface(LIB_I_SortInterface)` Any object that utilizes the LIB_I_SortInterface |

Inserts an object into a sorted array at it's proper location. If the array is unsorted there's no telling where the object will go

Implemented through a clumsy binary search. But it works so that's what matters

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Sort/ObjectInsertIntoSortedArrayImage.png?raw=true">
</p>

### ObjectQuickSort

| Function name | ObjectQuickSort |
| --- | --- |
| Function Library | Content/DRGLib/Sorting/LIB_F_Sort |
| Inputs | `ObjectArray(Array of Object References)`<br/>`SortInterface(LIB_I_SortInterface)` Any object that utilizes the LIB_I_SortInterface |

Sorts an array of objects with the quickSort algorithm

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Sort/ObjectQuickSortImage.png?raw=true">
</p>

### StringInsertIntoSortedArray

| Function name | StringInsertIntoSortedArrayImage |
| --- | --- |
| Function Library | Content/DRGLib/Sorting/LIB_F_Sort |
| Inputs | `StringArray(Array of Strings)`<br/>`StringToInsert(String)` |

Inserts a String into a sorted array at it's proper location. If the array is unsorted there's no telling where the String will go

Implemented through a clumsy binary search. But it works so that's what matters

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Sort/StringInsertIntoSortedArrayImage.png?raw=true">
</p>

### StringQuickSort

| Function name | StringQuickSort |
| --- | --- |
| Function Library | Content/DRGLib/Sorting/LIB_F_Sort |
| Inputs | `StringArray(Array of Strings)` |

Sorts an array of strings with the quicksort algorithm

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Sort/StringQuickSortImage.png?raw=true">
</p>

## Trace

## LineTraceByChannel(Niagara)

| Function name | LineTraceByChannel(Niagara) |
| --- | --- |
| Function Library | Content/DRGLib/TraceFunctions/LIB_F_LineTrace |
| Inputs | `Start(Vector)`<br/>`End(Vector)`<br/>`TraceChannel(ETraceTypeQuery Enum)`<br/>`TraceComplex(Boolean)`<br/>`ActorsToIgnore(Array of Actor object references)`<br/>`DrawDebugType(EDrawDebugTrace Enum)`<br/>`IgnoreSelf(Boolean)`<br/>`TraceColor(LinearColor structure)`<br/>`TraceHitColor(LinearColor structure)`<br/>`DrawTime(Float)` |
| Outputs | `OutHit(HitResult structure)`<br/>`ReturnValue(Boolean)` |

This function works similarly to the default UE linetrace function, but allows for debug visualizations ingame. 

## Watches

### AddDebugWatch

| Function name | AddDebugWatch |
| --- | --- |
| Function Library | Content/DRGLib/Debug/LIB_F_Watch |
| Inputs | `LIB_A_MainRef(LIB_A_Main object reference)`</br>`WatchDisplayName(String)` The name of the watch</br>`Category(Array of Strings)` The category of the watch</br>`Description(String)` A short description of what the watch does. Currently used only in the ActiveWatches settings page, and will likely stay that way</br>`VariableTypeColor(LIB_DEB_E_VariableType Enum)` What type of variable this is. Used ONLY to select a preset color, has no change on how Watch is tracked</br>`ColorOverride(LinearColor Structure)` If the preset colors are too limiting, you can enter any LinearColor here</br>`UseOverride(Boolean)` Whether or not we want to use the provided color override. |
| Outputs | `CreatedValueHolder(LIB_DEB_O_ValueHolder Object reference)` The value holder allowing you to pass the watches' value to DRGLib |

Adds a Debug Watch to DRGLib. 

- **Colors are used only when the watch is added to the HUD**
- **In order to simplify storage of HUD settings, your watch is uniquely identified by its combination of category and name. While there is technically nothing stopping you from having two watches with the same name/category, it is not recommended**


Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Watch/AddDebugWatchImage.png?raw=true">
</p>

### DumpAllWatchesToLog

| Function name | DumpAllWatchesToLog |
| --- | --- |
| Function Library | Content/DRGLib/Debug/LIB_F_Watch |
| Inputs | `LIB_A_MainRef(LIB_A_Main object reference)` |

Requests an update from every Debug Watch and prints them to the log

Node Appearance: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Watch/DumpAllWatchesToLogImage.png?raw=true">
</p>

# Interfaces

## LIB_I_Sort

### CompareFunction

| Function name | CompareFunction |
| --- | --- |
| Interface | Content/DRGLib/Sorting/LIB_I_Sort |
| Inputs | `A(Object Reference)`</br>`B(Object Reference)` |
| Outputs | `A>B(Boolean)` |

This function is what lets the object sorting function lib work. 

[ObjectQuickSort](https://github.com/SamsDRGMods/DRGLib/wiki/Documentation;-Full#objectquicksort) and [ObjectInsertIntoSortedArray](https://github.com/SamsDRGMods/DRGLib/wiki/Documentation;-Full#objectinsertintosortedarray) will need an input that implements this function

The below image shows an example of how to use this to compare two objects

<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/Interfaces/LIB_I_Sort/CompareFunctionUsage.png?raw=true">
</p> 

## LIB_I_DRGLib

### DRGLibStartupComplete

| Function name | DRGLibStartupComplete |
| --- | --- |
| Interface | Content/DRGLib/Main/LIB_I_DRGLib |
| Inputs | `LIB_A_MainReference(LIB_A_Main Actor Reference)` |

Guaranteed to call only once, and after DRGLib is ready. Best used to set up anything in your mod that relies on DRGLib being ready with a LIB_A_Main Reference, like custom inputs or debug watches

## LIB_I_TreeViewCustomWidget

### DataObjectSet

| Function name | DataObjectSet |
| --- | --- |
| Interface | Content/DRGLib/UITemplates/TreeView/LIB_I_TreeViewCustomWidget |
| Inputs | `NewDataObject(LIB_O_TreeViewDataObject reference)` |

Called whenever a new data object is assigned to this widget

### UpdateStyle

| Function name | UpdateStyle |
| --- | --- |
| Interface | Content/DRGLib/UITemplates/TreeView/LIB_I_TreeViewCustomWidget |

Called whenever the TreeView updates it's own style and recommends that custom widgets update their own style as well

# Objects

## Intro

There are a few objects in DRGLib that your mod may interact directly with, like the LIB_A_Main or LIB_W_DraggableWindow

## LIB_A_Main

This object is responsible for spawning all of DRGLib's feature managers, as well as providing a single place in order to get references to those specific feature managers

### Variables

| Variable name | Variable type | Description |
| --- | --- | --- |
| `ActiveManagers` | Array of LIB_A_ManagerParent Object references | This variable stores each spawned feature manager. Using FindObjectWithClass lets the function libraries use this variable effectively |

### Event Dispatchers

| Name | Inputs | Description |
| --- | --- | --- |
| `InitComplete` | | Called when DRGLib has finished loading. If you require optimal response time for your mod you can bind to this dispatcher after you establish that DRGLib is not ready |

## LIB_DEB_O_ValueHolder

This object is how your mod communicates a Debug Watches' value to DRGLib. A debug watch is what allows DRGLib to show simple displays like the current FPS, or the players position. They will also be dumped to the log every time the user pressed the appropriate button (Default F4)

In order to set up a debug watch effectively, you only need 4 nodes. One to add the Watch to DRGLib, two for the event dispatcher, and one to set the variable's value. You can see an example of this below.

<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Watch/AddDebugWatchUsage.png?raw=true">
</p>

### Variables

| Variable name | Variable type | Description |
| --- | --- | --- |
| `Value` | String | The current value of the watch. |

### Functions

#### SetValue

This function allows you to set the current value of the watch. Honestly, I don't know why I made it a function

### Event Dispatchers

| Name | Inputs | Description |
| --- | --- | --- |
| `RequestNewValue` | `ValueHolder(LIB_DEB_O_ValueHolder Object reference )` | This dispatcher is called by DRGLib when a watch needs to be updated. Will be called once a frame while a watch is in the active debug HUD, or whenever the user requests a dump of all watches |

## LIB_O_TreeViewObject

### Variables

| Variable name | Variable type | Description |
| --- | --- | --- |
| HeldObject | Object Reference |  |
| EntryName | String |  |

### Functions

#### GetDepth

| Function name | GetDepth |
| --- | --- |
| Outputs | `Depth(Integer)` |

Gets how "Deep" in the tree this object is. Used mostly to decide on spacing from the left side of a tree view

## LIB_W_DraggableWindow

This object allows you to place a slick draggable window on screen to hold a popup widget or something like that

### Functions

#### RepositionWindow

| Function name | RepositionWindow |
| --- | --- |
| Inputs | `Target`</br>`DesiredPosition(Vector2D Structure)`</br>`Alignment(Vector2D Structure)` |

This function repositions the window in the viewport. 
When inputting a desired position from 0-1 it is treated as a fraction of the total viewport size

Alignment is how the window aligns relative to the desired position

**How position and alignment are used**
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/Diagrams/WindowPlacementDiagram.png?raw=true">
</p>
Node appearance
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/Objects/LIB_W_DraggableWindow/RepositionWindowImage.png?raw=true">
</p>

#### MoveBackOnscreen

| Function name | MoveBackOnScreen |
| --- | --- |
| Inputs | `Target` |

Checks whether the window is off-screen, and moves it back on screen if so

Node appearance
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/Objects/LIB_W_DraggableWindow/MoveBackOnscreenImage.png?raw=true">
</p>

#### SetWindowSize

| Function name | SetWindowSize |
| --- | --- |
| Inputs | `Target`</br>`NewSize(Vector2D Structure)` |

Resizes the window. When fed a value from 0-1, it is treated as a percentage of the total Viewport size. Otherwise, it's treated as slate units

Node appearance
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/Objects/LIB_W_DraggableWindow/SetWindowSize.png?raw=true">
</p>

## LIB_W_WidgetTemplateBase

This object is the base for all of the widget templates, and all functions inside it are used by those templates in some way

### Variables

| Variable name | Variable type | Description |
| --- | --- | --- |
| `TooltipDelay` | Float | How long before the tooltip is shown when hovering a compatible widget template |
| `TooltipModifier` | LIB_S_ColorModifier | The base color of the tooltip |
| `TooltipBackgroundModifier` | LIB_S_ColorModifier | How to modify the base tooltip color to make the background |
| `TooltipTextModifier` | LIB_S_ColorModifier | How to modify the base tooltip color to make the text |

### Events

| Event name | Inputs | Description |
| --- | --- | --- |
| PreConstruct | `IsDesignTime(boolean)` | Calls `UpdateWidgetStyle`. Overridden by many templates so that they can accurately color themselves in the editor |
| Construct | | Calls `UpdateWidgetStyle` |

### Functions

#### UpdateWidgetStyle

| Function Name | UpdateWidgetStyle
| --- | --- |

Provides a standard function for each WidgetTemplate to override

Node appearance
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/Objects/LIB_W_WidgetTemplateBase/UpdateWidgetStyleImage.png?raw=true">
</p>

#### GetForegroundColor

| FunctionName | GetForegroundColor |
| --- | --- |
| Inputs | `Widget(UserWidget object reference)` |
| Outputs | `ForegroundColor(LinearColor structure)` |

Scours the widget hierarchy for the foreground color the widget input inherits

Node appearance
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/Objects/LIB_W_WidgetTemplateBase/GetForegroundColorImage.png?raw=true">
</p>

#### GetTooltipWidget

| FunctionName | GetTooltipWidget |
| --- | --- |
| Outputs | `ReturnValue(Widget Object reference)` |

Creates a new LIB_WT_Tooltip using the tooltip text of the widget. Used as a binding for GetTooltipWidget in most WidgetTemplates

Node appearance
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/Objects/LIB_W_WidgetTemplateBase/GetTooltipWidgetImage.png?raw=true">
</p>

#### ModifyColor

| FunctionName | ModifyColor |
| --- | --- |
| Inputs | `Base(LinearColor structure)`</br>`Modifier(LIB_S_ColorModifier structure)` |
| Outputs | `ModifiedColor(LinearColor structure)` |

Modifies the base color by the modifier input. Used to allow for a consistent style for a widget (E.G. the border should be 70% as bright as the center)

Node appearance
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/Objects/LIB_W_WidgetTemplateBase/ModifyColorImage.png?raw=true">
</p>

#### ModifyElement

| FunctionName | ModifyElement |
| --- | --- |
| Inputs | `Base(Float)`</br>`Modifier(LIB_S_ColorElementModifier structure)` |
| Outputs | `ModifiedValue(Float)` |

Modifies a float using the parameters defined by `Modifier` (e.g. setting it to 0.5 or adding 20 to it) 

Node appearance
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/Objects/LIB_W_WidgetTemplateBase/ModifyElementImage.png?raw=true">
</p>

#### GetParentUserWidget

| FunctionName | GetParentUserWidget |
| --- | --- |
| Inputs | `Target(Widget object reference)` |
| Outputs | `UserWidget(UserWidget object reference)` |

Returns the parent user widget in the hierarchy. Used by GetForegroundColor in order to locate the correct color

# Widget Templates

## LIB_WT_Button

### Variables

| Variable name | Variable type | Description |
| --- | --- | --- |
| ButtonText | Text | The text to put inside the button |
| ClickedModifier | LIB_S_ColorModifier | The modifier to use when the button is pressed |
| HoveredModifier | LIB_S_ColorModifier | The modifier to use while the button is hovered with a mouse |
| TextModifier | LIB_S_ColorModifier | The modifier to use for the text |
| FontSize | Integer | |

### Event dispatchers

| Name | Inputs | Description |
| --- | --- | --- |
| OnClicked | | Called every time the button is clicked |

## LIB_WT_Checkbox

### Variables

| Variable name | Variable type | Description |
| --- | --- | --- |
| ClickedModifier | LIB_S_ColorModifier | The modifier to use when the checkbox is clicked |
| HoveredModifier | LIB_S_ColorModifier | The modifier to use while the checkbox is hovered with the mouse |

### Functions

#### GetIsChecked

| Function name | GetIsChecked |
| --- | --- |
| Outputs | `IsChecked(Boolean)` |

Return whether the checkbox is currently checked

#### ToggleCheckedState

| Function name | ToggleCheckedState |
| --- | --- |

Toggles the current checkbox state, and plays the animation

#### SetIsChecked

| Function name | SetIsChecked |
| --- | --- |
| Inputs | `NewIsChecked(Boolean)` |

Sets whether the checkbox is checked, skipping any animations

### Event dispatchers

| Name | Inputs | Description |
| --- | --- | --- |
| OnClicked | `IsChecked(Boolean)` | Called every time the checkbox is clicked |

## LIB_WT_ColorPicker

### Variables

| Variable name | Variable type | Description |
| --- | --- | --- |
| SelectedColor | LinearColor structure | Best used to set the default value from the widget editor, use getter and setter functions otherwise |
| MenuBackgroundModifier | LIB_S_ColorModifier | The modifier to use to define the background color of the color picker menu |
| OpacityChangeable | Boolean | Whether the opacity should be allowed to be changed through the widget |

### Functions

#### SetSelectedColor

| Function name | SetSelectedColor |
| --- | --- |
| Inputs | `NewColor(LinearColor structure)` |

Sets the selected color and updates displayed values to match

#### GetSelectedColor

| Function name | GetSelectedColor |
| --- | --- |
| Outputs | `SelectedColor(LinearColor structure)` |

Gets whatever color is currently selected

### Event dispatchers

| Name | Inputs | Description |
| --- | --- | --- |
| OnChangesConfirmed | `SelectedColor(LinearColor structure)` | Called when the user finishes selecting a new color |

## LIB_WT_Combobox

The LIB_WT_Combobox is a custom implementation of a Combobox widget.

Internally it stores an array of options, and an index of the selected option. Upon clicking the "Header" it opens a popup menu with a list of available options. When clicking an option it is selected. 

It is possible for no item to be selected. In that case the stored item index is -1

### Variables

| Variable name | Variable type | Description |
| --- | --- | --- |
| DefaultOptions | Array of Strings | Used to initially populate the combobox |
| TextModifier | LIB_S_ColorModifier | The color of all text in the combobox |
| HoverModifier | LIB_S_ColorModifier | Used both when hovering the header and items in the menu |
| ClickModifier | LIB_S_ColorModifier | Used both when hovering the header and items in the menu |
| HeaderModifier | LIB_S_ColorModifier | Used for the background of the header "The main button you see when nothing else is visible |
| ActiveItemModifier | LIB_S_ColorModifier | The modifier for whichever item in the menu is selected |
| InactiveItemModifier | LIB_S_ColorModifier | The modifier for every item not selected |
| MenuBGModifier | LIB_S_ColorModifier | The modifier used for the menu Background. Seen mostly under the scroll bar, or when items are transparent |
| FontSize | Integer | |

### Functions

#### AddOption

| Function name | AddOption |
| --- | --- |
| Inputs | `Option(String)` |

Adds a new option to the combobox

#### ClearOptions

| Function name | ClearOptions |
| --- | --- |

Completely removes every option from the combobox

#### ClearSelection

| Function name | ClearSelection |
| --- | --- |

Sets the currently selected index to -1

#### IsOpen

| Function name | IsOpen |
| --- | --- |
| Outputs | `Open(Boolean)` |

Returns whether the Combobox is currently open

### RemoveOption

| Function name | RemoveOption |
| --- | --- |
| Inputs | `Option(String)` |

Removes every instance of the selected option from the Combobox while preserving the selected option using SetSelectedOption

#### RemoveIndex

| Function name | RemoveIndex |
| --- | --- |

Removes the option at a given index of the Combobox. If this index is the selected index; reset selected index to -1

#### SetSelectedOption

| Function name | SetSelectedOption |
| --- | --- |
| Inputs | `Option(String)`</br>`CallSelectionChanged(Boolean)` |

Sets the selected option to `Option`. If `Option` is not found in the Combobox options, then set selected index to -1

Will not call `UserChangedSelection` unless `CallSelectionChanged` is True

#### GetSelectedOption

| Function name | GetSelectedOption |
| --- | --- |
| Outputs | `Option(String)` |

Gets the currently selected option, or "" if no option is selected

#### SetSelectedIndex

| Function name | SetSelectedIndex |
| --- | --- |
| Inputs | `Index(Integer)`</br>`CallSelectionChanged(Boolean)` |

Sets the selected Index to `Index`. If `Index` is out of range(-1 to Options length-1), do nothing

Will not call `UserChangedSelection` unless `CallSelectionChanged` is True

#### GetSelectedIndex

| Function name | GetSelectedIndex |
| --- | --- |
| Outputs | `ReturnValue(Integer)` |

Returns the index of the selected option, or -1 if no option is selected

#### GetOptions

| Function name | GetOptions |
| --- | --- |
| Outputs | `Options(Array of Strings)` |

Returns the array of available options for the combobox

#### SetOptions

| Function name | SetOptions |
| --- | --- |
| Inputs | `Options(Array of Strings)`</br>`CallSelectionChanged(Boolean)` |

Completely replaces the options available in the combobox and sets the selected index to -1

Will not call `UserChangedSelection` unless `CallSelectionChanged` is True

#### UpdateDisplayedValues

| Function name | UpdateDisplayedValues |
| --- | --- |

Makes sure that the header and menu have the correct options displayed. Called by all the setter functions automatically

#### RegenerateOptions

| Function name | RegenerateOptions |
| --- | --- |

Just calls UpdateDisplayedValues. Is included for legacy compatibility from before the Combobox redesign

### Event dispatchers

| Name | Inputs | Description |
| --- | --- | --- |
| UserChangedSelection | `SelectedItem(String)` | Called when the user changes their selection |
| OnOpening | | Called when the user opens the combobox |

## LIB_WT_ExpandableArea

### Variables

| Variable name | Variable type | Description |
| --- | --- | --- |
| IsExpanded | Boolean | Whether the area is currently expanded |
| ShouldAnimate | Boolean | |
| FontSize | Integer | |
| AreaName | Text | What to write for the text that shows on the header of the area |
| AnimateSpeed | Float | How fast the area should open in slate units/second when animating |
| HeaderBGModifier | LIB_S_ColorModifier | The color used for the header button |
| TextModifier | LIB_S_ColorModifier | The color used for the text in the header |
| ArrowModifier | LIB_S_ColorModifier | The modifier used for the arrow in the header |
| HoveredModifier | LIB_S_ColorModifier | Used by the header when hovered by the mouse |
| ClickedModifier | LIB_S_ColorModifier | Used by the header when clicked by the mouse |
| ContentBGModifier | LIB_S_ColorModifier | Used for the background of the main content area |

### Functions

#### SetExpansion

| Function name | SetExpansion |
| --- | --- |
| Inputs | `IsExpanded(Boolean)` |

Sets whether the area is expanded, skipping any animations

#### UpdateDisplayedValues

| Function name | UpdateDisplayedValues |
| --- | --- |

Updates the state of the widget to match the held variables

#### ToggleExpansion

| Function name | ToggleExpansion |
| --- | --- |

Toggles the expansion state of the area, playing the appropriate animations

## LIB_WT_ImageButton

### Variables

| Variable name | Variable type | Description |
| --- | --- | --- |
| Image | Texture2D |  |
| TargetImageSize | Vector2D | |
| ImageModifier | LIB_S_ColorModifier | |
| ButtonModifier | LIB_S_ColorModifier | |
| ClickedModifier | LIB_S_ColorModifier | |
| HoveredModifier | LIB_S_ColorModifier | |

### Event dispatchers

| Name | Inputs | Description |
| --- | --- | --- |
| OnClicked | | Called when the button is pressed |

## LIB_WT_InputKeySelector

This widget template is used to set and keep track of a DRGLib custom input. By simply including it in your UI you can create a custom input, or you can go through some manual setup using the DRGLib Input function library

### Variables

| Variable name | Variable type | Description |
| --- | --- | --- |
| ActionName | Name | The action tracked by this IKS |
| DefaultAction | LIB_S_CustomInputStruct | Holds data for the custom input to create a default action if no existing action is found |
| ClickedModifier | LIB_S_ColorModifier | |
| HoveredModifier | LIB_S_ColorModifier | |
| TextModifier | LIB_S_ColorModifier | |
| FailedRemapModifier | LIB_S_ColorModifier | Used by the warning popup when an attempted remap is not permitted by the overlap behavior |
| RemapWarningModifier | LIB_S_ColorModifier | Used by the warning popup when a remap succeeds but will overlap some other actions |
| FontSize | Integer | |

### Functions

#### ResetSelectedKey

| Function name | ToggleExpansion |
| --- | --- |

Checks the current mapping for `ActionName` and sets the IKS to match

## LIB_WT_IntSlider

### Variables

| Variable name | Variable type | Description |
| --- | --- | --- |
| MaxValue | Integer | The maximum value the slider can hold |
| BackfillModifier | LIB_S_ColorModifier | The color used to fill behind the handle |
| BackgroundModifier | LIB_S_ColorModifier | The color used to fill the background of the slider |
| HandleModifier | LIB_S_ColorModifier | The color used for the handle |

### Functions

#### SetSelectedValue

| Function name | SetSelectedValue |
| --- | --- |
| Inputs | `NewSelectedValue(Integer)` |

#### UpdateDisplayedValues

| Function name | UpdateDisplayedValues |
| --- | --- |

Updates the state of the visuals to match the stored variables

#### GetSelectedValue

| Function name | GetSelectedValue |
| --- | --- |
| Outputs | `SelectedValue(Integer)` |

## LIB_WT_Slider

### Variables

| Variable name | Variable type | Description |
| --- | --- | --- |
| BackfillModifier | LIB_S_ColorModifier | The color used to fill behind the handle |
| BackgroundModifier | LIB_S_ColorModifier | The color used to fill the background of the slider |
| HandleModifier | LIB_S_ColorModifier | The color used for the handle |

### Functions

#### SetPercent

| Function name | SetPercent |
| --- | --- |
| Inputs | FillPercent |

Sets the fill percent of the slider

#### UpdateDisplayedValues

| Function name | UpdateDisplayedValues |
| --- | --- |

Updates the state of the visuals to match the stored variables

### Event dispatchers

| Name | Inputs | Description |
| --- | --- | --- |
| OnValueChanged | `FillPercent(Float)` | Called whenever the slider is dragged |

## LIB_WT_Spinbox

### Variables

| Variable name | Variable type | Description |
| --- | --- | --- |
| MinValue | Float | The minimum value the Spinbox is allowed to store |
| Value | Float | The currently held value of the Spinbox |
| MaxValue | Float | The maximum value the Spinbox is allowed to store |
| NudgeMultiplier | Float | How much the Spinbox should change by when nudging |
| DragMultiplier | Float | An additional multiplier used while the user is dragging the Spinbox to nudge the value |
| BorderModifier | LIB_S_ColorModifier |  |
| BackgroundModifier | LIB_S_ColorModifier |  |
| FillModifier | LIB_S_ColorModifier |  |
| TextModifier | LIB_S_ColorModifier |  |
| HoveredModifier | LIB_S_ColorModifier |  |
| FontSize | Integer |  |

### Functions

#### GetCurrentValue

| Function name | GetCurrentValue |
| --- | --- |
| Outputs | `Value(Float)` |

#### SetCurrentValue

| Function name | SetCurrentValue |
| --- | --- |
| Inputs | `NewValue(Float)` |

#### NudgeCurrentValue

| Function name | NudgeCurrentValue |
| --- | --- |
| Inputs | `NudgeAmount(Float)` |
| Outputs | `NewValue(Float)` |

"Nudges" the current value of the Spinbox by `NudgeAmount`*`NudgeMultiplier`

#### UpdateDisplayedValues

| Function name | UpdateDisplayedValues |
| --- | --- |

Updates the state of the visuals to match the stored variables

### Event Dispatchers

| Name | Inputs | Description |
| --- | --- | --- |
| OnValueChanged | `InValue(Float)` | Called whenever the Spinbox is dragged |
| OnValueCommitted | `InValue(Float)` | Called whenever the value is committed (And the user is not actively dragging it) |

## LIB_WT_Textbox

### Variables

| Variable name | Variable type | Description |
| --- | --- | --- |
| StartingHintText | Text | The hint text used for the textbox at the start |
| FontSize | Integer |  |
| BackgroundModifier | LIB_S_ColorModifier |  |
| TextModifier | LIB_S_ColorModifier |  |
| BorderModifier | LIB_S_ColorModifier |  |

### Functions

#### GetText

| Function name | CurrentText |
| --- | --- |
| Outputs | `CurrentText(Text)` |

#### SetText

| Function name | SetText |
| --- | --- |
| Inputs | `NewText(Text)` |

#### SetHintText

| Function name | SetHintText |
| --- | --- |
| Inputs | `NewHintText(Text)` |

### Event Dispatchers

| Name | Inputs | Description |
| --- | --- | --- |
| OnTextChanged | `Text(Text)` | Called while typing new text |
| OnTextCommitted | `Text(Text)` | Called when the user finished typing text and unselects the text box |

## LIB_WT_TreeView

### Variables

| Variable name | Variable type | Description |
| --- | --- | --- |
| DepthMultiplier | Float | How far to the right each step of a nested object moves |
| FontSize | Integer |  |
| HoveredModifier | LIB_S_ColorModifier |  |
| ClickedModifier | LIB_S_ColorModifier |  |
| BackgroundModifier | LIB_S_ColorModifier |  |
| ExpansionArrowModifier | LIB_S_ColorModifier |  |
| TextModifier | LIB_S_ColorModifier |  |
| CustomWidgetModifier | LIB_S_ColorModifier | The modifier used to set the foreground color of custom widgets |
| CustomWidgetClass | User Widget Class | The widget that is generated for each data object |

### Functions

#### AddItem

| Function name | AddItem |
| --- | --- |
| Inputs | `ObjectToAdd(Object Reference)`</br>`Category(Array of Strings)`</br>`EntryName(String)` |

#### RemoveItem

| Function name | RemoveItem |
| --- | --- |
| Inputs | `ObjectToRemove(Object Reference)` |

#### ClearList

| Function name | CurrentText |
| --- | --- |
| Inputs | `ObjectToRemove(Object Reference)` |

### Event Dispatchers

| Name | Inputs | Description |
| --- | --- | --- |
| ItemClicked | `Object(Object Object Reference)` |  |
| CustomWidgetGenerated | `WidgetRef(User Widget Object Reference)` |  |

## LIB_WT_WarningPopup

### Variables

| Variable name | Variable type | Description |
| --- | --- | --- |
| FontSize | Integer |  |
| TextModifier | LIB_S_ColorModifier |  |
| BackgroundModifier | LIB_S_ColorModifier |  |
| BorderModifier | LIB_S_ColorModifier |  |

### Functions

#### DisplayWarning

| Function name | DisplayWarning |
| --- | --- |
| Inputs | `PopupText(Text)`</br>`PopupColor(LinearColor)`</br>`Duration(Float)` |

# Structures

## LIB_S_ColorElementModifier

| Value | Type | Description |
| --- | --- | --- |
| ModifyType | LIB_E_ModifyType | How this color element should be modified |
| ModifyValue | Float | How much to modify the element by |

## LIB_S_ColorModifier

| Value | Type | Description |
| --- | --- | --- |
| UseOverride | Boolean | Whether to skip the normal modify process and just use the `OverrideColor` |
| OverrideColor | LinearColor | The color we use if `UseOverride` is true |
| HueModifier | LIB_S_ColorElementModifier | Defines how to modify the hue of a color |
| SaturationModifier | LIB_S_ColorElementModifier | Defines how to modify the Saturation of a color |
| ValueModifier | LIB_S_ColorElementModifier | Defines how to modify the value of a color |
| AlphaModifier | LIB_S_ColorElementModifier | Defines how to modify the alpha of a color |

This stuct is used by `LIB_W_WidgetTemplateBase`'s `ModifyColor` function to decide how to treat the base color

## LIB_S_CustomInputStruct

| Value | Type | Description |
| --- | --- | --- |
| ActionName | Name | The name of the action |
| ActionChord | InputChord structure | The button(s) to press to activate the action |
| OverlapBehavior | LIB_E_InputOverlap | Whether this action should overlap with any other inputs |

This struct is used mostly by LIB_A_InputManager to manage custom input actions

# Enumerations

## LIB_E_InputOverlap

| Enumerators |
| --- |
| AllowOverlaps |
| OverlapCustomOnly |
| OverlapGameOnly |
| NoOverlaps |

Governs how the input manager should handle a given custom input in relation to overlapping inputs from the game

## LIB_E_LogSeverity

| Enumerators |
| --- | 
| Error |
| Warning |
| Info |
| VerboseOnly |
| InfoNoPrint |

Governs how a given log entry is labelled, and whether it is printed to the screen (Based on user settings of course)

## LIB_E_ModifyType

| Enumerators |
| --- |
| Set |
| Add |
| Multiply |

Governs how a given Element of a color should be modified

## LIB_E_SpinboxState

| Enumerators |
| --- |
| Idle |
| EditingText |
| Dragging |
| DraggingSkipNudge |
| MouseDown |

Used by LIB_WT_Spinbox to keep track of it's current state