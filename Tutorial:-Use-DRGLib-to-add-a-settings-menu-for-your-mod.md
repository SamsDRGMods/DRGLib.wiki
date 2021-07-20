# This guide is deprecated! Instead of inheriting from settingsPageBase your page should implement the LIB_I_SettingsPage. I'm working on a guide, bear with me

### Step 1: Add DRGLib to your project
Obviously the first step is to have DRGLib included in your mod project. [This guide](https://github.com/SamsDRGMods/DRGLib/wiki/Tutorial:-Using-DRGLib-in-your-mod) can walk you through that process

### Step 2: Create your settings page widget
Inside your mods folder in content, make a blueprint inheriting from "LIB_W_SettingsPageBase"  
Detailed steps:  
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/AddASettingsMenuGuide/makeWidget.png?raw=true">
</p>

1. Open your mod's folder inside content (In this case my mod is named "AddASettingsPage")
1. Right click in the content browser
1. Click on "Blueprint class"
1. Inside the "all classes" dropdown search for "LIB_W_SettingsPageBase"
1. Click on "LIB_W_SettingsPageBase"  
Once you've followed these steps you should have your own widget blueprint. You can rename this blueprint as you see fit

### Step 3: Change your settings page name
Inside "class defaults>DRGLib" for your settings widget, change the "page name" variable to fit your mod  
Detailed steps:  
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/AddASettingsMenuGuide/SetPageName.png?raw=true">
</p>  

1. Open up your widget, then switch to the "graph" view
1. Open up the class defaults
1. Inside class defaults change "page name" to something appropriate for your mod

### Step 4: Adding your window to the shared settings page
Create an instance of your widget then call the DRGLib function "AddSettingsPage" inside your mod logic to add the settings page.  
- note: this function should only be called successfully *once*. If called additional times undesired behavior will result. It is fine to call again if it fails
- note: it is recommended to add logic to handle when adding the settings page fails. Usually this will not happen unless your mod loads significantly faster than DRGLib for some reason  

Example:  
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/AddASettingsMenuGuide/AddPageExample.png?raw=true">
</p>  

### Step 5: Hook up event dispatchers
The Settings page base has 2 event dispatchers to help you out, one for when the page is opened, and another for when the page is closed. Feel free to use these however you like!

Example:  
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/AddASettingsMenuGuide/BindPageEventsExample.png?raw=true">
</p>  

### Results:
If all goes well your settings page should show up in the when testing your mod  
<p align="center">
<img src="https://github.com/SamsDRGMods/WikiMedia/blob/main/DRGLib/AddASettingsMenuGuide/Results.png?raw=true">
</p> 

### Conclusion:
I hope this guide was useful! The source code I used to make example images is available in the [TutorialSources](https://github.com/SamsDRGMods/TutorialSources) repo