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

#### GetLIB_A_MainRef

| Function name | GetLIB_A_MainRef |
| --- | --- |
| Function Library | Content/DRGLib/Main/LIB_F_Main |
| Outputs | `ReturnValue(LIB_A_Main Object reference)` Returns a reference to the LIB_A_Main |

Many functions require a LIB_A_Main reference. This node lets you get one. Recommended usage is to store to a variable, since the reference will stay valid until the mission ends

Example usage: 
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/FullDocs/FunctionLibs/Uncategorized/GetLIB_A_MainRefUsage.png?raw=true">
</p>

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

#### ValidateLIB_A_MainRef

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