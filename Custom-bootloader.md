# Description
The custom bootloader is a pre-bootloader that is placed before the original bootloader. Usally it just starts the original bootloader.

# Known problems
If you are loading micropython, it may replace the current wifi configuration. So you may need to put the box into wifi ap mode (press both ears) and reenter your wifi. The AP may be named "mpy-toniebox-RevvoX" with the password "TeamRevvoX".

# Boot selection
If you press and hold the big ear while starting the toniesbox (or while restarting it) the box now should blink green very short once a while (boots from pre_img.bin). _Keep the big ear pressed all the time or the box will leave the bootloader!_ If you press the small ear it should now blink twice (boots from pre_img1.bin), if you press it again it blinks thrice (boot from pre_img2.bin). Again and it starts over. 
**Keep in mind if you boot a defective image, the box may needs to be restarted by replugging the battery. If you try to boot a non existing image it will boot the first one.**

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
### Install bootloader
```
python2 cc.py -p /dev/ttyUSB0 write_file pre_bootloader.bin /sys/mcuimg.bin
```
### Replace micropython
```
python2 cc.py -p /dev/ttyUSB0 write_file micropython.bin /sys/pre-img1.bin
```
### Or as oneliner
```
python2 cc.py -p /dev/ttyUSB0 write_file mcuimg.bin /sys/pre-img.bin write_file pre_bootloader.bin /sys/mcuimg.bin write_file micropython.bin /sys/pre-img1.bin 
```
# Updating
You may connect via ftp to the box if micropython is loaded. Copy over the firmware files to /flash/sys/*.bin. It is normal that you don't see any files. You may replace the bootloader, the firmware or the bootfiles this way.