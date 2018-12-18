# SocketCAN
SocketCAN is set of CAN drivers for linux where CAN controllers are treated as network devices. It incorporates native, SLCAN (serial CAN) and virtual interfaces.

## Configure and enable a SocketCAN interface
When there is a physical CAN controller available, the interface is configured using the controller name `canX` where X stands for the number of the controller. E.g
```
~$ sudo ip link set can0 type can bitrate 500000
```
To list all available controller you can type
```
~$ ip link show
```
To enable a virtual interface, the command is similar but you need to load the vcan module (maybe also others, refer to [this tutorial](http://blog.mbedded.ninja/programming/operating-systems/linux/how-to-use-socketcan-with-the-command-line-in-linux))
```
~$ sudo modprobe vcan
~$ sudo ip link add dev vcan0 type vcan
```
Afterwards, a connection needs to be set up for the configured interface
```
~$ sudo ip link set up can0
```
To get some info about the interface, you can use these commands:
```
~$ ip addr ls dev can0
```
Or
```
~$ ifconfig can0
```

## Send/Receive data using a terminal
A powerful tool set is the _can-utils_ package (refer to the [github repo](https://github.com/linux-can/can-utils))
```
~$ sudo apt install can-utils
```
For example sending data on an interface can be done by
```
~$ cansend can0 123#1122334455667788
```
where the `0x123` is the identifier and `[ 0x11, 0x22, 0x33, 0x44, 0x55, 0x66, 0x77, 0x88 ]` are the data bytes