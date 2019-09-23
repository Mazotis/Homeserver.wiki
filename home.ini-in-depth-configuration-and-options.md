# home.ini configuration 
Home.ini controls the behavior of the homeserver. It allows you to tweak it to your liking and turn the project into something useful for your IoT setup.
This project tries to be as generic as possible, to allow optimal customization possibilities with little to no development knowledge.

### SERVER configurables
Configures how the RPi3 server is set up and how it behaves.
```
[SERVER]
; The RPI3 IP address
HOST = 000.000.000.000
; The RPI3 server port. Must be accessible thru firewall
PORT = 1111
; Enables file journaling
JOURNALING = True
; Journal files
JOURNAL_DIR = /some/dir
; Time to launch light-on events, in HH:mm format. Set to auto to get sunset time from EVENT_LOCALIZATION.
EVENT_HOUR = 18:00
; Get this code from https:/weather.com/weather/today/l/(THIS IS THE CODE), when searching for your city.
EVENT_LOCALIZATION = 
; Hour of day to start accepting TCP socket-based requests, in hh:mm format 
TCP_START_HOUR = 18:00
; Hour of day to start refusing TCP socket-based requests, in hh:mm format 
TCP_END_HOUR = 23:30
```
* You must set your RPi3 to a static local lan address. See your router manual for info on how to do this. 
* Set the HOST variable to the desired local lan address and choose a random PORT number.
* If required, you can log (for debugging purposes) to a file using JOURNALING = True and by providing a JOURNAL_DIR location for the log file. If not required, set it to False.
* EVENT_HOUR sets the minimal time of day to begin device state changes, in HH:mm format. Since this time might change depending on sunset times during the year, you may also set EVENT_HOUR to auto and provide a EVENT_LOCALIZATION code. This is the code found in the URL when going to the weather.com website.
* TCP_(END/START)_HOUR sets the min/max hours to start a TCP device action. This is useful if, for example, your arduino/ESP8266 runs constantly during the day but should not execute any action before a given time.

### DETECTOR configurables
Controls how the IP-pinging "detector" server behaves
```
[DETECTOR]
; Local IPs to track status
TRACKED_IPS = 192.168.1.60,192.168.1.70
; Number of successful pings required to trigger an event change
; Needed because some devices do turn off and on their wifi from time to time
MAX_STATE_LEVEL = 2
; Ping frequency in seconds
PING_FREQ_SEC = 10
; Enables connection to a FIND3 Docker server (True/False)
FIND3_SERVER_ENABLE = True
; The FIND3 server address:port
FIND3_SERVER_URL = raspberrypi:8005
; The FIND3 given family name
FIND3_FAMILY_NAME = my-family
; The tracked devices, comma separated. They should correspond to the TRACKED_IPS list (first device correspond to first
; tracked IP, second device to second IP...). Devices that are not tracked by FIND3 should be named with a "_".
FIND3_TRACKED_DEVICES = _,my-device2
; Hours of day to start/stop device pinging, to allow mobile going to sleep or prevent unwanted actions.
START_HOUR = 06:00
END_HOUR = 23:00
```
* You need to provide more static lan IPs for the devices you wish to track, in the TRACKED_IPS variable (comma-separated). This is useful to track whether someone is home or not, by pinging everyone's mobile phone on the LAN, for example, and triggering a device state change when they arrive.
* You can also use FIND3 to track your mobile devices (and thus you!) inside your home. See wiki for details. (START/END)_HOUR works the same way as the TCP requests (see upper paragraph)

```
[FIND3-PRESETS]
; FIND3 actions to run on device localized/exited room.
; Listed as: "LocationName = homeclient-command-to-run"
; Or, if left room: "LocationName-off = homeclient-command-to-run" 
livingroom = ./homeclient.py --on --priority 2 --group living --subgroup lights
livingroom-off = ./homeclient.py --off --notime --priority 3 --group living --subgroup lights

[TCP-PRESETS]
livingon = ./homeclient.py --on --priority 1 --group livingroom --subgroup lights
livingoff = ./homeclient.py --off --priority 1 --group livingroom --subgroup lights
```
* See specific wiki pages for info on these. These are preset commands for FIND3 requests and TCP socket requests. You may have as many as you want, and any name that you want. They can run any bash executable - or in this case homeclient requests.

