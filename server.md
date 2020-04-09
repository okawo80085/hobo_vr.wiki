`com_server.py` is tcp socket server written in python, supports string messages only
examples:
```
"this is considered data lol\n"
"0 1 2 3 4 5\n"
"go away\n"
"hello\n"
```

the end of the message is denoted by the `\n` character, every message needs to have this character at it's end

### id messages
the first message an incoming socket connection sends is considered an id message

right now id messages are only used to isolate traffic between [the driver](https://github.com/okawo80085/hobo_vr/wiki/hobo_vr-driver) and [the poser](https://github.com/okawo80085/hobo_vr/wiki/poser-script)

### setup
run `com_server.py` on the same machine [the driver](https://github.com/okawo80085/hobo_vr/wiki/hobo_vr-driver) is installed