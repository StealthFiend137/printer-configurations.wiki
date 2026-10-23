Welcome to the printer-configurations wiki!

## bluey

### Hardware

Limited to communication and control hardware (excludes power distribution and actual motors etc.).

- __Raspberry Pi Zero 2 W__
   - Klipper Host.
- __Waveshare RS485 Can Hat__ https://www.waveshare.com/wiki/RS485_CAN_HAT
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

### klipper configuration

This has worked with debian Trixie.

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

#### RS485 Usage

__This is specifically for the 12MHz waveshare RS485 CAN Hat.__ There is also an 8MHz variant to be aware of.

##### Preparation

```bash
sudo nano /boot/firmware/config.txt
```

Add the following content at the file:

```bash
dtparam=spi=on
dtoverlay=mcp2515-can0,oscillator=12000000,interrupt=25,spimaxfrequency=2000000
```


```
sudo nano /etc/systemd/system/can0.service
```

```

[Unit]
Description=Configure CAN interface can0
After=systemd-udev-settle.service
Wants=systemd-udev-settle.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStartPre=-/usr/sbin/ip link set can0 down
ExecStart=/usr/sbin/ip link set can0 type can bitrate 250000
ExecStartPost=/usr/sbin/ip link set can0 up

[Install]
WantedBy=multi-user.target

```


```
sudo systemctl daemon-reload
sudo systemctl enable can0.service
```

## Ignore after this.


install can-utils:

```bash
sudo apt update
sudo apt install can-utils
```


## Ignore after this.


After saving and exiting, restart the Raspberry Pi:

```bash
sudo reboot
```

After rebooting, run the command to see if the initialization was successful:

```bash

dmesg | grep -i '\(can\|spi\)'
[   11.488072] CAN device driver interface
[   11.549658] mcp251x spi0.0 can0: MCP2515 successfully initialized.
```

```bash
bluey-user@bluey:~ $ ifconfig
can0: flags=193<UP,RUNNING,NOARP>  mtu 16
        unspec 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00  txqueuelen 128  (UNSPEC)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
...
```

##### Enable UART Interface

_this step may not be necessary, see if above is working before doing._

Open the Raspberry Pi terminal and enter the following command to enter the configuration interface

```bash
sudo raspi-config
```

Select Interfacing Options -> Serial, disable shell access, and enable the hardware serial port