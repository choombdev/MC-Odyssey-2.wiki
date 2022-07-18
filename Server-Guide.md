# Creating your own server

## Bisecthosting Method

The easiest method to create a server is through the Bisecthosting support, as they offer full modpack installation. 
If you don't already own a server with them, use code Odyssey for 25% off. 

## Manual Method

### Installation Process
1. Head to your Odyssey installation on the CurseForge launcher and check what Forge Version it's currently running before heading to the official forge server and downloading an installer for the same version 
https://files.minecraftforge.net/net/minecraftforge/forge/index_1.16.5.html

2. Create a folder anywhere, perhaps your desktop, and run the jar you just downloaded. 

3. Click Install Server then select the folder you just created, hit okay and wait.

4. After it's done, hit your start button and type in run.
5. Write in 'notepad' in the run window and hit enter. 
6. Paste the following into your notepad:
`java -Xmx6144M -Xms6144M -jar server.jar nogui`
`PAUSE`
Make sure to rename the server.jar to forge-version.jar (Example: forge-1.16.5-36.2.35.jar)
7. Click on file, save as and save it as launch.bat in the Server Folder we created. 
8. Launch the bat file. 
[Note that if it gives you a Java error, perhaps because you're using Java 17, you'll have to replace the first 'java' with directory to your javaw.exe  from where you installed Java, it is recommended to use Java 1.8.0-311 so an example would be: 
"C:\Program Files\Java\jdk8-311\bin\javaw.exe"]
Finished one would most likely be:
`"C:\Program Files\Java\jdk8-311\bin\javaw.exe" -Xmx6144M -Xms6144M -jar forge-1.16.5-36.2.35.jar   `

9. Once it's done,  Open the CurseForge launcher and head to the Odyssey installation, hit the three dots and click "Open Folder"

10. Copy the following files from the Client-side installation (The one you just opened!) to the Server folder (The one we created earlier!): 
[config, defaultconfigs, kubejs, mods, multiblocked, worldshape] 

11. Delete the client-side mods (Listed below) from the server folder. 

12. Open the eula.txt and accept the minecraft EULA. 

13. Launch the server once more (But remember to set the server's properties, more on this below, don't skip it!) 

### Client-side Mods
`Ding, Extreme Sound Muffler, Better Biome Blend, Better Advancements, ClientTweaks, Configured, CTM, Controlling, CraftPresence, FPSReducer, GameMenuRemoveGFARB, GameMenuModOption, Legendary Tooltips, LoadMyResources, LightOverlay, DrippyLoadingScreen,  Rubidium, Overloaded Armor Bar, OAuth, SeamlessLoadingScreen, SoundDeviceOptions, My Server Is Compatible, Toast Control, TipTheScales, EquipmentCompare, Mod Name Tooltip, Entity Culling, FancyMenu`


### Server.properties


You should set the server.properties as you see fit but some parts of them should be set to specific values, these parts being the following:
- `max-tick-time=60000` should be changed to `max-tick-time=-1`
- `level-type=minecraft\:normal` should be changed to `level-type=terraforged`

The rest can be changed as you see fit (Details for them below from the Minecraft Fandom Wiki), just remember to only do it when the server's *completely* shut down to avoid any issues.
https://minecraft.fandom.com/wiki/Server.properties

# Maintaining your own server
