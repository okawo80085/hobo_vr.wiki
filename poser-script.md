the poser script is used to send pose and input data to the [driver](https://github.com/okawo80085/hobo_vr/wiki/driver) through the [server](https://github.com/okawo80085/hobo_vr/wiki/server)

the poser script could also be used for tracking(depends on how you implement it)

The poser script will get this special treatment by the [server](https://github.com/okawo80085/hobo_vr/wiki/server):
* The ability to send messages to the [driver](https://github.com/okawo80085/hobo_vr/wiki/driver)
* The ability to receive [haptic signals](https://github.com/okawo80085/hobo_vr/wiki/driver-haptic-signal-output), and other messages, from the [driver](https://github.com/okawo80085/hobo_vr/wiki/driver)

Any tcp socket will be considered a poser script if:
* It's connected to the same [server](https://github.com/okawo80085/hobo_vr/wiki/server) the [driver](https://github.com/okawo80085/hobo_vr/wiki/driver) is connected to
* It's been identified by the server as a poser via [id messages](https://github.com/okawo80085/hobo_vr/wiki/server-id-messages)
* The messages it sends out follow the [poser message structure](https://github.com/okawo80085/hobo_vr/wiki/poser-message-format)

### poser template
you are not required to use this template

but if you're ok with python and don't want to write the entire poser script from scratch here it is: [`poserTemplate.py`](https://github.com/okawo80085/hobo_vr/blob/master/examples/poserTemplateOld.py)

read the comments, for more examples/references check out the [poser script](https://github.com/okawo80085/hobo_vr/blob/master/poseTracker.py) made for my hardware, and good luck