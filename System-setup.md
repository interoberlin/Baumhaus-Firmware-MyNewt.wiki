# System setup

# install newt and newtmgr

Use precompiled debian-binaries for `newt` and `newtmgr` from

```conf
deb https://raw.githubusercontent.com/runtimeco/debian-mynewt/master latest main
```

See [Installing newtmgr](https://mynewt.apache.org/master/newtmgr/install_linux/)

## using newtmgr as non root user

[From this page](https://unix.stackexchange.com/questions/96106/bluetooth-le-scan-as-non-root) use the following commands for debian/ubuntu

```shell
% sudo apt install libcap2-bin
% sudo setcap 'cap_net_raw,cap_net_admin+eip' `which newtmgr`
```
