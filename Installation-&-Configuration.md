# Dedicated Server:

 ### 1. **Subscribe** & **Download** the latest version of the mod from [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=1828439124) and the **required dependency** mod [CF](https://steamcommunity.com/workshop/filedetails/?id=1559212036)
 ### 2. Launch your Steam client, navigate to DayZ in your Games Library and **launch** it (opens DayZ Launcher).
### 3. Navigate to the **MODS** tab within the **Official DayZ Launcher**
### 4. Using the search bar on the top right, search **VPPAdminTools**
   ![image](https://user-images.githubusercontent.com/38754008/199930908-a930e0f0-1832-4813-8c2f-6f113d56b350.png) **Troubleshooting:** if the mod doesn't show up, make sure Steam downloaded it, check your download queue and verify that there isn't something blocking the download queue. If the mod has one of these icons ![Files are corrupted](https://user-images.githubusercontent.com/38754008/199930908-a930e0f0-1832-4813-8c2f-6f113d56b350.png) , ![Downloading in progress](https://user-images.githubusercontent.com/38754008/199931995-f3bdae6d-8b17-4a48-8be3-48e930d9acd0.png) ,  you can click on **Repair** to fix the install.

### 6. Click the mod to expand and navigate to the **`■ ■ ■`** icon, then **"Open folder in Windows Explorer"**
![image](https://user-images.githubusercontent.com/38754008/199925746-274c786f-3548-471e-83ac-fe3cfcbfe6b9.png)
### 7. Copy "@VPPAdminTools" & "@CF" the the root directory of your DayZ Server
### 8. Navigate into `@VPPAdminTools` ►`Keys` ► Copy all the contents of the folder and paste it into your DayZ Server's `Keys` folder. Located in the root directory of DayZ Server. Repeat this step for `@CF` dependency mod.

### 9. Adding the mod to the startup parameters for the server. Using a batchfile or any other way that you launch your DayZ Server exe, you must append the following as Startup-Parameters:

    "-mod=@CF;@VPPAdminTools" -profiles=NameOfFolder
    
 ►DON'T include an extra `;` at the end of the mods line.
 
 ►Make sure you **don't remove** the `""` it is required when having mods that contain spaces in their name.
 
►You can _skip_ adding -profiles= **if you already have** a profiles folder / directory.

►You can rename **NameOfFolder** to anything you want, this will be the directory where all of your server **logs, mod configurations & other**


### 10. (Required) Start the DayZ Server using chosen method of startup (batchfile, custom script, software etc) making sure it includes the `Startup Parameters` in the above step! If everything was done correctly, the server will fully boot up with no errors visible on screen.
![Server booting](https://user-images.githubusercontent.com/38754008/199939984-644c3ec0-ded4-4728-92db-99de9d74708a.gif)

![image](https://user-images.githubusercontent.com/38754008/199930908-a930e0f0-1832-4813-8c2f-6f113d56b350.png) **Troubleshooting:** if the server fails to startup, and you are presented with a **Virtual Machine Error** make sure you verify the installation of the DayZ Server & that the files are not corrupted. Update the mods that you have installed & added to the **Startup Parameters**. Verify that the mods are compatible **AND** have their **dependencies installed**. Make sure you are running the latest DayZ Patch.

### 11. After starting the DayZ Server, navigate to the `profiles` folder that you named in the parameters. There will be a folder named `VPPAdminTools` this is where ALL the configurations of the mod exist & they are auto-generated upon initial server startup.
`DayZServer\<PROFILES>\VPPAdminTools\<Configuration Files & Directories>`

![image](https://user-images.githubusercontent.com/38754008/199930908-a930e0f0-1832-4813-8c2f-6f113d56b350.png) **Troubleshooting:** Unable to find any auto generated config files in the `profiles` folder?

►**Verify** the mod name is appended correctly into the `-mod=` parameter line. 

►**Verify** the content of the mod isn't corrupted.

►**Verify** you are at the correct directory of `profiles` that the name matches what you setup in the 
startup parameter `-profiles=NameOfTheDirectory`

# Configuration 