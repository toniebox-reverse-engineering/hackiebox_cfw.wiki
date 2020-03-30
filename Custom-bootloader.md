# Description
The custom bootloader is a pre-bootloader that is placed before the original bootloader. Usally it just starts the original bootloader.

# Known problems
If the box is restarted (by pressing the ears without charger overhead or by going into sleep) tilting and tapping doesn't work anymore. You will need to disconnect restart the box by removing the battery or restarting it in micropython ( machine.reset() ).
Micropython should be able to rewrite the bootloader via ftp but it isn't.

# Boot selection
If you press and hold the big ear while starting the toniesbox (or while restarting it) the box now should blink green very short once a while (boots from pre_img.bin). _Keep the big ear pressed all the time or the box will leave the bootloader!_ If you press the small ear it should now blink twice (boots from pre_img1.bin), if you press it again it blinks thrice (boot from pre_img2.bin). Again and it starts over. 
**Keep in mind if you boot a defective or non existing image, the box may needs to be restarted by replugging the battery**

# Installation
## Backup
Please make a **full file based backup** of your toniebox's flash with [cc3200tool](https://github.com/toniebox-reverse-engineering/cc3200tool).

```
cc3200tool -p /dev/ttyUSB0 read_all_files targetdir/
```

**Attention: Writing files to flash via micropython creates clutter files on the flash. You may have problems to read it with [cc3200tool](https://github.com/toniebox-reverse-engineering/cc3200tool).** This is just a problem with the cc3200 tool!

## Install bootloader
### Get the bootloader
Download the latest version from [here](https://github.com/toniebox-reverse-engineering/micropython/releases). Search for _prebootmgr_
### Move original bootloader
First of all you need to copy you just backuped original mcuimg.bin from your toniebox to a different location where the custom bootloader can run it.
```
python2 cc.py -p /dev/ttyUSB0 write_file mcuimg.bin /sys/pre-img.bin
```
### Replace bootloader
```
python2 cc.py -p /dev/ttyUSB0 write_file micropython.bin /sys/pre-img1.bin
```
### Install micropython
```
python2 cc.py -p /dev/ttyUSB0 write_file pre_bootloader.bin /sys/mcuimg.bin
```