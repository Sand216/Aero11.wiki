> [!CAUTION]
> **If you see a 🚨 emoji before a step:** \
> If you restart your computer before completing this step, your Windows install will break or require additional restoration steps. **DO NOT** restart, shut down, or sleep your computer during these steps.

> [!NOTE]
> You choose to follow this guide at your own risk. I will not take responsibility if you break your Windows install by misinterpreting these instructions. If you think there is a fault in this guide, open an issue in this repository.
>
> This guide provides files in the en-US language.

# Prerequisites

* Windows 10, version 21H2 or later.
* Computer administrator access.
* Make a restore point, in case something goes wrong.
* Create a backup folder to save the stock system files you will replace.
* Create a temporary folder that will be used throughout this guide.

# Tools used

<img width="16" height="16" alt="explorer7" src="https://github.com/user-attachments/assets/aac202a9-b106-414d-b735-ef98e38cdd96" /> [explorer7](https://github.com/world-windows-federation/explorer7) \
[OpenGlass](https://github.com/ALTaleX531/OpenGlass) \
<img width="16" height="16" alt="ntmu" src="https://github.com/user-attachments/assets/b40a6043-a594-4f5d-b3c2-58e8db48b084" /> [NTMU](https://get-ntmu.github.io/) \
[UltraUXThemePatcher](https://mhoefs.eu/software_uxtheme.php) \
<img width="16" height="16" alt="windhawk" src="https://github.com/user-attachments/assets/8abb1973-9d69-43b6-8c82-3e155c7158d4" /> [Windhawk](https://windhawk.net/) \
Windows 7 ISO

# 1 - Themes & msstyles

_Themed element resources in Windows are stored in PE files called msstyles. Microsoft locks out modified msstyles by default, so you need to patch out these locks._

1. Install UltraUXThemePatcher and restart your computer.
2. Download and extract the latest release of Aero11 from this repository.
    * Navigate to `.\Aero11\Seven` and rename `aero11_seven.msstyles` to `aero.msstyles`
    * Copy `aero.msstyles` and the `Shell` folder to a temporary folder.
    * Open your Windows 7 ISO with 7-Zip and navigate to the following directories: \
         <img width="465" height="193" alt="image" src="https://github.com/user-attachments/assets/af69c156-b630-4299-9c89-a5053fc554ef" />
         <img width="543" height="171" alt="image" src="https://github.com/user-attachments/assets/d75c0a47-3f13-4beb-a914-36bd530a13da" />
    * Copy the listed `.theme` files to a temporary folder.
3. In File Explorer, navigate to `C:\Windows\Resources`
    * Take ownership of the `Themes` and `Ease of Access Themes` folders.
    * 🚨 Move the `Themes` and `Ease of Access Themes` folders to your backup folder.


         <img width="419" height="94" alt="image" src="https://github.com/user-attachments/assets/019d4b4a-928d-4175-83e0-40628d28c097" />


