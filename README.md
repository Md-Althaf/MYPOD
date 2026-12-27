# MYPODS 
MYPODS is a handheld Music Player , which u can listen music via Bluetooth or play from SD card and control Songs , listen music via headphone jack , Also Get songs meta data on the display .

## Why i made this ?
I made this so i can use my old wired headphones and try to make a mp3 player / Ipod . Giving Apple a competition .

# Connection schematic
![Connections](Images/image.png)

# 3D Model
![alt text](Images/3dimage2.png)

# Library Used 
![Libraries](Images/image-2.png)

 AudioTools - It transfer Audio smoothly from one place to another.
 BluetoothA2DPSink - It makes ESP32 as High-Quality Audio Receiver.
 Audio - It is like a music player software.         
 SPI - SPI communication Highway
 SD - The File Eplorer
 Adafruit_GFX -  Adafruit art studio
 Adafruit_ST7789 - The screen Translator


## Bill of Materials (BOM)

| Item # | Component Name | Source Link | Unit Price (INR) | Qty | Total Price (INR) |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **1** | ESP32 WROOM WiFi+BLE IoT NodeMCU Board | [Buy Here](https://makerbazar.in/products/esp32-wroom-wifi-ble-bluetooth-iot-node-mcu-board?variant=48251050164464) | ₹445.00 | 1 | ₹445.00 |
| **2** | Generic 103450 3.7V 2000mAh LiPo Battery | [Buy Here](https://makerbazar.in/products/generic-103450-3-7-v-2000mah-lipo-battery-single-cell-lithium-polymer-battery?variant=48251156660464) | ₹349.00 | 2 | ₹698.00 |
| **3** | Adafruit TLV320DAC3100 I2S DAC | [Buy Here](https://robu.in/product/adafruit-tlv320dac3100-i2s-dac-with-headphone-and-speaker-out/?gad_source=1&gad_campaignid=20387462343&gbraid=0AAAAADvLFWcqcBL92trGzK0l9Dft3qY7O&gclid=CjwKCAjwgO7RBhBKEiwAZNP85r8pzqenhEXElQWtvn0gMJjzMv-ZIkIvNCvBqmeGRp7hlRWa9zWwoxoCeCYQAvD_BwE) | ₹1,099.00 | 1 | ₹1,099.00 |
| **4** | DIY Power Supply Charger Module 5V 1A/2A | [Buy Here](https://makerbazar.in/products/diy-power-supply-charger-module-5v-1a-2a-for-mobile-backup-battery-pack?variant=48251014414576) | ₹60.00 | 1 | ₹60.00 |
| **5** | Tactile Push Button | [Buy Here](https://makerbazar.in/products/tactile-push-button?variant=45858433007856) | ₹45.00 | 1 | ₹45.00 |
| **6** | Tactile Push Button Switch Cap | [Buy Here](https://makerbazar.in/products/tactile-push-button-switch-cap?variant=46785064960240) | ₹30.00 | 1 | ₹30.00 |
| | **Project Grand Total** | | | | **₹2,377.00** |

### Build Image
Well everything works already But I accidentally burned by Display so I use Serial monitor 
for now as display its working and added images of the Mypods case and everything too and also I can't use the thing on the inside case as I have to connect the esp32 with mobile and the case is compact as well as I have to permanently fix the middle partition but I can't do it now I have to replace the display .
The video shows the working of the Mypods on breadboard.
Video link :
https://youtu.be/aC8ZZ1NS-GM?si=PXH9S4fBb4PsK444

![Mypod Case](Images/RvMypod.jpg)
![Mypod Case](Images/TopvMypod.jpg)
![Mypod Case](Images/LvMypod.jpg)

![Mypod Case](Images/Mpimg03.jpg)
![Mypod Case](Images/Mpbackimg.jpg)
![Mypod Case](Images/Mpbackc.jpg)
**Everything works Everything Fits Just display died**
