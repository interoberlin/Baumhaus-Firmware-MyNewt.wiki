# newtmgr findings

Use precompiled debian-binaries for `newt` and `newtmgr` from

```conf
deb https://raw.githubusercontent.com/runtimeco/debian-mynewt/master latest main
```

See[Installing newtmgr](https://mynewt.apache.org/master/newtmgr/install_linux/)
## Commands

Assuming you have a BLE device named _BHL-2ef0789d56f6_ you could add a `newtmgr` connection definition as 

```shell
% newtmgr conn add myble type=ble
```

Show the newly defined connection:

```shell
% newtmgr conn show
Connection profiles: 
  myble: type=ble, connstring=''
```

Show the installed image

```shell
% newtmgr -c myble --name image BHL-2ef0789d56f6 list
2018/01/15 16:19:23 dev: hci0 up
2018/01/15 16:19:23 dev: hci0 reset
2018/01/15 16:19:23 dev: hci0 down
2018/01/15 16:19:23 dev: hci0 opened
Images:
 slot=0
    version: 0.0.0
    bootable: true
    flags: active confirmed
    hash: 09f091c2b0abd47bd99cd85eab076098e76c7190f298d374fe4d7217b2582966
 slot=1
    version: 0.0.0
    bootable: false
    flags: 
    hash: 1b5ef69184ac7ebd1bc47100a7799e1d8669bb2a8a6db2c29b18e38df8b595fd
Split status: non-matching
```
