# Prerequisites
* [A Setup Development Environment](https://github.com/InfiniteGamingProductions/AirSim-UGC/wiki/Setup-Your-Development-Environment)

# Create A New Environment

## Make the UGC Mod
1. From within UE4 click the Create UGC button
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/05.png)
2. Enter your mod name and metadata for the mod then click create mod
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/31.png)
3. You should now see your mod content folder in the Content Browser

## Setup the Level
1. Create a new level and save it in the UGC package you just created. You can select TimeOfDay or Default if you are creating an environment from the templates.
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/32.png)
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/33.png)
2. Set the Game Mode Override to AirSimGameMode in world settings
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/34.png)
3. Add any assets you want to be in the level. Be sure to save them in the UGC Package you created so they get exported later.
4. If you are using the newer SkyAtmosphere for Lighting you need to set it up to work with Exponential Height Fog. Follow the docs [here](https://docs.unrealengine.com/en-US/BuildingWorlds/FogEffects/SkyAtmosphere/index.html#exponentialheightfog) to see how to do that.

## Export the UGC Package
- See [Exporting A UGC Mod](https://github.com/InfiniteGamingProductions/AirSim-UGC/wiki/Exporting-a-UGC-Mod)