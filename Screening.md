# Welcome to the Talos Arctica wiki!
Let's Start by describing how to check grids using EPU

First of all, we should open Galileo machine the session on the LIMS
The connection to Galileo-tres requires VNC using display :1

## 1. Neso, the computer next to the Talos, normally has an open VNC session
![image](https://github.com/fjchichon/TalosArctica/assets/35064128/cc864121-d022-4762-99f0-4320ba601a52)

## 2. Once in Galileo-tres. Look for the explorer and open localhost:8000.

![image](https://github.com/fjchichon/TalosArctica/assets/35064128/504852d4-8ecb-40cc-814b-96499932ef46)

> [!NOTE]  
> If there's no connection to the localhost you should reactivate the server on the terminal. scipion_restart_server

## 3. Log in to the LIMS, Upright corner 
![image](https://github.com/fjchichon/TalosArctica/assets/35064128/8952f913-dfde-4c71-9492-41b67ec79466)

> [!NOTE]  
> If it is the first time in the facility, use `Sing Up` instead. Use always `terminator8` as a password allowing facility staff to get your data out. 

## 4. Once logged in, click on `project` in the upper menu
![image](https://github.com/fjchichon/TalosArctica/assets/35064128/3ce36e32-8b83-4358-a6c8-a0e014a74989)

## 5. A new menu appeared. The first questionnaire to fill 
![image](https://github.com/fjchichon/TalosArctica/assets/35064128/6b7ae6a7-566d-4888-8301-1ab2e3bf7dab)

* **Microscope**: Choose `Talos` 
* **Workflow**: Choose `SPA with quality monitor` 
![image](https://github.com/fjchichon/TalosArctica/assets/35064128/0347326f-60fd-46a2-bdd7-d4792da00a6d)
* **Sample**: Fill this with your data. it will be the only user in a Report
* **Voltage**: Choose `200` 
* **Turn Lenth**: Number of sessions. Normally 1 for screening session
* **Run Scipion in batch mode**: Active will automatically start Scipion project without asking. It is not recommended.
## Click then on `Create Project`

> [!NOTE]  
> In case the user-project-Folder was already created. click on `Skip Project Creation`


## A folder on Athena Server (OffloadData) named __**DATE_USER_ID_ATLAS**__ was created
Should we then go through the Talos and EPU. 
On a classical screening, we will not need to fill up the second questionnaire 

> [!IMPORTANT]  
> Data outside those system will be **NOT INCLUDED** on the **BACKUP** system

# EPU and Ui
On the Talos controls you should have the microscope control on the left screen and EPU on the right
Nevertheless, it is not unusual to find EPU on the left due to remote control.

![image](https://github.com/fjchichon/TalosArctica/assets/35064128/0d39a969-b68c-42fd-8b44-a327cdffddb3)

### 1. **white**: Microscope tools. Should not be touched by the users
### 2. **yellow**: Sofware that **must** be running to use EPU and iU. TIA controls cameras, such as Velox, and FluoScreen
### 3. **red**: iU and mostly EPU will be the software to use

If those are minimized, click on the icon
> [!WARNING]  
> If microED or Tomography software were opened. EPU will not start as they are incompatible. 

For SerialEM
![image](https://github.com/fjchichon/TalosArctica/assets/35064128/aaa03d83-89c8-4f1e-85b3-7579193a7867)

Close it first EPU will start even if the SerialEM is open but will get into conflict. 

## Create ATLAS



![image](https://github.com/fjchichon/TalosArctica/assets/35064128/147dca09-f7c3-43ec-9b7e-35fc897c8cbe)


