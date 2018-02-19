[UNDER CONSTRUCTION]
# Powerino - a $14 open source/hardware bicycle power meter

<img src="https://github.com/rrrlasse/Powerino/raw/master/Photos/image006.jpg" align="left" height="600">
<img src="https://github.com/rrrlasse/Powerino/raw/master/Photos/shot_2018-02-19_00-53-02.png" height="600">

## Specifications
* Strain gauge based left-only pedal arm power meter
* Only Android phones are supported. Needs Android 4.1 or later, and even very small screen sizes are supported
* Around 17 hours of battery life on one AA NiMH cell
* Around 0.08% precision loss per degree celcius change (tested on Shimano 105), but with fast and simple zero calibration. Auto-correction and/or while-you-bike zero calibration features might come later.
* Precision: No idea. Please contribute.
* Sampling rate: 40 - 100 depending on settings
* File logging of speed (GPS based), watt, torque, RPM and pedal position at full sampling rate

## Buying all the stuff
You will need all the items below. I suggest to verify that their pinouts and descriptions match the schematics in this wiki to avoid confusion.

[HX711 ADC](https://www.ebay.com/itm/HX711-Dual-channel-24-bit-A-D-Conversion-Weighing-Sensor-Module-Metal-Shied/291836080291?hash=item43f2c930a3:g:mXcAAOSwEK9T6bSp). I used this red-colored device that comes with a metal shielding that can be attached to reduce interference. Other versions have their `OUT+` pin named `E+`, rightmost `GND` named `E-`, `D0/RX` named `DT` and `CK/TC` named `SCK` and their positions differ from the schematics. These might also be possible to use.

[HC-05 Bluetooth (1.88 USD)](https://www.ebay.com/itm/HC-05-6-Pin-Wireless-Bluetooth-RF-Transceiver-Module-Serial-RS232-For-Arduino/232412681033?epid=2279729584&hash=item361ce01349:g:1ygAAOSwfIxZaIQ7). There are HC-06 versions too and I'm not sure if these are directly compatible. Make sure a small black round button is present - this is needed if you want to program it to a higher baudrate than 9600 to get a higher sampling rate of the power meter.

[MPU-6050 gyro/accel (1.33 USD)](https://www.ebay.com/itm/MPU-6050-GY-521-6-DOF-Module-3-Axis-Accelerometer-Gyroscope-Module-Arduino/172671513392?hash=item2834063330:g:r~AAAOSwJwpZwNXC). There are numerous gyros that are based on other ICs than MPU-6050 and these are not compatible with the provided Arduino program in this repository.

[Arduino Mini Pro 3.3V (2.01 USD)](https://www.ebay.com/itm/1pc-PRO-MINI-ATMEGE168-Pro-Mini-168-Mini-ATMEGA168-3-3V-8MHz-for-Arduino-New/201411086565?hash=item2ee50948e5:g:NRUAAOSw~gRV1TEw). Note that older versions exist that do not have the same pin layout. Make sure it's a 3.3V version and not 5V, to get better battery life.

[5 * 350 Ohm strain gauges (2.86 USD)](https://www.ebay.com/itm/5pcs-BF350-High-Precision-Resistive-Pressure-Resistance-Steel-Strain-Gauge/192397434768?hash=item2ccbc7df90:g:PzwAAOSwC8FZbbVI). You will only need two, but I suggest to buy five because these cheap gauges are **extremely** brittle and may break. I recommend buying gauges that have wires pre-attached, because the torque that a thicker soldered-on wire can exert will snap off the soldering pad.

[FT232 to upload the Arduino program (1.78 USD)](https://www.ebay.com/itm/FT232RL-3-3V-5-5V-FTDI-USB-to-TTL-Serial-Adapter-Module-for-Arduino-Mini-Port/381374421597?epid=502148532&hash=item58cbafda5d:g:jk8AAOSwrklVMjIp). Many versions have a mini USB port instead of micro USB, just be aware if you don't have a mini USB cable around.

[2 * 10K precision resistors (1.00 USD)](https://www.ebay.com/itm/1W-Metal-Film-Five-Color-Ring-Resistor-1-10K-Ohm-High-Quality-ROHS/362080146098?hash=item544da892b2:m:mVXNz8Of_n-NrPtXHWifhMw). Any other identical pair of precision resistors will also work, but they should be in the range 5K - 20K. A smaller resistance will increase the effects of variances in wire lengths and diameters. A larger resistance will make it more sensitive to moisture and current creep.

You will also need a 3.6V LiIon or LiPo battery, or 3 NiMH batteries in series, or 1-2 NiMH batteries attached to a [3.6V DC boost converter](https://www.ebay.com/itm/BL8530-BL8531-DC-DC-Step-Up-Boost-Module-0-8-3-4V-5V-6V-To-3-6V-Power-Supply/122272975978?hash=item1c78098c6a:m:mf3EDpWkRXA5Q8aOcs8pd3g). One AA NiMH battery inside a hollow crank set will give an OK battery life.

## Assembly
![Schematics](https://github.com/rrrlasse/Powerino/blob/master/paintnet.jpg)
![Assembly](https://github.com/rrrlasse/Powerino/blob/master/Photos/image003.jpg)
![Assembly](https://raw.githubusercontent.com/rrrlasse/Powerino/master/Photos/image004.jpg)

2. Glue one strain gauge on to the top side of a pedal arm and one to the bottom side
2. Upload [this program](https://github.com/rrrlasse/Powerino/tree/master/Arduino) to the Arduino
3. Install [this app](https://github.com/rrrlasse/Powerino/raw/master/Android/app/build/outputs/apk/debug/app-debug.apk) on an Android phone (click the link from the Phone's browser, navigate to the downloaded file and open it).

