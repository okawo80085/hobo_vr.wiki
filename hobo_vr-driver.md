hobo_vr driver is made to simulate a pair for vive wand controllers and a customizable hmd

and since the driver is made with virtual hardware in mind, it expects to get all inputs for the aforementioned virtual hardware from a [poser script](https://github.com/okawo80085/hobo_vr/wiki/poser-script)

the driver will also output [haptic signals](https://github.com/okawo80085/hobo_vr/wiki/driver-haptic-signal-output)

![system setup](https://github.com/okawo80085/hobo_vr/raw/master/images/simplified_hobo_vr_system.svg?sanitize=true)

### hmd customization
`sample/resources/settings/default.vrsettings` is the config file you would want to modify if you need to change, for example lens distortion coefficients

All hmd settings in the config:
* `"enable"` enable/disable the driver
* `"serialNumber"` sets the serial number of the headset
* `"modelNumber"` sets the model number of the headset
* `"windowX"` sets where the headset view window spawns
* `"windowY"` sets where the headset view window spawns
* `"windowWidth"` sets the overall headset view window resolution width
* `"windowHeight"` sets the overall headset view window resolution height
* `"renderWidth"` sets the headset view per eye resolution width
* `"renderHeight"` sets the headset view per eye resolution height
* `"secondsFromVsyncToPhotons"` sets the display response time, default is set to 90hz
* `"displayFrequency"` sets display frequency
* `"DistortionK1"` sets the `k1` lens distortion coefficient
* `"DistortionK2"` sets the `k1` lens distortion coefficient
* `"ZoomWidth"` sets the lens distortion zoom width
* `"ZoomHeight"` sets the lens distortion zoom height

### server
[server overview](https://github.com/okawo80085/hobo_vr/wiki/server)

### setup/installation
```
1. install steamvr through steam
2. go to "{steamvr installation directory}\bin\win64\"
3. open the console and run: .\vrpathreg.exe adddriver {full path to "sample/" directory}
(optional) 4. to see all registered paths run: .\vrpathreg.exe

if you want to uninstall the driver run: .\vrpathreg.exe removedriver {full path to "sample/" directory}
to list all commands for vrpathreg run: .\vrpathreg.exe --help
```