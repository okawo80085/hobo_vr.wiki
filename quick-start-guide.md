## initial setup
before anything... install steamvr through steam

now you need to install the hobo_vr driver for steamvr

to do that you need to:
1. clone this repo
2. make sure steam is closed
3. use steam's `vrpathreg.exe`(usually this tool is in `C:\Program Files (x86)\Steam\steamapps\common\SteamVR\bin\win64`) to register the driver by running: `vrpathreg.exe adddriver "full path to the sample directory of the cloned repo"`

now, even tho the driver is installed it won't work, because this thing needs a tcp socket server running to operate

to install the server(and all other helpful utilities) run `python setup.py install --user` in the root of this repo, it will install the `virtualreality` python package

then to run the server:
1. open a console
2. run `pyvr server` to just run the server or `python -m virtualreality.server -d` to run it in "debug" mode

## running vr.. ?
now that everything needed is installed:
1. make sure the server is running
2. open steam(if it wasn't already running)
3. open steamvr, either through the library or by pressing the vr icon near your wallet balance or by pressing the `*` numpad key

if all is well you should get a s small `steamvr status` window and a `headset view` window(if the view is solid red click on it)

there should be 3 devices in the status window(hmd + 2 controllers), they should all have green infill indicating everything is working

![steamvr_status_window.png](https://github.com/okawo80085/hobo_vr/blob/master/images/steamvr_status_window.png)

## first time settings
when you first launch steamvr you may wanna adjust the timeout settings for the hmd

![steamvr_timeout_settings.png](https://github.com/okawo80085/hobo_vr/blob/master/images/steamvr_timeout_settings.png)

also take a look at all available settings

also now that i think about it steamvr will most likely make you run room setup on first launch...

## `posers`
right now if you look at the headset view you will notice that it is stationary, that's because the driver is awaiting messages from a `poser`

as a test you can run `poserClient.py` from examples, if all is well you should get something [like this](https://youtu.be/LTsOZpNhrDg)

if you're getting rubberbanding with `poserClient.py` i recommend you try to change the send delay for the `poser`

further more if you want to implement your own tracking solution i recommend you use one of the `poser` templates in `virtualreality.templates`, also check out the `poser` examples

## debugger
there is also a "debugger", it's in examples, called `less_crude_demo.py`, it can be run in parallel with steamvr

looks something like [this](https://youtu.be/5WzN1XDXqbw)

## last header
if you get any questions or can't figure something out feel free to raise an issue

P.S. `virtualreality` has next to no documentation apart from doc strings and code comments, but it has allot of useful utilities, so yeah...