box       | kernel | openbh 4.3 | openbh 4.4 | blackhole 3.0.9.x  |
----------|--------|------------|------------|--------------------|
bm750     |3.9.6   |
vusolo    |3.9.6   |
vuuno     |3.9.6   |X(vendor)   |X(vendor)   |X(media-tree)       |
vuultimo  |3.9.6   |
vusolo2   |3.13.5  |
vuduo2    |3.13.5  |X(vendor)   |X(vendor)   |X(media-tree)       |
vusolose  |3.13.5  |
vuzero    |3.13.5  |X(vendor)   |X(vendor)   |
vusolo4k  |3.14.28 |X(vendor)   |
vuuno4k   |3.14.28 |            |            |X(kernel-media-tree)|
vuultimo4k|3.14.28 |X(vendor)   |X(vendor)   |                    |
vuuno4kse |4.1.20  |            |should work |X(kernel)           |
vuzero4k  |4.1.20  |X(kernel)   |X(kernel)   |should work         |
vuduo4k   |4.1.45  |X(kernel)   |X(kernel)   |in omb fails        |


vuuno:
=====
```
# opkg list_installed | grep dvb-sky
dvb-sky-module-dvb-usb-dvbsky - 141106-r0
dvb-sky-module-dvb-usb-v2 - 141106-r0
dvb-sky-module-dvbsky-m88ds3103 - 141106-r0
dvb-sky-module-dvbsky-m88rs6000 - 141106-r0
dvb-sky-module-sit2fe - 141106-r0
```

vuduo2:
=====
```
# opkg list_installed | grep dvb-sky
dvb-sky-module-dvb-usb-dvbsky - 141106-r0
dvb-sky-module-dvb-usb-v2 - 141106-r0
dvb-sky-module-dvbsky-m88ds3103 - 141106-r0
dvb-sky-module-dvbsky-m88rs6000 - 141106-r0
dvb-sky-module-sit2fe - 141106-r0
```

vuzero:
=====
```
# opkg list_installed | grep dvb-sky
dvb-sky-module-dvb-usb-dvbsky - 141106-r0 
dvb-sky-module-dvb-usb-v2 - 141106-r0 
dvb-sky-module-dvbsky-m88ds3103 - 141106-r0 
dvb-sky-module-dvbsky-m88rs6000 - 141106-r0 
dvb-sky-module-sit2fe - 141106-r0 
```


vuzero4k
=======
```
# opkg list_installed | grep dvbsky
Configuring kernel-module-dvb-usb-v2-4.1.20-1.9.
Configuring firmware-dvb-usb-s660.
Configuring kernel-module-si2168-4.1.20-1.9.
Configuring firmware-dvb-fe-ds3xxx.
Configuring firmware-dvb-fe-ds3000.
Configuring kernel-module-dvb-usb-dvbsky-4.1.20-1.9.
Configuring kernel-module-si2157-4.1.20-1.9.
Configuring kernel-module-m88ds3103-4.1.20-1.9.
Configuring firmware-dvb-fe-si2168.
Configuring kernel-module-ts2020-4.1.20-1.9.
Configuring enigma2-plugin-drivers-dvb-usb-dvbsky-classic.
```


vuduo4k
=======
```
# opkg list_installed | grep dvbsky
Configuring kernel-module-dvb-usb-v2-4.1.20-1.9.
Configuring firmware-dvb-usb-s660.
Configuring kernel-module-si2168-4.1.20-1.9.
Configuring firmware-dvb-fe-ds3xxx.
Configuring firmware-dvb-fe-ds3000.
Configuring kernel-module-dvb-usb-dvbsky-4.1.20-1.9.
Configuring kernel-module-si2157-4.1.20-1.9.
Configuring kernel-module-m88ds3103-4.1.20-1.9.
Configuring firmware-dvb-fe-si2168.
Configuring kernel-module-ts2020-4.1.20-1.9.
Configuring enigma2-plugin-drivers-dvb-usb-dvbsky-classic.
```
windows driver
http://www.dvbsky.net/download/win10drv_180820.zip (Confirmed)



