# Introduction
Here's loosely-organized list of things you should *definitely* know about DRGLib before you make a mod with it, and some guides on best practices

# FAQ

## Why shouldn't I pack DRGLib?

Conceptually, the idea of DRGLib is to be a function library that can be updated *independently* of the mods that rely on it. That way, major bugs can be fixed without forcing everyone who makes a mod with DRGLib to update their mods

For this reason, you call functions from DRGLib through a "Dummying" method, similar to if you wanted to call a game function.

## What's up with the LIB_A_MainRef in *insert function name*?
DRGLib spawns in one main actor, fittingly named LIB_A_Main. That main actor handles logic for any function that needs access to specific features, like printing or logging. There is a built-in function to help you get a reference to it, [GetLIB_A_MainRef](https://github.com/SamsDRGMods/DRGLib/wiki/Documentation;-Full#getlib_a_mainref)

*It's recommended to save this function to a variable, as it doesn't have great performance, especially called multiple times per frame*

## How do I update to a new version of DRGLib?
First, make sure you [actually need to update](https://github.com/SamsDRGMods/DRGLib/wiki/Documentation;-When-do-I-need-to-update). Then close your project, delete the DRGLib folder from Content, and follow the [Using DRGLib in your mod](https://github.com/SamsDRGMods/DRGLib/wiki/Tutorial;-Using-DRGLib-in-your-mod) tutorial.

# Best practices

- Wait to set up inputs or pages until [DRGLibStartupComplete](https://github.com/SamsDRGMods/DRGLib/wiki/Documentation;-Full#DRGLibStartupComplete) is called on your mod actor
- **Only** use functions and object listed in [the documentation](https://github.com/SamsDRGMods/DRGLib/wiki/Documentation;-Full). Any function not present there is considered internal and is subject to change without warning
  - If you find a function that isn't documented and you feel it should be, please open an issue with the documentation tag and describe the function/object that is undocumented
