goal: measure performance of a kite by collecting altitude, windspeed and maybe GPS; transmitting that via LoRa to a base station. Should be light and cheap

# Hardware

## Questions

 - Is BMP388 Chip select active high or active low?
 - Is microSD SPI interface CS active high or active low?
 - How can I measure battery voltage
 - Crystal capacitance ??
 - pins for https://learn.adafruit.com/adafruit-si5351-clock-generator-breakout/overview and WSPR

## Inspiration:

 - [Dragino LoRaWAN GPS Tracker LGT-92](https://www.aliexpress.com/store/product/LoRaWAN-GPS-Tracker-with-9-axis-accelerometer-LGT92/1390863_32966773282.html?spm=2114.12010608.0.0.5e7e5faaqfLx9J)
 - [TTGO T Beam](https://www.aliexpress.com/item/TTGO-T-Beam-ESP32-433-868-915Mhz-WiFi-Wireless-bluetooth-Module-ESP-32-GPS-NEO-6M/32923301991.html?spm=2114.search0604.3.55.18c4563bkgZqdB&ws_ab_test=searchweb0_0,searchweb201602_10_10065_10068_10130_10547_319_10059_10884_317_10548_10887_10696_321_322_10084_453_10083_454_10103_10618_10307_537_536,searchweb201603_6,ppcSwitch_0&algo_expid=6ed42228-747d-45dd-9b50-403776e5b3be-7&algo_pvid=6ed42228-747d-45dd-9b50-403776e5b3be)
 - [Feather M0 Lora](https://www.adafruit.com/product/3179) + [Feather GPS Wing](https://www.adafruit.com/product/3133) ($100)

[feather m0 lora schematic](https://cdn-learn.adafruit.com/assets/assets/000/032/914/original/feather_schem.png?1465421956)

## MCU

ATSAMD21G18A-AUT

[datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/SAMD21-Family-DataSheet-DS40001882D.pdf#page=1163&zoom=auto,-205,709)

Section 42: schematic checklist (pg 1163) 

[Digikey](https://www.digikey.ca/product-detail/en/microchip-technology/ATSAMD21G18A-AUT/ATSAMD21G18A-AUTCT-ND/4878879)

*example designs*
 - [Arduino Nano Zero](https://hackaday.io/project/18469-arduino-nano-zero) [schematic](https://cdn.hackaday.io/images/1397591479818191987.JPG)
 - [SAMD21 LoRa Development Board with GPS](https://hackaday.io/project/165646-samd21-lora-development-board-with-gps) [schematic](https://cdn.hackaday.io/images/2448181558207593000.png)
 - trinket m0 [schematic](https://cdn-learn.adafruit.com/assets/assets/000/045/723/original/adafruit_products_schem.png?1503525048)
 - feather m0 LoRa [schematic](https://cdn-learn.adafruit.com/assets/assets/000/032/914/original/feather_schem.png?1465421956)

## Power

Mostly "inspired" by the adafruit feather

Voltage regulator: LP2985 3.3V 150mA, [digikey](https://www.digikey.ca/product-detail/en/LP2985-33DBVR/296-18476-1-ND/809911/?itemSeq=294345010), [datasheet](http://www.ti.com/lit/ds/symlink/lp2985.pdf)

Battery Charging PMIC: MCP73831 4.2V [digikey](https://www.digikey.ca/product-detail/en/microchip-technology/MCP73831T-2ACI-OT/MCP73831T-2ACI-OTCT-ND/1979802), [datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/20001984g.pdf)


## BMP388

[Digikey](https://www.digikey.ca/product-detail/en/bosch-sensortec/BMP388/828-1079-1-ND/8322640)

[datasheet](https://ae-bst.resource.bosch.com/media/_tech/media/datasheets/BST-BMP388-DS001.pdf)

[handling and mounting instructions, including note on waterproofing](https://ae-bst.resource.bosch.com/media/_tech/media/application_notes/BST-BMP380-HS000.pdf)

## GPS

[Sparkfun GPS buying guide](https://www.sparkfun.com/pages/GPS_Guide)

MTK3339 [Adafruit $30 USD](https://www.adafruit.com/product/790), [AliExpress $16](https://www.aliexpress.com/item/FGPMMOPA6H-utilizes-the-MediaTek-new-generation-GPS-Chipset-MT3339/623742154.html)


SIM28 [Aliexpress $5](https://www.aliexpress.com/item/Original-GPS-module-SIM28-L1-frequency-GPS-module-SMT-type-and-Time-to-First-Fix-TTFF/32824420564.html?spm=2114.search0604.3.1.b20334d2Wz312g&ws_ab_test=searchweb0_0,searchweb201602_10_10065_10068_10130_10547_319_10059_10884_317_10548_10887_10696_321_322_10084_453_10083_454_10103_10618_10307_537_536,searchweb201603_6,ppcSwitch_0&algo_expid=4931c1fa-c9a6-4e78-b07c-0e1aebab3942-0&algo_pvid=4931c1fa-c9a6-4e78-b07c-0e1aebab3942)

NEO-6M [Ali Express $3.50](https://www.aliexpress.com/item/WAVGAT-GY-NEO6MV2-New-NEO-6M-GPS-Module-NEO6MV2-with-Flight-Control-EEPROM-MWC-APM2-5/32836015224.html?spm=2114.10010108.1000013.4.8d401215dIRl7t&gps-id=pcDetailBottomMoreThisSeller&scm=1007.13339.99734.0&scm_id=1007.13339.99734.0&scm-url=1007.13339.99734.0&pvid=501fe778-aa7f-4bc3-a657-f2c16f810031), [Ebay in Canada $15](https://www.ebay.ca/itm/NEO-6M-GPS-Module-EEPROM-for-APM-2-5-flight-controller-Arduino-and-RPI-CB-994/254105360829?hash=item3b29dc19bd:g:LNkAAOSwKEhcsqqP), [Amazon Prime $23](https://www.amazon.ca/Robojax-U-blox-NEO-6M-Module-Antenna/dp/B073MFYL8B/ref=sr_1_3?keywords=neo-6m&qid=1556328400&refinements=p_85%3A5690392011&rnid=5690384011&rps=1&s=gateway&sr=8-3). Full PCB, maybe hard to mount

MAX-M8Q [Digikey $32](https://www.digikey.ca/product-detail/en/MAX-M8Q-0/672-1003-1-ND/6150666?utm_campaign=buynow&WT.z_cid=ref_octopart_dkc_buynow&utm_medium=aggregator&curr=cad&site=us&utm_source=octopart)

## LoRa

[SAM R34](https://www.digikey.ca/en/product-highlight/m/microchip-technology/sam-r34-xplained-pro-evaluation-kit) BGA package LoRa + ARM core on a chip. Cost $9

RFM95 is a comman LoRa module. [Seeed $7](https://www.seeedstudio.com/RFM95-Ultra-long-Range-Transceiver-Module-LoRa-Module-support-868M-frequency-p-2807.html), [aliexpress $5](https://www.aliexpress.com/item/RFM95-RFM95-wireless-transceiver-module-LoRa-spread-spectrum-communication-868MHz-915MHz-SX1276-16-16mm-8000m/32811523237.html?spm=2114.search0604.3.1.3ff03febBtGuJ6&ws_ab_test=searchweb0_0,searchweb201602_10_10065_10068_10130_10547_319_10059_10884_317_10548_10887_10696_321_322_10084_453_10083_454_10103_10618_10307_537_536,searchweb201603_6,ppcSwitch_0&algo_expid=40b7486c-913b-4412-a273-36ed09156db9-0&algo_pvid=40b7486c-913b-4412-a273-36ed09156db9), [digikey $10](https://www.digikey.ca/products/en/rf-if-and-rfid/rf-transceiver-modules/872?k=RFM95). Used in Feather Lora I think

[footprint](https://github.com/benwis/SparkFun-Kicad-Libraries)

Software: [RadioHead](http://www.airspayce.com/mikem/arduino/RadioHead/classRH__RF95.html#details) [docs](http://www.airspayce.com/mikem/arduino/RadioHead/classRH__RF95.html#a274c170acdb53f55fd45445ab7f51889)

## SD Card

[selected "datasheet"](https://www.molex.com/pdm_docs/sd/5031821852_sd.pdf), [digikey part](https://www.digikey.ca/product-detail/en/5031821852/WM12834CT-ND/5823232/?itemSeq=294349909)

## Windspeed

Options:

 1. Build my own anemometer
 1. Use cheap amazon anemometer
 1. [Modern Devices heated wire](https://moderndevice.com/product/wind-sensor-rev-p/)

# Software

[Pin definitions](https://hackaday.io/project/8007-hack/log/41354-docs-how-the-variant-system-works-on-arduino-zero-boards)

[How to use SERCOM from arduino](https://learn.adafruit.com/using-atsamd21-sercom-to-add-more-spi-i2c-serial-ports/overview)