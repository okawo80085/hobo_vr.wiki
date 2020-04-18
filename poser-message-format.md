since the [poser](https://github.com/okawo80085/hobo_vr/wiki/poser-script) is meant to send commands to the [driver](https://github.com/okawo80085/hobo_vr/wiki/driver), it is expected to follow the message structure a [driver](https://github.com/okawo80085/hobo_vr/wiki/driver) can understand

the [poser script](https://github.com/okawo80085/hobo_vr/wiki/poser-script) is expected to output messages in this format only

### expected message structure
```
"hmd_x hmd_y hmd_z hmd_rW hmd_rX hmd_rY hmd_rZ hmd_velX hmd_velY hmd_velZ hmd_angVelX hmd_angVelY hmd_angVelZ cntrl1_x cntrl1_y cntrl1_z cntrl1_rW cntrl1_rX cntrl1_rY cntrl1_rZ cntrl1_velX cntrl1_velY cntrl1_velZ cntrl1_angVelX cntrl1_angVelY cntrl1_angVelZ cntrl1_grip cntrl1_system cntrl1_menu cntrl1_trackpadClick cntrl1_triggerValue cntrl1_trackpadX cntrl1_trackpadY cntrl1_trackpadTouch cntrl1_triggerClick cntrl2_x cntrl2_y cntrl2_z cntrl2_rW cntrl2_rX cntrl2_rY cntrl2_rZ cntrl2_velX cntrl2_velY cntrl2_velZ cntrl2_angVelX cntrl2_angVelY cntrl2_angVelZ cntrl2_grip cntrl2_system cntrl2_menu cntrl2_trackpadClick cntrl2_triggerValue cntrl2_trackpadX cntrl2_trackpadY cntrl2_trackpadTouch cntrl2_triggerClick\n"
```
* `hmd` - headset vars
* `cntrl1` - first controller vars
* `cntrl2` - second controller vars
* `x` - x(+right/-left) coordinate in meters
* `y` - y(+up/-down) coordinate in meters
* `z` - z(+backwards/-forwards) coordinate in meters
* `rW`, `rX`, `rY`, `rZ`- orientation in quaternion
* `velX`, `velY`, `velZ` - velocity in meters/second
* `angVelX`, `angVelY`, `angVelZ` - angular velocity of the pose in axis-angle representation. The direction is the angle of rotation and the magnitude is the angle around that axis in radians/second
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
"0 1 0 1 0 0 0 0 0 0 0 0 0 0.5 1 -1 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0.5 1.1 -1 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0\n"
```