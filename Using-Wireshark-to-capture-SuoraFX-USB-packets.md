# Capturing packets

## Installation and configuration:
### 1. Firstly determine if you can use __usbmon__.

> If no output is present after executing `sudo modprobe usbmon` command then continue to the next step else search for information on how to enable usbmon.


### 2. Install __VirtualBox__ and create new VM (_Virtual Machine_) with any version of Windows that supports Roccat Swarm and install Swarm there. Let it update and download SuoraFX module.
> It's good to mention that everytime when VM is launched SuoraFX needs to be connected using VirtualBox menu, because if it isn't connected directly to the VM, Swarm just can't recognize it and therefore presets can't be set and software can't be updated.


### 3. Install __Wireshark__.

## Debugging:
### 1. Open terminal and type:

a) `sudo modprobe usbmon` (if successful, then you should see no output)

b) `lsusb` - determine where is connected SuoraFX (Bus ID and Interface ID):
```
$ lsusb
Bus 001 Device 002: ID 8087:8000 Intel Corp. 
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 003 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 002 Device 004: ID 04f2:b40a Chicony Electronics Co., Ltd 
Bus 002 Device 003: ID 1e7d:2cef ROCCAT 
Bus 002 Device 002: ID 1e7d:3246 ROCCAT     <---- THIS IS SUORAFX <1E7D:3246> (0x1E7D is Roccat's VendorID and 0x3246 is SuoraFX ProductID)
Bus 002 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```

### 2. Open Wireshark, and determine which usbmon you should use then open it

I don't know how, but I determined it by simply selecting all of them and searching if packets from SuoraFX exists there (just tried pressing keyboard keys and see what happens) and for me it's always `usbmon2`.

### 3. In Wireshark apply a display filter:
`usb.bus_id==2 and usb.device_address==2 && usb.src==host` (bus_id and device_address values are determined by lsusb output)

### 4.
Now you should be able to capture packets that are sent to device so open Swarm in VM and try to set any preset and if it's succesfully captured, then stop capturing in wireshark and examine data you've just captured.





# Analyzing captured data

## Most important information

We're looking for packets that are going from our system to device itself. Therefore you should look for `USB_CONTROL out` packets. These actually send commands to keyboard to set preset etc.

For sending custom specified preset I found out, that `USB_INTERRUPT out` packets are sent, but preceded with special USB_CONTROL message.

Most of the helpful data is placed in _USB URB_ and _URB Setup_ in Wireshark.
### For example:
USB_CONTROL messages are consists of bmRequestType, bRequest, wValue, wIndex, wLength and Data Fragment that are placed in URB Setup field.
I'm reproducing these packets with libusb:
```
usb_control_msg(handle, bmRequestType, bRequest, wValue, wIndex, DataFragment, wLength, 0);
```
and it looks like this for COLORSHIFT preset:
```
usb_control_msg(handle, 0x21, 0x09, 0x0300, 0x03, (char*){0x08, 0x02, 0x08, 0x0A, 0x32, 0x08, 0x00, 0xA9}, 8, 0);
```