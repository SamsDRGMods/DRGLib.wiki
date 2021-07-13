# Introduction
DRGLib is built to be easily upgradable and backwards compatible. This can make it slightly difficult to implement into your UE project. Hopefully this guide will help make that easier :)

## Options
There are 2 main ways to include DRGLib in your project.  

- If you are starting a brand new project I'd suggest using the [DRGLibModTemplate](https://github.com/SamsDRGMods/DRGLibModTemplate). This repository is pre-formatted for easy updating.
- If you need to add DRGLib to an existing project, continue with this guide

## Including DRGLib in an existing project
### Step 1. download the source
Download the most recent source code from [releases](https://github.com/SamsDRGMods/DRGLib/releases)

### Step 2. copy DRGLib into your project folder
Grab the DRGLib folder from DRGLib UE project\Content\DRGLib and put it into the content folder of your UE project  

### Step 3. Exclude DRGLib from cooking
I suggest excluding DRGLib from the cooking in your project. You can do this in Project settings>Packaging>Packaging>Directories to never cook. The reason for this is so that the user can install DRGLib separately  

<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/ProjectSetupGuide/DisableCooking.png?raw=true" title="How to disable cooking for the DRGLib folder">
</p>
