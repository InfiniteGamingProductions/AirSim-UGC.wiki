# Prerequisites
* [A Setup Development Environment](https://github.com/InfiniteGamingProductions/AirSim-UGC/wiki/Setup-Your-Development-Environment)
* 3D Model for your new drone. Note: the props should be separate objects

# Create The Drone Mod

## Make the UGC Mod
1. From within UE4 click the Create UGC button
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/05.png)
2. Enter your mod name and metadata for the mod then click create mod
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/06.png)
3. You should now see your mod content folder in the Content Browser
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/07.png)
4. Add a Models And Blueprints folder within the mod content folder
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/08.png)

## Import and Setup the Drone 3D Model
1. In the Models folder import the 3d model you have for your drone. See [Importing Content Docs](https://docs.unrealengine.com/en-US/WorkingWithContent/Importing/HowTo/ContentBrowserImport/index.html). Ensure that the model is was imported with the correct scale.
2. Once Your Drone Model is imported we need to setup some sockets to determine where props and cameras should spawn. Open the imported Static mesh for your drone body and add the PropFR, PropFL, PropBR and PropBL Sockets for the locations of the props. You can also add more sockets for cameras as needed.
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/09.png)
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/10.png)
3. While you are here check that your models simple collision is setup properly. Also, Under the Collision Settings set Collision Preset to BlockAll.
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/11.png)
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/12.png)

## Create The Drone Blueprint
