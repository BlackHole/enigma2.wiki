### DVB-USB ADAPTERS

openbh doesn't come with pre-installed driver for dvb-usb tuner.
Here is a list of known-to-work device with the onboard chipset and the correct plugin you could install by telnet/ssh into the box or by software mangement.
If you have enough spare flash and you have a not-listed device, feel free to install all the plugin.
Sometime these driver supports multiple device or you device could be a clone of another one.

Legend  

| Symbol | Value         |
| ------ | ------------- |
|        | untestet      |
|    -   | not available |
|    S   | scan          |
|    *   | scan+video    |

| Tuner Device | duo | solo | uno | ultimo | zero | solo2 | duo2 | solose | solo4k | uno4k | ultimo4k | zero4k | uno4kse | duo4k |
|--------------|-----|------|-----|--------|------|-------|------|--------|--------|-------|----------|--------|---------|-----|
|[Avermedia A850 - af9015](#af9015)
|[Avermedia A867 - af9035](#af9035)  
|[Hauppauge WinTV-MiniStick - siano](#siano)  
|[Hauppauge WinTV-Nova-T - dib0700](#dib0700)  
|[Hauppauge WinTV-Nova-TD - dib0700](#dib0700)  
|[Sky digital key (led blue) - af9035](#af9035)  
|[Sky digital key (led green) - as102](#as102)  
|[VU+ USB TUNER Turbo - turbo](#turbo)  
|[EVOLVEO XtraTV - af9035](#af9035)|-|-|-|-|-|-|-|-|-|-|-||||
|[Hama Hybrid DVB-T - dib0700](#dib0700)|-|-|-|-|-|-|-|-|-|-|-||||  
|[Hauppauge WinTV-soloHD - em28xx](#em28xx)|-|-|-|-|-|-|-|-|-|-|-||||
|[Mygica/Geniatech S2870 - dib0700](#dib0700)|-|-|-|-|-|-|-|-|-|-|-||||
|[Terratec H7 Revision 4 - dvbsky-classic](#dvbsky-classic)|-|-|-|-|-|-|-|-|-|-|-||||
|[TerraTec T1 - af9035](#af9035)|-|-|-|-|-|-|-|-|-|-|-||||
|[Xbox One Digital TV - dib0700](#dib0700)|-|-|-|-|-|-|-|-|-|-|-||S||
|--------------|-----|------|-----|--------|------|-------|------|--------|--------|-------|----------|--------|---------|-----|
| Tuner Device | duo | solo | uno | ultimo | zero | solo2 | duo2 | solose | solo4k | uno4k | ultimo4k | zero4k | uno4kse | duo4k |

# geniatech-t230
```shell
opkg update
opkg install enigma2-plugin-drivers-ct2-dvb-usb-geniatech-t230
```
# pctv292e
```shell
opkg update
opkg install enigma2-plugin-drivers-ct2-dvb-usb-pctv292e
```
# t330
```shell
opkg update
opkg install enigma2-plugin-drivers-ct2-dvb-usb-t330
```
# af9015
```shell
opkg update
opkg install enigma2-plugin-drivers-dvb-usb-af9015
```
# af9035
```shell
opkg update
opkg install enigma2-plugin-drivers-dvb-usb-af9035
```
# as102
```shell
opkg update
opkg install enigma2-plugin-drivers-dvb-usb-as102
```
# dib0700
```shell
opkg update
opkg install enigma2-plugin-drivers-dvb-usb-dib0700
```
# dtt200u
```shell
opkg update
opkg install enigma2-plugin-drivers-dvb-usb-dtt200u
```
#dvbsky-classic
```shell
opkg update
opkg install enigma2-plugin-drivers-dvb-usb-dvbsky-classic
```
# dw2102
```shell
opkg update
opkg install enigma2-plugin-drivers-dvb-usb-dw2102
```
# em28xx (currently broken)
```shell
opkg update
opkg install enigma2-plugin-drivers-dvb-usb-em28xx
```
# it913x
```shell
opkg update
opkg install enigma2-plugin-drivers-dvb-usb-it913x
```
# mn8847x
```shell
opkg update
opkg install enigma2-plugin-drivers-dvb-usb-mn8847x
```
# opticombo
```shell
opkg update
opkg install enigma2-plugin-drivers-dvb-usb-opticombo
```
# pctv452e
```shell
opkg update
opkg install enigma2-plugin-drivers-dvb-usb-pctv452e
```
# rtl2832
```shell
opkg update
opkg install enigma2-plugin-drivers-dvb-usb-rtl2832
```
# siano
```shell
opkg update
opkg install enigma2-plugin-drivers-dvb-usb-siano
```
# tbs
```shell
opkg update
opkg install enigma2-plugin-drivers-dvb-usb-tbs
```
# tbs5520
```shell
opkg update
opkg install enigma2-plugin-drivers-dvb-usb-tbs5520
```
# turbo
```shell
opkg update
opkg install enigma2-plugin-drivers-dvb-usb-turbo
```
# s960
```shell
opkg update
opkg install enigma2-plugin-drivers-s2-dvb-usb-s960
```