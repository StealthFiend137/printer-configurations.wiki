Welcome to the printer-configurations wiki!

## bluey

### Hardware

Limited to communication and control hardware (excludes power distribution and actual motors etc.).

- __Raspberry Pi Zero 2 W__
   - Klipper Host.
- __Waveshare RS485 Can Hat__
   - Connected to _Raspberry Pi Zero 2 W_ via GPIO.
- __Anycubic TriGorilla (2016)__
   - Connected to _Raspberry Pi Zero 2 W_ via USB.
   - A Motor
   - B Motor
   - C Motor
   - Heated Bed Controller
   - Heated Bed thermister
- __MKS THR 42__
   - Connected to _Waveshare RS485 CAN Hat_ via CANBUS.
   - Extruder motor.
   - Hot end Thermister.
   - Hot end fan.
   - Part cooling fan.
   - Z probe.
   - A Endstop.
   - B Enstop.
   - C Endstop.

| | |
| - | - |
| Raspbery Pi Zero 2 W | a  b
c
 |


https://www.waveshare.com/wiki/RS485_CAN_HAT


### klipper configuration

#### Mainboard

This is the easy one!

```bash
cd ~/klipper/
make menuconfig
```

Select AVR ATmega2560 Arduino + RAMPS compatible board.

```bash
make
```

Now it's made, find out which serial over usb we're using with `ls /dev/serial/by-id/*`

```bash
ls /dev/serial/by-id/*
/dev/serial/by-id/usb-Silicon_Labs_CP2102_USB_to_UART_Bridge_Controller_0001-if00-port0
```

```bash
sudo service klipper stop
make flash FLASH_DEVICE=/dev/serial/by-id/usb-Silicon_Labs_CP2102_USB_to_UART_Bridge_Controller_0001-if00-port0
sudo service klipper start
```

#### Canbus for MKR

It is also necessary to configure the host operating system to use the adapter. This is typically done by creating a new file named /etc/network/interfaces.d/can0 with the following contents:

```bash
allow-hotplug can0
iface can0 can static
    bitrate 1000000
    up ip link set $IFACE txqueuelen 128
```