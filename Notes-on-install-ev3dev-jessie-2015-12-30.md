* Download from github and write image to sd card. [http://www.ev3dev.org/docs/tutorials/writing-sd-card-image-osx-command-line/](http://www.ev3dev.org/docs/tutorials/writing-sd-card-image-osx-command-line/)
* Connect to wifi using the on-brick menu system.  We are using an edimax usb wifi dongle.
* Disable power mgmt on the wifi adapter:
See [http://raspberrypi.stackexchange.com/questions/1384/how-do-i-disable-suspend-mode](here).

`sudo nano /etc/modprobe.d/8192cu.conf`

and add

```
# Disable power management
options 8192cu rtw_power_mgnt=0
```
then save.
* Install python-ev3 library: See instructions on github. [https://github.com/topikachu/python-ev3](github).
* (Optional for dev) Install github