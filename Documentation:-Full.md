# Intro
Welcome to the DRGLib documentation! This page is always a WIP, but I'll do my best to keep it up to date and relevant.

The source used to generate reference images can be found at [the TutorialSources repo, under the Documentation project](https://github.com/SamsDRGMods/TutorialSources/tree/main/DRGLibTutorials/Documentation)

# General usage
A quick intro on DRGLib usage, including wtf I mean be "Feature managers" and how to get a LIB_A_MainRef

# Function Libraries
## Intro
There are a few function libraries built in to help with specific, difficult to manage tasks, as well as interface with the game in a useful way. They are separated into categories, as listed in the image below
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/RightClickMenu.png?raw=true">
</p>

### Uncategorized

These functions relate directly to DRGLib, helping your mod interface with it

#### IsDRGLibReady

| Function name | IsDRGLibReady |
| --- | --- |
| Function Library | Content/DRGLib/Main/LIB_F_Main |
| Outputs | `ReturnValue(bool)` Returns true if DRGLib is ready for commands relating to the managers |

Any function requiring a "Lib_A_MainRef" will need to wait for DRGLib to prepare the various feature managers. This function helps simplify that process. 

Example usage: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Uncategorized/IsDRGLibReadyUsage.png?raw=true">
</p>