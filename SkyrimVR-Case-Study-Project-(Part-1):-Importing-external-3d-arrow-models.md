### 1. Making the 3d model
Use 3ds max to make the arrow as shown in the figure.<br />
Install the plugin niftools-max in 3ds max, and after installation save the model in nif format.<br />
Use NifSkope to adjust the properties to BSFadeNode, import it into CreationKit and use it as an indicator arrow.
<br />
![image](https://user-images.githubusercontent.com/104492587/181918673-bf9bc1ce-28d2-4b93-b6a5-3676e3445c9a.png)

### 2. Create the arrow object in Creation Kit
First, find ImpStoneBlock01 in the Object Window, right click and select Duplicate to get a new object ImpStoneBlockDUPLICATE002, you can change the ID to the one you want, easy to find it later.<br />
![image](https://user-images.githubusercontent.com/104492587/181918739-f47b98d0-a6c7-47dd-a009-30f22f95bb54.png)

Then select Edit in the Model area, find the previously imported arrow model nif file in the selection box and select it. The result should be shown in the figure below.<br />
![image](https://user-images.githubusercontent.com/104492587/181918761-202326a9-a781-4953-9bc9-33ddd3314e11.png)

### 3. Setting up indicator arrows in the Skyrim world
Locate the previously completed arrow object in the Object Window. Drag it into the Render Window and place it in the appropriate position. It can be copied in the Render Window using the right click Duplicate.<br />

![image](https://user-images.githubusercontent.com/104492587/181918833-6b9c177f-69cf-4bcc-90d7-3ff5feead160.png)

Notable among the arrow object properties is the :<br />
Reference Editor ID, which needs to be changed and sorted in order for easy referencing in subsequent scripts.<br />
All but the first arrow object need to be checked as Initially Disabled.
![image](https://user-images.githubusercontent.com/104492587/181918855-99361aed-f915-44d3-9a2f-b2ad554f3ccb.png)


