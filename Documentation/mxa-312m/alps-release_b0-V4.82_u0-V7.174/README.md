# Android 16 for ADLINK MXA-312M

## Contents
```
1. Hardware Details
2. Software Details
3. Package structure
4. Flashing the image and booting
   4.1. Host Preparation & SP Flash Tool Setup
   4.2. Flashing Android Image
5. Peripheral testing
   5.1   HDMI
   5.2   USB type A ports
   5.3   Storage
   5.3.1 UFS Storage
   5.3.2 USB Storage
   5.3.3 SD-card Storage
   5.4.1 UART0 - Console
   5.4.2 UART1 - RS232
   5.4.3 UART2 - RS232
   5.4.4 UART2 - RS485
   5.5.  GPIO on FM board
   5.6.  SPI
   5.7.  RTC
   5.8   TPM
   5.9.  Wifi
   5.10  BT
   5.11. ETHERNET
   5.12  Camera 
```

## 1 Hardware Details

- MXA-312M Development board with power cable
- Linux host with a USB port (Ubuntu 20.04 or newer)
- Male to Male USB  flashing cable.
- Stable internet connection.

## 2 Software Details

- Software (Versions used in this documentation are listed below)
- Ubuntu 20.04
- Android 16 OS
- Flash Tool - SP_Flash_Tool_Selector_exe_Linux_v1.2444.00.100

## 3 Package structure

```
|---Android16-MTK-Genio_520_720_MXA-312M-v1.0.0.2
    |--- android images
    |--- README.md
```



## 4 Flashing the Image and Booting

### 4.1 Host Preparation & SP Flash Tool Setup
* Follow instructions on the MediaTek website to prepare the Host PC (Linux) for the flashing process (setting up udev USB device rules):
  https://genio.mediatek.com/doc/iot-yocto/latest/sw/yocto/get-started/env-setup/flash-env-linux.html#usb-device-rules

