### 1. Load SkyBXF
Use Mod Organizer 2 software (open-source Mod management software for SkyrimVR) to load SkyBXF. After opening the MO, set the path to the SkyrimVR home directory, and then you can see it as shown in the figure, check SkyBXF.esp, UIExtension.esp and SkyUI_VR.esp, and click the RUN button Select "SKSE" from the list on the left and click the RUN button to start SkyrimVR.<br />
![image](https://user-images.githubusercontent.com/104492587/166401783-7a1b4d3e-13fa-4260-8238-152b912f45de.png)
### 2. Questionnaire settings
First, place the JSON file of the questionnaire in SkyBXF's work directory (usually UserDir\Documents\My Games\Skyrim VR\JCUser).<br />
Then open the SkyrimVR setting page, select SYSTEM page, enter mod configuration, and select SkyBXF. You can enter the setting page of the SkyBXF plug-in, as shown in the figure.<br />
![image](https://user-images.githubusercontent.com/104492587/166401830-fcdc42f1-8b10-496d-bb42-128c9307465f.png)<br />
SkyBXF settings are divided into the Questionnaire page and Setting page, as shown in the figure.<br />
![image](https://user-images.githubusercontent.com/104492587/166401837-95049ede-ecf8-49a0-a622-525308e92677.png)<br />
Confirm the questionnaire information on the Questionaire page first. After confirmation, choose whether to conduct pre-trial and post-trial questionnaire evaluation.<br />
### 3. Experimental setup
Each Trial in SkyBXF starts from the starting point set by the user until the participant controls the game character to walk to the set end position. The user can manipulate the game character to the selected position, then open the SkyBXF setting interface and click the Set Start Position button in the Setting Page. After the setting is successful, the word Done will appear behind the button. Furthermore, the end point set is the same as above.<br />
After setting the start point and end point, you should enter the number of Sessions, Blocks, and Trials for this experiment and then set the rest time between trials.<br />
Finally, enter the subject's demographic information, namely ID, Age, Gender, and Handness.<br />
After everything is set, click the Start button to start the experiment.<br />
![image](https://user-images.githubusercontent.com/104492587/166401938-0b3617ea-917c-496d-b33f-1f59797910bf.png)
### 4. Export data
After the participants complete each trial of the experiment, the data will be automatically exported to the mod's working directory (usually UserDir\Documents\My Games\Skyrim VR\JCUser). The saved data includes information about this experiment, demographic information of the subjects, and the questionnaire evaluation results. The naming format of the questionnaire evaluation result file is result_id_session_block_trial.json, and the experiment information and demographic information of the participants will be saved to ParticipantInfo.json.<br />
The typical structure of the experimental result data folder of each participant and the typical JSON file structure of the questionnaire evaluation results are shown in the figure below.<br />
![image](https://user-images.githubusercontent.com/104492587/166401963-ae49051f-69ce-4350-a360-451a724ccab4.png)
![image](https://user-images.githubusercontent.com/104492587/166401971-12840c24-f39b-4d77-b1c9-3a8c589edec1.png)<br />
Using SkyBXF's DataMerge software, each block's data can be automatically merged and exported into a CSV file. The converted CSV file is shown in the figure.<br />
![image](https://user-images.githubusercontent.com/104492587/166401980-723da589-c4bb-42d1-86df-fa261511a339.png)




