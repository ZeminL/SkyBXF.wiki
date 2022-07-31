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

### 4. Set the trigger device
The trigger device used in this article is defaultActivateSelfTRIG, the translucent red box shown in the figure below, add the way you want to add the Trigger for the object, select the navigation bar at the top
![image](https://user-images.githubusercontent.com/104492587/181918911-5604375b-0ac3-4f9b-8ad0-01a4b11289d1.png). The navigation bar is shown in the figure.<br />
![image](https://user-images.githubusercontent.com/104492587/181918904-c0868b41-98d8-49f0-b91b-bef0e4dee59a.png)<br />
Select defaultActivateSelfTRIG in the selection form that appears afterwards, which can be filtered using the filter, as shown in the figure below.<br />
![image](https://user-images.githubusercontent.com/104492587/181918937-39da42e9-e83f-4533-b917-f593fca65c34.png)<br />
Attach triggers to each arrow as described above and resize them.
The completed trigger is built as shown in the figure below.
![image](https://user-images.githubusercontent.com/104492587/181918950-2bc8b896-3992-4ab7-8370-2c1d291adc3b.png)

### 5. Adding scripts
Open any of the defaultActivateSelfTRIG and look at the Scripts section.<br />
![image](https://user-images.githubusercontent.com/104492587/181919022-65ca4a89-d721-4c42-a705-32ccca10b799.png)

Click Add and all available scripts will be displayed.<br />

![image](https://user-images.githubusercontent.com/104492587/181919034-09c4b2c2-117c-412a-a70d-8c646fef63f3.png)

Select New Script to create a new script.<br />

![image](https://user-images.githubusercontent.com/104492587/181919055-bda613ae-d1f0-4692-8995-e2d7c2f4269a.png)

Change the name, the rest is default. Click OK and the script is added to the trigger. As shown in the image below.<br />

![image](https://user-images.githubusercontent.com/104492587/181919069-254ab757-c4fa-4ee9-8085-0ff862e686ed.png)

Right-click on the script name and select "edit sourse" to open the script editor. As shown in the image below.<br />

![image](https://user-images.githubusercontent.com/104492587/181919104-4314b04c-aaac-405d-bda9-3862e1f4c131.png)

The scripting language used by Creation Kit is Papyrus, and its detailed API can be found at the following link:
[Papyrus](https://www.creationkit.com/index.php?title=Category:Papyrus)


