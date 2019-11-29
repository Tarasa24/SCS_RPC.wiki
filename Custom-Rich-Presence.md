<center>
<img align="left" src="https://cdn.discordapp.com/app-assets/529016610137309184/529052463643230211.png">
<h1>SCS Discord Rich Presence</h1>
Unofficial Open-source Discord Rich Presence for ETS2 and ATS
</center>
</br>

---

## Table of contents

- [Step one](#Discord-developer-application) - Discord developer application
  - [Creating the application](#Creating-the-application)
  - [Modifying images](#Modifying-images)
  - [Adding new truck logos](#Adding-new-truck-logos)
  - [Getting the client id](#Getting-the-client-id)
- [Step two](#Discord-developer-application) - config.conf


# Discord developer application

### Creating the application

Begin by heading to [Discord developer dashboard](https://discordapp.com/developers/applications/) and begin by creating a **New Application** using the button in the top right corner. Give it a fancy name and press **Create**. Please note that the name you have chosen, will be displayed at the top most row at all times.

### Modifying images
Navigate yourself to the the **Rich Presence** folder and the **Art assets** subfolder. The menu is located at the left hand side of your screen. There you can click **Add image(s)** and start adding. Pay close attention to the titles, since the process of displaying images in the Rich Presence depends entirely on their names. Enclosed table of icones used for the ETS2 RPC should help you.

| Title | Preview | Title | Preview | Title | Preview |
|:-----:|-------------------------------------------------------------------------------------------|:-------------:|---------------------------------------------------------------------------------------------------|---------|---------------------------------------------------------------------------------------------|
| daf | ![daf](https://cdn.discordapp.com/app-assets/529016610137309184/529280623999713291.png) | mercedes-benz | ![mercedes-benz](https://cdn.discordapp.com/app-assets/529016610137309184/646820650689888256.png) | volvo | ![volvo](https://cdn.discordapp.com/app-assets/529016610137309184/529340646339903490.png) |
| iveco | ![iveco](https://cdn.discordapp.com/app-assets/529016610137309184/529286008663965707.png) | renault | ![renault](https://cdn.discordapp.com/app-assets/529016610137309184/529340427896094761.png) | unknown | ![unknown](https://cdn.discordapp.com/app-assets/529016610137309184/529341215779454986.png) |
| man | ![man](https://cdn.discordapp.com/app-assets/529016610137309184/529340038589448200.png) | scania | ![scania](https://cdn.discordapp.com/app-assets/529016610137309184/529054145357938719.png) | cover | ![cover](https://cdn.discordapp.com/app-assets/529016610137309184/650002766181433386.png) |

**All of the above mentioned images have to be present** in the application to retain full functionality. However feel free to adjust them to your liking.

### Adding new truck logos
Same principle as in [Modifying images](#Modifying-images) applies. The title is vital. Therefore if you want to add a manufacturer's logo that is not yet present in the table, you will have to know under which name does your game identify the (presumably modded) truck. For that matter run your game and hop into the truck you want to add and launch `status.exe` located in the root installation directory. The value you are looking for is **Truck manufacturer**. That value HAS to be the title of your logo.

### Getting the client id
After you finish uploading all of your desired images, head to the **General Information** tab. And there copy your **CLIENT ID**, this is how is your custom rich presence identified and you will need declare that in `config.json` file.

___

# config.json

`config.json` Is a configuration file located in the root directory of your installation. Example of which is shown below and it should serve as a guide for how to fill in all your values.

```json
{
  "ETS2": {
    "custom-trucks": ["kamaz", "ford"],
    "custom-client-id": "889115951292754972"
  },
  "ATS": {
    "custom-trucks": ["mack"],
    "custom-client-id": "304804194592531211"
  }
}
```