### IFTTT configurables
Controls how the IFTTT webhook server behaves
```
[IFTTT]
; Random SALT string. Your IFTTT Webhook should POST with a content_type application/x-www-form-urlencoded and a body:
; action=SOME_ACTION_STRING&hash=LOWERCAPS_SHA512_OF_SALT+ACTION
SALT = asaltstring

; List actions below, as: ACTION = COMMAND_TO_RUN_ON_ACTION
some_action = ./homelient.py --off --notime --priority 3 --group agroup
some_other_action = ./homeclient.py --tvon --priority 3
```
* See the block for instructions on this. To confirm that a proper web request from IFTTT is received, every webhook requests should contain a predefined action (choose the name to your liking and configure the ./homeclient.py command to run below) and a hash, composed of the salt (a random string of your liking) + action, hashed with SHA512 in lowercaps. For example, is your SALT is myiotdevice and your action is turn_on_tv, then you need to provide the SHA512 hash of myiotdeviceturn_on_tv that you could find online (using https://emn178.github.io/online-tools/sha512.html).
* The full webhook becomes: "action=turn_on_tv&hash=84d283607fb2cbbf29cadc500ed52ab1ea67879330164a426c182139c11601c82cfce51a477d32b27e5fd2e11257e34dc3f0a78ec1dd173e671ce5303044b478"

### PRESETS configurables
Allows you to create specific device states. Accessible via ./homeclient.py --preset NAME-OF-PRESET
```
; List of presets, listed as PRESET_NAME = Value_for_device0,Value_for_device1,Value_for_device2... 
; There should be as many list items as there are devices registered
[PRESETS]
all_off = 0,0,0,0
all_on = 1,1,1,1
```
* This helps to simplify commands. If you want, for example, to open device0, close device1, turn device2 to 50% intensity, set device3 to green (0000FF00 in ARGB format) and ignore device4, you could create the preset with a name of your liking.
* This gives: kodi-play-preset = 1,0,50,0000FF00,-1
* TIP - You can add delays for specific devices by adding a del## suffix, where ## is the time in seconds to delay state change. If you wish, for example, to change a light status to color 44 after 60 seconds, you could send the following command: kodi-play-preset = 44del60,0,50,0000FF00,-1. This thus sends the request for state 44 after 60 seconds.
* TIP - You can set a device to a specific state for a given # of seconds using the for## suffix. If you want to start, for example, a milight light for 40 seconds then turn it off, you could send the command ./homeclient.py --milight 1for40.

### DEVICE configurables
Configure every tracked devices. The tweakable variables are device-specific, so check below for info on how to adjust every available device up to now.
You can have as many devices as you want, but keep in mind that they should all be listed incrementally (DEVICE0, DEVICE1, DEVICE2...) and same device types should be in order (you cannot have DEVICE0 as Playbulb and DEVICE5 as Playbulb if DEVICE2-3-4 are something else).
```
; Device configurations, listed as DEVICE0 ... DEVICE1 ... DEVICE#
; Available devices: Milight, Playbulb, DecoraSwitch
[DEVICE0]
TYPE = DecoraSwitch
; Name of device
NAME = A_Name
; Email address of MyLeviton account
EMAIL = aaa@aaa.com
; Password of MyLeviton account
PASSWORD = abcd
; Description of device
DESCRIPTION = Some Description
; Group of lights (for example: same-room devices)
GROUP = agroup
; Subgroup of lights
SUBGROUP = asubgroup
; Default ON state intensity
DEFAULT_INTENSITY = 2

[DEVICE1]
TYPE = Playbulb
; BLE MAC address of playbulb device
ADDRESS = 00:11:22:33:44:55
DESCRIPTION = Some playbulb
GROUP = passage
SUBGROUP = passage
DEFAULT_INTENSITY = 05000000

[DEVICE2]
TYPE = Milight
; BLE MAC address of milight device
ADDRESS = 00:11:22:33:44:55
; For the following values, see https://github.com/moosd/ReverseEngineeredMiLightBluetooth/blob/master/getid.py
ID1 = 80
ID2 = 112
DESCRIPTION = Some milight
GROUP = passage
SUBGROUP = passage

[DEVICE3]
TYPE = GenericOnOff
; Name of device
NAME = HTPC
DESCRIPTION = living room HTPC
GROUP = livingroom
SUBGROUP = tv
; Some bash/sh command to run when device state should be ON
ON = /usr/bin/wakeonlan 00:11:22:33:AA:BB
; Some bash/sh command to run when device state should be OFF
OFF = ssh someuser@192.168.1.0 'sudo shutdown now'
; Some bash/sh command to run when device should be restarted
RESTART = ssh someuser@192.168.1.0 'sudo reboot'

[DEVICE4]
TYPE = GenericOnOff
NAME = TV
DESCRIPTION = living room TV
GROUP = livingroom
SUBGROUP = tv
ON = echo 'on 0' | cec-client -s
OFF = echo 'standby 0' | cec-client -s
; If no restart command exists, set to None
RESTART = None

[DEVICE5]
TYPE = MerossSwitch
ADDRESS = 00:11:22:33:44:55
EMAIL = your@email.com
PASSWORD = your_password
DESCRIPTION = Some description
GROUP = livingroom
SUBGROUP = tv
```

And all devices can accept the FORCEOFF and SKIPTIME options.
* FORCEOFF: (default=True) Always send a OFF request, even if the device state is already set to OFF. This is useful in cases where the device state cannot be known for certain, so since these devices should be usually off during the day, force the off request changes. It may be useful to set this to FALSE for toggleable device (such as some IR devices with a power button) since both ON and OFF requests are the same.
* SKIPTIME: (default=False) Skips the time check for this device. Useful for devices that do not depend on the ambient lighting conditions (ie. everything but lights usually) and that are used anytime during the day. 

```
[DEVICE6]
...
FORCEOFF = True
SKIPTIME = False
```