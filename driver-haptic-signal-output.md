hobo_vr driver supports haptic signal output for it's virtual controllers

right now there are only 2 haptic signals(one per controller), these signals are sent out by the driver trough the server but only the poser script can receive them

haptic signals:
```python
"driver:buzz right\n" # for the right controller
"driver:buzz left\n" # for the left controller
```

the driver sends one(or both) of these signals if it encounters a haptic event in the runtime of SteamVR