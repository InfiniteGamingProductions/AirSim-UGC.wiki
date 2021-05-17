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

## Create The Drone Blueprint And Add Components
1. Create a new blueprint with a parent class of FlyingPawn. Name it BP_YourDroneName.
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/13.png)
2. Select BodyMesh and set the static mesh to be your drones body mesh.
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/14.png)
2. Add Static Mesh Components for each of the Props as children of the BodyMesh
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/15.png)
3. For each of the Prop Components set the parent socket to match the socket you setup when importing the 3d model. And set the Mesh for the prop.
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/16.png)
4. Next add a Rotating Movement component for each of the props
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/17.png)
5. For each of the Rotating Movement Components change the settings to match below image.
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/18.png)
6. Next Add a Replacement Actor Component and set the settings to match below image.
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/19.png)
7. Next Add ChildActorComponents for each of the cameras you want to support. Set the socket as necessary for the camera and Set The Child Actor Class to be BP_PIPCamera
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/22.png)
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/23.png)

## Setup The Event Graph
Next we need to bind the rotating movement components to the prop meshes and add them to a list that FlyingPawn uses to set the prop speeds. To Do this we need to use blueprints. 
 - Start By making 3 functions called AddProps, AddRotatingMovements, and AddCameras
 - The AddProps Function should look like this. Keep in mind you should add them in Counter Clockwise Direction starting from Back Left.
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/20.png)
 - The Add Rotating Movements Function Should look like below. The order you add the rotating movements should match how you added Props.
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/21.png)
 - For the Add Cameras Function it should look like this. See BP_FlyingPawn::AddCameras for implementation of multiple cameras
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/24.png)
 - Finally on your Event Graph Begin Play Call the functions we just made.
![](https://github.com/InfiniteGamingProductions/AirSim-UGC/blob/main/Docs/Images/25.png)

## Exporting the drone mod
See [Exporting A UGC Mod](https://github.com/InfiniteGamingProductions/AirSim-UGC/wiki/Exporting-a-UGC-Mod)
