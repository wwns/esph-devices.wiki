##  OTA 
### Needed files.

1. [![Latest](https://img.shields.io/github/v/tag/wwns/esph_ota?color=blue&label=last+release)](https://github.com/wwns/esph_ota/releases)
2. [blank_config.bin](https://github.com/wwns/file/raw/master/file%20to%20flash/blank_config.bin)
3. [rboot.bin](https://github.com/wwns/file/raw/master/file%20to%20flash/rboot.bin)

## Without OTA
### Needed files.

1. [![Latest](https://img.shields.io/github/v/tag/wwns/esph?color=blue&label=last+release)](https://github.com/wwns/esph/releases)
2. [blank_config.bin](https://github.com/wwns/file/raw/master/file%20to%20flash/blank_config.bin)
3. [rboot.bin](https://github.com/wwns/file/raw/master/file%20to%20flash/rboot.bin)
 
### ESP Tools:

[Esptool Installation](https://github.com/espressif/esptool)   

[[First steps macos users:]] |
------------------------------|
Open terminal: |
`ls /dev/cu.* | --we check, USB to serial.` |
`user@MacBook-Pro-user ~ % ls /dev/cu.* ` |


Example result: |
|-----------------|
`/dev/cu.Bluetooth-Incoming-Port  /dev/cu.SLAB_USBtoUART /dev/cu.usbserial-0001` |
`replace  xx.XX_XXX >> cu.SLAB_USBtoUART ` |


Reading, erasing and writing: | 
----------------------------------- |
`esptool.py -p /dev/xx.XX_XXX flash_id - flash size` |
`esptool.py -p /dev/xx.XX_XXX read_flash 0x00000 0x100000 image.bin -read flash size 1M` |
`esptool.py -p /dev/xx.XX_XXX read_flash 0x00000 0x400000 image.bin -read flash size 4M` |
`esptool.py -p /dev/xx.XX_XXX erase_flash -erase flash`
`esptool.py -p /dev/xx.XX_XXX write_flash -fs 1MB -fm dout -ff 40m 0x0 rboot.bin 0x1000 blank_config.bin 0x2000 esphboot.bin -write flash ESPH_OTA` |
`esptool.py -p /dev/xx.XX_XXX write_flash -fs 1MB -fm dout -ff 40m 0x0 rboot.bin 0x1000 blank_config.bin 0x2000 main.bin -write flash ESPH` |

***

