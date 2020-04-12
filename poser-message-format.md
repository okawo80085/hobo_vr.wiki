since the [poser](https://github.com/okawo80085/hobo_vr/wiki/poser-script) is meant to send commands to the [driver](https://github.com/okawo80085/hobo_vr/wiki/driver), it is expected to follow the message structure a [driver](https://github.com/okawo80085/hobo_vr/wiki/driver) can understand

the [poser script](https://github.com/okawo80085/hobo_vr/wiki/poser-script) is expected to output messages in this format only

### expected message structure
```
"hmd_x hmd_y hmd_z hmd_rW hmd_rX hmd_rY hmd_rZ cntrl1_x cntrl1_y cntrl1_z cntrl1_rW cntrl1_rX cntrl1_rY cntrl1_rZ cntrl1_grip cntrl1_system cntrl1_menu cntrl1_trackpadClick cntrl1_triggerValue cntrl1_trackpadX cntrl1_trackpadY cntrl1_trackpadTouch cntrl1_triggerClick cntrl2_x cntrl2_y cntrl2_z cntrl2_rW cntrl2_rX cntrl2_rY cntrl2_rZ cntrl2_grip cntrl2_system cntrl2_menu cntrl2_trackpadClick cntrl2_triggerValue cntrl2_trackpadX cntrl2_trackpadY cntrl2_trackpadTouch cntrl2_triggerClick\n"
```
* `hmd` - headset vars
* `cntrl1` - first controller vars
* `cntrl2` - second controller vars
* `x` - x(+right/-left) coordinate in meters
* `y` - y(+up/-down) coordinate in meters
* `z` - z(+backwards/-forwards) coordinate in meters
* `rW`, `rX`, `rY`, `rZ`- orientation in quaternion
* `grip` - numeric bool representing the grip button signal
* `system` - numeric bool representing the system button signal
* `menu` - numeric bool representing the menu button signal
* `trackpadClick` - numeric bool representing the trackpad click signal
* `trackpadTouch` - numeric bool representing the trackpad touch signal
* `triggerClick` - numeric bool representing the trigger click signal
* `triggerValue` - float representing the trigger value, should be within `0 to 1` value range
* `trackpadX` - float representing the x coordinate on the trackpad, should be within `-1 to 1` value range
* `trackpadY` - float representing the y coordinate on the trackpad, should be within `-1 to 1` value range

### example messages
```
"0 1 0 1 0 0 0 0.5 1.1 -1 1 0 0 0 0 0 0 0 0 0 0 0 0 0.5 1 -1 1 0 0 0 0 0 0 0 0 0 0 0 0\n"
"-0.020363 0.554819 0.692238 0.9636 -0.2606 -0.0489 -0.034 -0.241953 0.108512 0.725884 0.8706 -0.043 0.2862 -0.3979 0 0 0 0 0 0 0 0 0 -0.204772 0.16623 0.594745 0.9851 0.074 0.0409 -0.1495 0 0 0 0 0 0.988 -0.04 1 0\n"
"-0.014632 0.553876 0.692341 0.9607 -0.2676 -0.0674 -0.0302 -0.233293 0.113827 0.714923 0.8762 -0.0319 0.2669 -0.4 0 0 0 0 0 0 0 0 0 -0.204772 0.16623 0.594745 0.9851 0.074 0.0409 -0.1495 0 0 0 0 0 0.988 -0.04 1 0\n"
```