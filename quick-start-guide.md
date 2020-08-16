## initial setup
Software required:
* [python 3.7.x](https://www.python.org/downloads/)
* [steamvr](https://store.steampowered.com/app/250820/SteamVR/)

### Setting up the VR driver

Clone the repo
```
git clone https://github.com/okawo80085/hobo_vr
```

#### win
open a command prompt in `C:\Program Files (x86)\Steam\steamapps\common\SteamVR\bin\win64`

Enter command and execute this command:
```
vrpathreg.exe adddriver "pathtocloneddirector\hobovr"
```

#### linux
~~driver support coming soon~~, linux is supported, im just too lazy to update the guide..

### Installing the python server
open a command prompt(a terminal if you are on linux) in the root of the hobo_vr folder

and execute this command:
```
pip install virtualreality==0.0.4
```
Make sure you're still in root of the folder and run command 
```
python -m virtualreality.server
```
Or for debug mode.
```
python -m virtualreality.server -d
```

## running vr.. ?
now that everything needed is installed:
1. make sure the server and a poser are running
2. open steam(if it wasn't already running)
3. open steamvr, either through the library or by pressing the vr icon near your wallet balance
4. if you have no image or the screen is black and it seems static, close steam and go to step 2

if all is well you should get a s small `steamvr status` window and a `headset view` window(if the view is solid red click on it)

there should be 3 devices in the status window(hmd + 2 controllers), they should all have green infill indicating everything is working

![steamvr_status_window.png](https://github.com/okawo80085/hobo_vr/blob/master/images/steamvr_status_window.png)

## first time settings
when you first launch steamvr you may wanna adjust the timeout settings for the hmd

![steamvr_timeout_settings.png](https://github.com/okawo80085/hobo_vr/blob/master/images/steamvr_timeout_settings.png)

you may also want to take a look at all the available settings

also now that i think about it steamvr will most likely make you run room setup on first launch...([there is a "helper" poser script for room setup tho](https://github.com/okawo80085/hobo_vr/blob/master/examples/poser_draw_room_boundaries.py))

## `posers`
right now if you look at the headset view you will notice that it is stationary, that's because the driver is awaiting messages from a `poser`

as a test you can run `poserClient.py` from examples, if all is well you should get something like this

[![example vod](https://img.youtube.com/vi/oHYMvZv_iw0/0.jpg)](https://www.youtube.com/watch?v=oHYMvZv_iw0)


if you're getting rubberbanding with `poserClient.py` i recommend you try to change the send delay for the `poser`

further more if you want to implement your own tracking solution i recommend you use one of the `poser` templates in `virtualreality.templates`, also check out the `poser` examples

## debugger
there is also a "debugger", it's in examples, called `less_crude_demo.py`, it can be run in parallel with steamvr

looks something like this

[![debugger vod](https://img.youtube.com/vi/5WzN1XDXqbw/0.jpg)](https://www.youtube.com/watch?v=5WzN1XDXqbw)

## last header
if you get any questions or can't figure something out feel free to raise an issue

P.S. `virtualreality` has next to no documentation apart from doc strings and code comments, but it has allot of useful utilities, so yeah...