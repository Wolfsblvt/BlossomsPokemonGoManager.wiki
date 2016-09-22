#Introduction
When connecting to Pokemon Go servers, the PogoBot API uses a default DeviceInfo to make all the requests using your account. So, it's easy for Niantic to know all the players that are using a third-party software to connect to Pokemon Go, whats according to ToS is illegal and passive of ban.
What we made now is offer an option to you configure the DeviceInfo of your own cellphone, in order to mask the requests, and reduces even more a chance of ban.

#So how to obtain the DeviceInfo of my phone?
In order to get the proper infos of your phone, you should use some apps to help this.
##Android
For Android we gonna need 2 apps: 
+[Build Info](https://play.google.com/store/apps/details?id=omorapps.build_info)
+[Quick Device Info/IDs](https://play.google.com/store/apps/details?id=com.appzdevelopers.anddevinfof)
You have to note down the following info in Build Info:
![Build Info Example](https://lh3.googleusercontent.com/01CUTvJUVfoW1yz3nqWjoImxaZONl6KPLI_mjd877bDIlo-jTRs69gnnfgkI_S7Ahz8=h900-rw)
-BOARD (android.board)
-BOOTLOADER (android.bootloader)
-BRAND (device.brand)
-FINGERPRINT (firmware.fingerprint)
-HARDWARE (hardware.model)
-MANUFACTURER (hardware.manufacturer)
-MODEL (device.model)
-PRODUCT (device.modelIdentifier)
-TAGS (firmware.tags)
-TYPE (firmware.type)
-DEVICE (device.brand)
And in the second app:
![Android ID](https://lh6.ggpht.com/0gvmUFEJdgK0UVTGsJzWf6JFgv4Jb-o1TplLxz3SoTRLd1ODDbqlWCIav3tn26Oekw=h310-rw)
-Android ID (device.id)

##iOS
FOr iOS we gonna 