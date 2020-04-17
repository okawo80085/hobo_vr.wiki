`pyVr.server` is tcp socket server written in python, supports string messages only,
examples:
```
"this is considered data lol\n"
"0 1 2 3 4 5\n"
"go away\n"
"hello\n"
```

the end of the message is denoted by the `\n` character, every message needs to have this character at it's end

### id messages
[id message overview](https://github.com/okawo80085/hobo_vr/wiki/server-id-messages)

### setup
run `python -m pyVr.server` on the same machine the [driver](https://github.com/okawo80085/hobo_vr/wiki/driver) is installed