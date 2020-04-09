hobo_vr driver is made to simulate a pair for vive wand controllers and a customizable hmd

and since the driver is made with virtual hardware in mind, it expects to get all inputs for the aforementioned virtual hardware from a poser script

the driver will also output [haptic signals](https://github.com/okawo80085/hobo_vr/wiki/driver-haptic-signal-output)

![system setup](https://github.com/okawo80085/hobo_vr/raw/master/images/simplified_hobo_vr_system.svg?sanitize=true)

### hmd customization
`sample/resources/settings/default.vrsettings` is the config file you would want to modify if you need to change, for example lens distortion coefficients

### server
`com_server.py` is the server script, right now it needs to run on the same machine the driver is installed on