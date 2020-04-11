when a socket connects to the [server](https://github.com/okawo80085/hobo_vr/wiki/server) the first message it sends is considered an *id message*

### special cases
currently there are 2 special cases:
* `"poser here\n"` - is the [poser](https://github.com/okawo80085/hobo_vr/wiki/poser-script) *id message*
* `"hello\n"` - is the [driver](https://github.com/okawo80085/hobo_vr/wiki/driver) *id message*

no other connection/socket/process should use these *id messages*

the [driver](https://github.com/okawo80085/hobo_vr/wiki/driver) *id message* allows the connection to receive/send messages from/to the [poser](https://github.com/okawo80085/hobo_vr/wiki/poser-script) only

the [poser](https://github.com/okawo80085/hobo_vr/wiki/poser-script) *id message* allows the connection to receive/send messages from/to the network unrestricted, but it will also be able to receive messages from the [driver](https://github.com/okawo80085/hobo_vr/wiki/driver) and the messages it sends out will be received by the [driver](https://github.com/okawo80085/hobo_vr/wiki/driver)