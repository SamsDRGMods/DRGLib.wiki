# Introduction
DRGLib is built to be easily upgradable and backwards compatible. This can make it slightly difficult to implement into your UE project. Hopefully this guide will help make that easier :)

## Step 1: Download the DRGLib files

### 1.A Options
There are 2 main ways to include DRGLib in your project.  

- You can include the full DRGLib source in your project
  - The main advantage to this approach is that it lets you view the source and understand how it is implemented
  - The main disadvantage is that it will clog up your project with many objects you may not actually need
  - _If you don't know what it means to "Dummy" a game blueprint, I highly recommend going with the devkit_
- You can use the [DRGLib devkit files](https://github.com/SamsDRGMods/DRGLibDevkitFiles)
  - This approach tends to be much simpler

### 1.AA Downloading the full source  
To get the full source in your mod simply download the most recent version from the main page

<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/ProjectSetupGuide/DownloadSource.png?raw=true" title="How to download the DRGLib source code">
</p>

### 1.AB downloading the devkit files
Download the most recent version from [releases](https://github.com/SamsDRGMods/DRGLibDevkitFiles/releases)

## Step 2. copy DRGLib into your project folder
Whether using the full source code or just the Devkit, from here you just need to find Content\DRGLib and copy that folder into your project's own content directory

**If using the full source**
When using the full source you will ALSO need the following folders:
- Content/UI
- Source
- Content/_ModHub

These folders contain dummies of some of the Game's functions and objects, and are required for the full source to allow you to package properly

You will also need to include dummies of the Game's header files in your project. Note that some of the headers have been modified in DRGLib to allow Blueprints to access values they otherwise would not be able to. To do this you can just copy over the whole Source/ folder next to content

## Step 3. Exclude DRGLib from cooking
I suggest excluding DRGLib from the cooking in your project. You can do this in Project settings>Packaging>Packaging>Directories to never cook. The reason for this is so that you don't overwrite the DRGLib files with your mod

<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/ProjectSetupGuide/DisableCooking.png?raw=true" title="How to disable cooking for the DRGLib folder">
</p>
