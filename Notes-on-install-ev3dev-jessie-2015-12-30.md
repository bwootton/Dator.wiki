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
_* Install python-ev3 library: See instructions on github. [https://github.com/topikachu/python-ev3](github)._
* Actually, a better library is [https://github.com/ddemidov/ev3dev-lang-python](ev3dev-lang-python)
# Install virtual env
# Follow ev3dev-lang-python instructions
* (Optional for dev) Install github
'''
clone https://github.com/bwootton/dator
cd dator
pip install requests
pip install pytz
pip install delorean