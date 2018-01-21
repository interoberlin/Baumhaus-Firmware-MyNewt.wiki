# System setup

# install newt and newtmgr

Use precompiled debian-binaries for `newt` and `newtmgr` from

```conf
deb https://raw.githubusercontent.com/runtimeco/debian-mynewt/master latest main
```

See [Installing newtmgr](https://mynewt.apache.org/master/newtmgr/install_linux/)

Or simply download and install the precompiled Debian packages:
```shell
wget https://raw.githubusercontent.com/runtimeco/binary-releases/master/mynewt-newt-tools_1.3.0/newtmgr_1.3.0-1_amd64.deb
sudo dpkg -i newtmgr_1.3.0-1_amd64.deb
wget https://raw.githubusercontent.com/runtimeco/binary-releases/master/mynewt-newt-tools_1.3.0/newt_1.3.0-1_amd64.deb
sudo dpkg -i newt_1.3.0-1_amd64.deb
```

## using newtmgr as non root user

[From this page](https://unix.stackexchange.com/questions/96106/bluetooth-le-scan-as-non-root) use the following commands for debian/ubuntu

```shell
% sudo apt install libcap2-bin
% sudo setcap 'cap_net_raw,cap_net_admin+eip' `which newtmgr`
```