* Download the required Flash Tool from [Download SP-Flash-Tool](https://hq0epm0west0us0storage.blob.core.windows.net/$web/public/SMARC/LEC-1200/Tools/SP_Flash_Tool_Selector_exe_Linux_v1.2444.00.100.zip).
* Extract the contents of the downloaded “SP*Flash_Tool_Selector_exe_Linux*.zip” file into your preferred directory.

* Extract the archive and launch **SPFlashToolV6**:
  ```shell
  $ tar -xJvf SP_Flash_Tool_Selector_exe_Linux_v1.2444.00.100.tar.xz
  $ cd SP_Flash_Tool_Selector_exe_Linux_v1.2444.00.100/SP_Flash_Tool_V6
  $ ./SPFlashToolV6
  ```

### 4.2 Flashing Android Image

### Prerequisites

- The target device MXA-312M and power cable, Male to Male USB  flashing cable.
- For MXA312M, the boot switch must be **0011** on the target device.
- The Linux host must be Ubuntu 20.04 or later. 
- Download & extract release image   `Android16-MTK-Genio_520_720_MXA-312M-v1.0.0.2` 

1. Launch the SP Flash tool : `./SPFlashtoolV6.sh`

2. Click **"choose"** and pick the `flash.xml` file from:
   `<extracted_android_image>/download_agent/flash.xml`

   Path Download-XML File:  ` <Andorid release folder>/download_agent/flash.xml` 
   Example : Android16-MTK-Genio_520_720_MXA-312M-v1.0.0.1/download_agent/flash.xml

3. Select **"Format All + Download"** in the flashing option dropdown.

4. Check **"Auto Reboot"** to allow the board to automatically boot the flashed image after completion.

5. Click **"Download"** to start the flashing process.

![Image Selection and Flashing](assets/image-selection-and-flashing.png)

5. Connect MXA312M and host machine using Male to Male USB and click the Download button in the flash tool.
6. Press the Reset button, or power cycle the target MXA312M flash will start.
7. Once flash completes Download OK will prompt

![Flashing Complete](assets/Aflashing-complete.png)

The board will automatically reboot and boot the downloaded Android image.


## 5 Peripheral testing

### 1.1 HDMI

 - Connect the Display ports to HDMI port on board DSI-HDMI port 
 - Check display on HDMI panel .
 - If there is no display on the HDMI monitor, wake the screen using the mouse or keyboard. Once the screen wakes up, unlock it by pressing Enter on the keyboard or using the mouse.
   
   Lock screen :

![max312M-Lockscreen](assets/max312M-Lockscreen.jpeg)



Home Screen :


![mxa312-hdmi-home](assets/mxa312-hdmi-home.jpeg)



![HDMI_I_II](assets/HDMI_I_II.jpeg)

### 1.2 USB 

*  USB 2.0 type A ports are validated.

* Mouse keyboard connected using USB hub on USB 2.0

### 1.3 Storage
### 1.3.1 UFS Storage

![UFS-Storage](assets/UFS-Storage.png)

### 1.3.2 USB-Storage

* Using UI we can detect the USB   in storage.
  setting ->Storage Manager-> (Drop down select USB)
  ![USB-Storage](assets/USB-Storage.png)
  
* Device can also be accessed from Android GUI.

### 1.3.3 SD Card -Storage

  * Using UI we can detect the SD card in storage.
    setting ->Storage Manager-> (Drop down select SD card)
    
    

![Storage-SD-card](assets/Storage-SD-card.png)

### 1.4.1 UART0 - Console

 - Install minicom and using USB-TTL Serial cable 
 - Connect TX and RX pins
 - Console Settings : 921600 8N1

* Connect UART cable to CN2902 expansion connector to get android boot logs.
* Console UART works at TTL level. Use TTL compatible USB Serial adapter to get logs.

Pin connection:

| Pin  | Function |
| :--: | :------: |
|  3   | UART RX  |
|  2   | UART TX  |
|  1   |   GND    |


### 1.4.2 UART1 - RS232

 Connect RS232 compatible UART cable to CN3101 expansion connector.

 Pin connection:

| Pin  | Function |
| :--: | :------: |
|  6   | UART RX  |
|  5   | UART TX  |
|  4   |   GND    |

#### UART Tx Test
* Open minicom, 115200 baudrate with no hardware flow control setting.
* Run the below commands from adb shell to transmit data to Minicom.
   ```
   $ stty -F /dev/ttyS1 115200 cs8 -cstopb -parenb
   $ echo 'ADLINK' > /dev/ttyS1
   ```
   'ADLINK' string will be displayed in minicom

#### UART Rx Test
* Run below command in adb shell
   ```
   $ cat /dev/ttyS1
   ```
   Type some data and press enter in Minicom.
   The data will be received in serial console.

### 1.4.3 UART2 -RS232

 Connect RS232 compatible UART cable to CN3501 expansion connector.

 Pin connection:

| Pin  | Function |
| :--: | :------: |
|  9   | UART RX  |
|  10  | UART TX  |
|  3   |   GND    |

#### UART Tx Test

* Open minicom, 115200 baudrate with no hardware flow control setting.

* Run the below commands from adb shell to transmit data to Minicom.

  ```
  $ stty -F /dev/ttyS2 115200 cs8 -cstopb -parenb
  $ echo 'ADLINK' > /dev/ttyS2
  ```

  'ADLINK' string will be displayed in minicom

#### UART Rx Test

* Run below command in adb shell

  ```
  $ cat /dev/ttyS2
  ```

  Type some data and press enter in Minicom.
  The data will be received in serial console.

### 1.4.4 UART3 - RS485

Connect RS485 compatible UART cable to CN3201 expansion connector(DB9-RS485).

Pin connection:

| Pin  | Function |
| ---- | -------- |
| 6    | B-       |
| 5    | A+       |
| 4    | GND      |

#### RS485 Tx Test


- Open minicom, 115200 baudrate with no hardware flow control setting.

- Run the below commands from adb shell to transmit data to Minicom.

  ```
  $ stty -F /dev/ttyS3 115200 cs8 -cstopb -parenb
  $ echo 'ADLINK' > /dev/ttyS3
  ```

  'ADLINK' string will be displayed in minicom

#### RS485 Rx Test

- Run below command in adb shell

  ```
  $ cat /dev/ttyS3
  ```

  Type some data and press enter in Minicom. The data will be received in serial console.

### 1.5 GPIO on FM-Board

 FM-Board GPIO 73 75 76 106

GPIO 73:

 - #gpioset gpiochip0 73=1

 - #cat /sys/kernel/debug/pinctrl/10005000.pinctrl-pinctrl_mtk_v2/pins | grep -i "pin 73 " 

   pin 73 (GPIO73) 73:pinctrl_mtk_v2 073: 0111001110

 - #gpioset gpiochip0 73=0

 - #cat /sys/kernel/debug/pinctrl/10005000.pinctrl-pinctrl_mtk_v2/pins | grep -i "pin 73 " 

   pin 73 (GPIO73) 73:pinctrl_mtk_v2 073: 0100001110


GPIO 75:   

 - #gpioset gpiochip0 75=1

 - #cat /sys/kernel/debug/pinctrl/10005000.pinctrl-pinctrl_mtk_v2/pins | grep -i "pin 75 " 

   pin 75 (GPIO75) 75:pinctrl_mtk_v2 075: 0111001110

 - #gpioset gpiochip0 75=0

 - #cat /sys/kernel/debug/pinctrl/10005000.pinctrl-pinctrl_mtk_v2/pins | grep -i "pin 75 " 

   pin 75 (GPIO75) 75:pinctrl_mtk_v2 075: 0100001110

GPIO 76:

 - #gpioset gpiochip0 76=1

 - #cat /sys/kernel/debug/pinctrl/10005000.pinctrl-pinctrl_mtk_v2/pins | grep -i "pin 76 "

   pin 76 (GPIO76) 76:pinctrl_mtk_v2 076: 0111001110

 - #gpioset gpiochip0 76=0

 - #cat /sys/kernel/debug/pinctrl/10005000.pinctrl-pinctrl_mtk_v2/pins | grep -i "pin 76 "

   pin 76 (GPIO76) 76:pinctrl_mtk_v2 076: 0100001110


GPIO 106:

 - #gpioset gpiochip0 106=1

 - #cat /sys/kernel/debug/pinctrl/10005000.pinctrl-pinctrl_mtk_v2/pins | grep -i "pin 106 "

   pin 106 (GPIO106) 106:pinctrl_mtk_v2 106: 0111000110

 - #gpioset gpiochip0 106=0

 - #cat /sys/kernel/debug/pinctrl/10005000.pinctrl-pinctrl_mtk_v2/pins | grep -i "pin 106 "

   pin 106 (GPIO106) 106:pinctrl_mtk_v2 106: 0100000110

   

### 1.6 SPI on expansion connector
 Two instances of SPI are available for user.

 Follow below procedure to perform loop-back test:

#### SPI1 Loopback test
* Connect Pin 19 and 21 in CN1001 connector
* Run below command to send and receive data over SPI1
    ```
    # su
    # cd /data/
    # dd if=/dev/random of=test.bin bs=96 count=1
    # spidevtest -D /dev/spidev0.0 -s 400000 -i test.bin -v
    ```

 #### SPI2 Loopback test
* Connect Pin 27 and 28 in CN1602 connector
* Run below command to send and receive data over SPI2
    ```
    # su
    # cd /data/
    # dd if=/dev/random of=test.bin bs=96 count=1
    # spidevtest -D /dev/spidev2.0 -s 400000 -i test.bin -v
    ```

### 1.7 RTC

* Android will update date/time from internet when connected to network. Date/time settings in android available under:
  Settings -> System -> Date & time-> Automatic date and time
  Then Select Time Zone
  
* Once time is updated, remove network cable and power off the board using UI.
  Wait for some time and power on the board, system will now sync time from RTC.

### 1.8 TPM
Run below command on serial console to  check TPM

```
# eltt2 -gv
```

### 1.9 Wifi 

WiFi supported in Android and functionalities can be realised by using Android Settings.
Settings -> Network&Internet ->Internet->Wi-Fi
User can connect to AP using UI
![WIFI](assets/WIFI.png)

Note :(Ethernet should not be connected to validate WiFi,Since Ethernet take Priority )

### 1.10 BT

BT supported in Android and functionalities can be realised by using Android Settings.

Setting->Connected devices -> Pair new device
Will show Bluetooth devices near & User can connect to BT using UI

![BT](assets/BT.png)

### 1.11 Ethernet

 - eth0  =>  RGMII  - dwmac-mediatek

 - eth1  =>  USB to Ethernet Converter - ax88179

 - Connect one LAN cable to an Ethernet port at a time.

 - Using UI user can browser and validate network.(On Serial console using ifconfig we can check IP addess)

   


### 1.12 Camera

 - Using the Camera app UI, validate camera functionality.

 - Take picture & video using Camera APP

![camera_imx258](assets/camera_imx258.jpeg)
