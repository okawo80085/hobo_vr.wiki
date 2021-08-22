> ***⚠️⚠️⚠️ This page is out of date, proceed at your own risk!!! ⚠️⚠️⚠️***


> NOTICE: udu is the new standard for hobo_vr, the driver is already udu only, normal posers are not deprecated yet, but will be soon, also binding on other languages(e.g. c++) will only get udu poser templates by default. udu posers are more flexible compared to old posers, move to udu as soon as possible

# what is udu?
udu is black magic that allows you to do things like this

![cursed_devices](https://github.com/okawo80085/hobo_vr/blob/master/images/cursed_devices.png)

![not_cursed_devices](https://github.com/okawo80085/hobo_vr/blob/master/images/not_cursed_devices.png)

while the normal case looks like this

![normal_devices](https://github.com/okawo80085/hobo_vr/blob/master/images/steamvr_status_window.png)

it allows you to change steamvr devices(not on the fly, you will need to restart steamvr for changes to take effect) while still maintaining full control over them

> **⚠️WARNING⚠️ do *NOT* do this if you're new to hobo_vr's posers or python ⚠️WARNING⚠️**

# how do i use it?
> NOTICE: this shows the use of udu poser templates with python bindings only, but other language bindings are similar in use

its simple really(don't worry, i'm lying)

### step 1)
you need to switch to a new poser template type

`virtualreality.templates.UduPoserTemplate`

or

`virtualreality.templates.UduPoserClient`

this poser type needs you to provide a device list manifest string, example(this is from `examples/uduPoserClient.py`):
```python
poser = virtualreality.templates.UduPoserClient('h c c') # devices setup identical to normal posers
```
this will configure the poser client with 3 device: 1 hmd, 2 controllers, 0 trackers

> wait there are trackers now???

im glad i asked that. yes indeed, there are `trackers` now

and adding them is simple, see?
```python
poser = virtualreality.templates.UduPoserClient('h c c t t t') # 1 hmd, 2 controllers, 3 trackers
```

devices don't have to be in that order btw, your device list manifest just has to completely match this regex: `([htc][ ])*([htc]$)`

> thats good and all, but how do i control the devices now?

good question me. all poses are now stored in the `poses` member list of the poser template, they are ordered(and correspond to) devices in that device list manifest string

[take a look at how `uduPoserClient.py` does it](https://github.com/okawo80085/hobo_vr/blob/master/examples/uduPoserClient.py)

### step 1.5)
run your new poser

it will give you something that you need to go further
```
> python uduPoserClient.py
...
total of 6 device(s) have been added, a new pose struct has been generated: 'h13 c22 c22 t13 t13 t13'
full device list is now available through self.device_types, all device poses are in self.poses
connecting to the server at "127.0.0.1:6969"...
...
```
see that thing called `pose struct`? you'll need that in the next  step

### step 2)
now you need to tell the driver about what you did to the poser

how?

simple:
1. in the driver config `hobo_vr/hobovr/resources/settings/default.vrsettings`
2. change `DeviceManifestList` value to the pose struct that your poser gave you
3. save and close the file

### step 3)
start steamvr

![not_cursed_devices](https://github.com/okawo80085/hobo_vr/blob/master/images/not_cursed_devices.png)

yup, thats it

as simple as it can be(lies)

# how does it work?
[black magic](https://github.com/okawo80085/hobo_vr/blob/master/driver/src/driver_hobovr.cpp#L747)
