
## Step 1: Add DRGLib to your project
Obviously the first step is to have DRGLib included in your mod project. [This guide](https://github.com/SamsDRGMods/DRGLib/wiki/Tutorial:-Using-DRGLib-in-your-mod) can walk you through that process

## Step 2: Create your settings page widget
Inside your mods folder in content, make a blueprint inheriting from "LIB_W_SettingsPageBase"  
Detailed steps:  
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/AddASettingsMenuGuide/makeWidget.png?raw=true">
</p>

1. Open your mod's folder inside content (In this case my mod is named "AddASettingsPage")
1. Right click in the content browser
1. Click on "User Widget"
Once you've followed these steps you should have your own widget blueprint. You can rename this blueprint as you see fit

## Step 3: Implement the LIB_I_SettingsPage
Inside "class defaults" for your settings widget, Implement the LIB_I_SettingsPage  
Detailed steps:  
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/AddASettingsMenuGuide/UseInterface.png?raw=true">
</p>  

1. Open up your widget, then switch to the "graph" view
1. Open up the class defaults
1. Inside class defaults click on "Add" under implemented interfaces 
1. Locate "LIB_I_SettingsPage" and click it

### Step 4: Adding your window to the shared settings page
Inside the logic for your mod (In this case I'm putting it straight inside "InitSpacerig" Create an instance of your widget then call the DRGLib function "AddSettingsPage" to add the settings page.  
- note: this function should only be called successfully *once*. If called additional times undesired behavior will result. It is fine to call again if it fails
- note: it is recommended to add logic to handle when adding the settings page fails. Usually this will not happen unless your mod loads significantly faster than DRGLib for some reason  

Example:  
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/AddASettingsMenuGuide/AddPageExample.png?raw=true">
</p>  

## Step 5: Set up the functions from the interface

Now you can use the various interface functions however you see fit for your page!
Example:  
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/AddASettingsMenuGuide/UseFunction.png?raw=true">
</p>  


## Results:
If all goes well your settings page should show up in the when testing your mod  
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/AddASettingsMenuGuide/Results.png?raw=true">
</p> 

As you can see, I may have made the button a *little* too large

## Conclusion:
I hope this guide was useful! The source code I used to make example images is available in the [TutorialSources](https://github.com/SamsDRGMods/TutorialSources) repo. 

If you need more info on use of specific settings page functions, check out the "AddASettingsPage" project inside tutorial sources