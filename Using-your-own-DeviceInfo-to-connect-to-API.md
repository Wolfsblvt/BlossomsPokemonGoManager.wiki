#Introduction
When connecting to the Pokemon Go servers, the PogoBot API uses a default DeviceInfo to make all the requests using your account. So, it's easy for Niantic to know all the players that are using a third-party software to connect to Pokemon Go, what according to ToS is illegal and passive of ban.
What we made now is offer an option to you configure the DeviceInfo of your own cellphone, in order to mask the requests, and reducing even more a chance of a ban.  
**This functionality is available after release version 0.1.3!**

#So how to obtain the DeviceInfo of my phone?
In order to get the proper infos about your phone, you have to use some apps to help do this.
##Android
For Android we gonna need 2 apps: 
* [Build Info](https://play.google.com/store/apps/details?id=omorapps.build_inf)
* [Quick Device Info/IDs](https://play.google.com/store/apps/details?id=com.appzdevelopers.anddevinfo)

You have to note down the following info in Build Info:  

- BOARD (android.board)
- BOOTLOADER (android.bootloader)
- BRAND (device.brand)
- FINGERPRINT (firmware.fingerprint)
- HARDWARE (hardware.model)
- MANUFACTURER (hardware.manufacturer)
- MODEL (device.model)
- PRODUCT (device.modelIdentifier)
- TAGS (firmware.tags)
- TYPE (firmware.type)
- DEVICE (device.brand)  
![Build Info Example](https://lh3.googleusercontent.com/01CUTvJUVfoW1yz3nqWjoImxaZONl6KPLI_mjd877bDIlo-jTRs69gnnfgkI_S7Ahz8=h900-rw)

And in the second app:  
- Android ID (device.id)  
![Android ID](https://lh6.ggpht.com/0gvmUFEJdgK0UVTGsJzWf6JFgv4Jb-o1TplLxz3SoTRLd1ODDbqlWCIav3tn26Oekw=h310-rw)

##iOS
For iOS you can get this info in Settings -> General -> About/Info

#Configure
After you have all the information in hands, go to file "config.json" e fill them in the deviceInfo group (the tags are inside parenthesis above) and then make sure that deviceInfo.useCustom is set to **"true"**.