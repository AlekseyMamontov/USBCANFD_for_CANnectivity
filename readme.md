

<img src="https://cannectivity.org/_static/CANnectivity.png" width="300" alt="CANnectivity Logo">

**Original project**

https://cannectivity.org/building.html

***Github***

https://github.com/CANnectivity

fork

https://github.com/AlekseyMamontov/cannectivity

### What is different in my fork

- **A channel without a bus no longer stops the others.** Each channel now has its own TX thread. Before, one channel without an acknowledge ([issue #217](https://github.com/CANnectivity/cannectivity/issues/217)) blocked all channels of the adapter. When the bus comes back, the channel goes on by itself. Offered to the original project: [pull request #290](https://github.com/CANnectivity/cannectivity/pull/290).
- **Faster USB.** Several USB transfers are queued in both directions, so received frames are no longer lost when both sides of the bus are busy. Offered to the original project: [pull request #304](https://github.com/CANnectivity/cannectivity/pull/304).
- **Built for speed** instead of size.
- **LED animation** at power-up: [boot_animation](https://github.com/CANnectivity/cannectivity/compare/main...AlekseyMamontov:cannectivity:boot_animation).

Measured on USBCANFD SOLO, 1 Mbit/s, 8 byte frames without a pause:

| Firmware | Frames per second |
|---|---|
| Original CANnectivity | 6841 |
| My fork | **8458 (+24 %)** |

USBCANFD DUAL, one channel without a bus, the other one sending: all 135000 frames arrived, at 8 bit rates from 125 kbit/s to 1M/8M CAN FD.

**New firmware with these changes is in [flash/firmware_31_12_2026](https://github.com/AlekseyMamontov/USBCANFD_for_CANnectivity/tree/main/flash/firmware_31_12_2026)** (.hex files). The older CANnectivity builds in the flash folder do not have them.

- Tested on hardware: `usbcanfd_solo`, `usbcanfd_dual`, `usbcanfd_dual_bridge`.
- Built, but not tested on hardware yet: `canbridge_g473`, `usbcan_iso`, `usbcanfd_lin`, `canbridge_g473_lin`.
- `usbcanfd_dual_bridge` and `canbridge_g473_lin` are larger than 64 KB: clear the option byte **DBANK** (single bank mode) in STM32CubeProgrammer before flashing.

**CAN bridge for USBCANFD DUAL:** cut a CAN bus, put the adapter in between, and watch both halves: [app_cannectivity_bridge](https://github.com/AlekseyMamontov/Zephyr_projects/tree/main/app_cannectivity_bridge).

### Thanks

Many thanks to [Henrik Brix Andersen](https://github.com/henrikbrixandersen), the author of CANnectivity, for including my boards **usbcan_iso**, **usbcanfd_solo**, **usbcanfd_dual** and **canbridge_g473** in his project ([#291](https://github.com/CANnectivity/cannectivity/pull/291)), and for all his work on CANnectivity and on CAN in Zephyr.

At the moment, the most stable firmware in terms of error handling and overall performance is Elmue's Candlelight 2.5.
https://github.com/Elmue/CANable-2.5-firmware-Slcan-and-Candlelight

CANable-2.5-firmware and CANnectivity flash firmware : https://github.com/AlekseyMamontov/USBCANFD_for_CANnectivity/tree/main/flash


Zephyr RTOS 4.5.0
-----------

The CANnectivity project is built on the Zephyr RTOS (https://www.zephyrproject.org). Over the years, Zephyr has evolved into a polished and stable ecosystem; thanks to its DeviceTree architecture, porting projects to new MCUs or platforms requires minimal effort.

The  **usbcan_iso**,  **usbcanfd_solo**,  **usbcanfd_dual**  and **canbridge_g473** boards are now officially supported upstream in the Zephyr repository. This full DeviceTree integration makes it easy to develop your own firmware from scratch or modify existing projects like CANnectivity.
https://github.com/zephyrproject-rtos/zephyr/tree/main/boards/canmodule





INSTALL Ubuntu 24.04
--------------------
<pre>
 
  sudo apt update
 
  apt list --upgradable
 
  sudo apt install python3-pip python3-venv
 
   python3 -m venv .venv
   
   source .venv/bin/activate
   
   pip install --user -U west
   pip install -r zephyr/scripts/requirements.txt
 
 west init -m https://github.com/CANnectivity/cannectivity --mr main my-workspace
 
(or fork  west init -m https://github.com/AlekseyMamontov/cannectivity --mr main my-workspace)
 
 cd my-workspace
 
west update

export ZEPHYR_TOOLCHAIN_VARIANT=gnuarmemb

export GNUARMEMB_TOOLCHAIN_PATH=/usr


</pre>

..


**USB CAN ISO**  

<img src="https://github.com/AlekseyMamontov/CANnectivity-CANFD-adapters/blob/main/img/standart072.png" width="200" alt="CANnectivity F072 can-module.com">

<pre>west build -p -b usbcan_iso  cannectivity/app/ -- -DFILE_SUFFIX=release</pre>

**USB CAN FD SOLO  (1 ch)**     

<img src="https://github.com/AlekseyMamontov/CANnectivity-CANFD-adapters/blob/main/img/G431_2.png" width="500" alt="CANnectivity g431 can-module.com">

<pre>west build -p -b usbcanfd_solo  cannectivity/app/ -- -DFILE_SUFFIX=release</pre>




**USB CAN FD DUAL  (2ch)**   

<img src="https://github.com/AlekseyMamontov/CANnectivity-CANFD-adapters/blob/main/img/G473.png" width="500" alt="CANnectivity g473 can-module.com">

<pre>
west build -p -b usbcanfd_dual  cannectivity/app/ -- -DFILE_SUFFIX=release
 </pre>



**CANBRIDGE G473 (3 ch)** 

<img src="https://github.com/AlekseyMamontov/CANnectivity-CANFD-adapters/blob/main/img/CanBridge.png" width="500" alt="CANnectivity g473 can-module.com">

<pre>
 west build -p -b canbridge_g473  cannectivity/app/ -- -DFILE_SUFFIX=release
</pre>


**USBCANFDLIN + LIN**

<img width="500" alt="image" src="https://github.com/user-attachments/assets/846bdfb7-d076-4e13-a542-ea0fc5bde8e3" />

 project https://github.com/AlekseyMamontov/Zephyr_projects/tree/main/app_cannectivity_lin
 
<pre>
Composite USB device, VID:PID 1d50:606f
 ├─ IF0  gs_usb   (vendor, protocol 0xFF)  CAN FD   -> Linux gs_usb / candle_api
 ├─ IF1  lin_usb  (vendor, protocol 0x01)  LIN      -> CANgaroo LindeApiDriver
 └─      DFU runtime (from CANnectivity)
</pre>




***Linux terminal*** (example usbcanfd dual)

<pre> uname -r </pre>
***if linux kernel < 6.15***
<pre>
 sudo modprobe gs_usb
 echo "1209 ca01" | sudo tee /sys/bus/usb/drivers/gs_usb/new_id
</pre>


<pre>sudo ip link show</pre>

<pre>
32: can0: <NOARP,ECHO> mtu 16 qdisc noop state DOWN mode DEFAULT group default qlen 10
    link/can 
33: can1: <NOARP,ECHO> mtu 16 qdisc noop state DOWN mode DEFAULT group default qlen 10
    link/can 
</pre>

***CAN  500kb  fdata 5Mb*** 
<pre>
sudo ip link set can0 up type can bitrate 500000 dbitrate 5000000 fd on
sudo ip link set can1 up type can bitrate 500000 dbitrate 5000000 fd on
</pre>

***CAN  500kb  fdata 8Mb*** 
<pre>
sudo ip link set can0 up type can bitrate 500000 dbitrate 8000000 fd on
</pre>


<pre>sudo ip link show</pre>

<pre>
32: can0: <NOARP,UP,LOWER_UP,ECHO> mtu 72 qdisc pfifo_fast state UP mode DEFAULT group default qlen 10
    link/can 
33: can1: <NOARP,UP,LOWER_UP,ECHO> mtu 72 qdisc pfifo_fast state UP mode DEFAULT group default qlen 10
    link/can 
</pre>

***Test: generation CANFD packet***
<pre> cangen can0 -f   </pre>
<pre> cangen can1 -f   </pre>


***Force bind gs_usb driver via udev for kernels < 6.15*** 
<pre>
echo 'ACTION=="add", SUBSYSTEM=="usb", ATTRS{idVendor}=="1209", ATTRS{idProduct}=="ca01", RUN+="/sbin/modprobe gs_usb", RUN+="/bin/sh -c \"echo 1209 ca01 > /sys/bus/usb/drivers/gs_usb/new_id\""' | sudo tee /etc/udev/rules.d/99-cannectivity.rules
</pre>

<img width="400" src="https://github.com/user-attachments/assets/a508788d-5727-4ed4-b45b-816edb9ab047" />



----------------------------
can-module.com
--------------------------

<img src="https://github.com/AlekseyMamontov/CANnectivity-_CANFD-_adapters/blob/main/img/Too_adapters2.jpeg" width="400" alt="USBCANFD 2ch adapter can-module.com">

***3D-printable enclosures for USBCAN ISO adapter (freecad, stl, bambulab)***

3D_box_usbcan_iso.zip

***3D-printable enclosures for CAN FD adapters (SOLO & DUAL) (freecad, stl, bambulab)***

3DBox_for_adaptersSOLO_DUAL.zip

<img src="https://github.com/AlekseyMamontov/CANnectivity-CANFD-adapters/blob/main/img/Box_CANFD_DUAL_adapter.jpg" width="300" alt="3D-printable enclosures for CAN FD adapters">
<img src="https://github.com/AlekseyMamontov/CANnectivity-CANFD-adapters/blob/main/img/Box_CANFD_DUAL_adapter2.jpg" width="300" alt="3D-printable enclosures for CAN FD adapters">

***3D-printable enclosure for USBCANFD DUAL with M3 screws and heat-set inserts (freecad, step, stl, bambulab)***

Light pipes for the RX/TX LEDs, reset button plunger, removable 120 Ω jumper holders and two-colour labels. Built from a FreeCAD Python script.

[3D_box_usbcanfd_dual_m3_nut](3D/3D_box_usbcanfd_dual_m3_nut/)

<img width="400" alt="image" src="https://github.com/user-attachments/assets/58d945d1-ccf6-4a38-b505-efcdcb247cb3" />






*CAN Bus Software Overview* 



# SocketCAN, can-utils

<img width="50"  alt="image" src="https://github.com/user-attachments/assets/4599cf1c-6836-4b64-87ad-56a6bc628432" />

https://www.kernel.org/doc/html/latest/networking/can.html

https://github.com/linux-can



# <img src="https://github.com/Schildkroet/CANgaroo/raw/master/src/assets/cangaroo.png" width="48" height="48"> CANgaroo ( Windows, Linux)

Schildkroet (https://github.com/Schildkroet/CANgaroo)

This CANgaroo version 0.7 works correctly with CANnectivity CAN FD and Candlelight 2.5 FD multichannel adapters using the gs_usb protocol in Windows.

<img width="500"  alt="image" src="https://github.com/user-attachments/assets/8da40527-1ded-48d2-a7d4-de4685cd5034" />


**Many thanks to [Schildkroet](https://github.com/Schildkroet)** for supporting and developing CANgaroo. He has done a great deal to move this project forward. Thanks to him, open source now has LIN bus support in CANgaroo, presented the way it should be, and my CAN and CAN FD + LIN adapters work with it. Thank you once again!





Jayachandran Dharuman (https://github.com/OpenAutoDiagLabs/cangaroo)

<img width="500"  alt="image" src="https://github.com/user-attachments/assets/581d26fd-8e25-40ec-a364-900e12229ea9" />

Wikilift (https://github.com/wikilift/CANgaroo

<img width="500"  alt="image" src="https://github.com/user-attachments/assets/f8424309-0d9e-4b3b-a7cb-6bd4fdba01cb" />


# ECU HUD Hacker (Windows, CANdlelight2.5)

https://netcult.ch/elmue/HUD%20ECU%20Hacker/

<img width="500" alt="image" src="https://github.com/user-attachments/assets/ba4be45a-cd73-4e79-9abd-2cc564fae645" />

<img width="500" alt="image" src="https://github.com/user-attachments/assets/e723940d-6808-453c-aa06-46e05f34be2f" />

* firmware 

https://github.com/Elmue/CANable-2.5-firmware-Slcan-and-Candlelight



#  SavvyCAN

<img width="500"  alt="image" src="https://github.com/user-attachments/assets/b4a26fa0-ea29-4713-bd0c-ee2b131f507d" />

https://github.com/collin80/SavvyCAN


# <img width="200"  alt="image" src="https://github.com/user-attachments/assets/7878c9a6-fd5d-461f-a3a0-53f5431f9938" />  

https://www.wireshark.org/tools/

<img width="600" alt="image" src="https://github.com/user-attachments/assets/4ab0cf8e-a04c-4f79-9e5e-7fb9f0894ae9" />


# CAN Analyzer (Linux, macOS)

https://github.com/phnahes/can-bus-analyzer

<img width="500"  alt="image" src="https://github.com/user-attachments/assets/09a1846d-35a9-4b4b-a970-f32ae07cef1d" />


<img width="500"  alt="image" src="https://github.com/user-attachments/assets/c630a2d3-ac7f-4b76-a1b5-97889007edbf" />



# RealDash  Digital Dashboard & Telemetry (Linux,Win,Android)

<img width="500"  alt="image" src="https://github.com/user-attachments/assets/d621807a-9b7b-4202-b0ef-62c2955145db" />

https://github.com/janimm/RealDash-extras

https://forum.realdash.net/t/linux-version-info-and-install-instructions/1098




# 🖥️ RCAN Tools

https://rcantools.com/index.html  
Proprietary commercial software (not open source). SocketCAN native with CAN FD support.

# CANopen 

https://github.com/CANopenNode

https://github.com/CANopenNode/CANopenEditor

https://github.com/CANopenNode/CanOpenSTM32

https://github.com/CANopenTerm/CANopenTerm

https://github.com/robincornelius/CanOpenMonitor

# python-can
 
https://github.com/canopen-python/canopen

https://github.com/hardbyte/python-can

https://github.com/cantools/cantools

https://github.com/Chanchaldhiman/CANviz


# QT can-bus-api

https://www.qt.io/blog/qt-can-bus-api-extensions

https://canpie.github.io/

# more info 
https://github.com/iDoka/awesome-canbus?tab=readme-ov-file#arm


