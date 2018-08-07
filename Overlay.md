# DTO (Device Tree Overlays)

## General Info

Device Tree Overlays are used for the configuration of BeagleBone's pins. There are several [predefined Overlays](https://github.com/beagleboard/bb.org-overlays) for different purposes. The BeagleBoom has one single Overlay for both the [Inputs](https://github.com/BeagleBoom/Inputs) and the ADC / PRU.

You can find a great explanation to the structure and usage of DTOs at [Adafruit](https://learn.adafruit.com/introduction-to-the-beaglebone-black-device-tree/device-tree-overlays) or in Derek Molloy's great book "[Exploring BeagleBone: Tools and Techniques for Building with Embedded Linux](http://derekmolloy.ie/exploring-beaglebone-tools-and-techniques-for-building-with-embedded-linux/)".

## Compiling DTOs

The BeagleBone distributions (we assume Debian in this project) already is shipped with the needed DTO-Compiler. To recompile the [`.dts`-file](https://github.com/BeagleBoom/ADCManager/blob/master/pru/overlay/SAMPLER-GPIO.dts), simply run:

```bash
dtc -O dtb -o SAMPLER-GPIO-00A0.dtbo -b 0 -@ SAMPLER-GPIO.dts
```

- -O dtb defines the output format. In this case __d__evice __t__ree __b__inaries. 
- -o is the output filename. 
- -b 0 is used for the CPU selection
- -@ is needed for the dynamic loading of the device tree.

After the compiler finishes, you should copy the `.dtbo`-file to the correct directory:

```bash
cp SAMPLER-GPIO-00A0.dtbo /lib/firmware
```

_(Or simply run the `pru/overlay/build.sh` script )_

## Activating DTOs

We assume that you are using a current Debian image for the BeagleBone. [Thus, loading the overlays as Kernel Overlays is not supported](https://elinux.org/Beagleboard:BeagleBoneBlack_Debian#Where_did_the_slots_file_go.3F). You should load the overlay using the U-Boot infrastructure (you can skip this, if you used our BeagleBoom ready-to-go installation Script):

Edit the following lines in `/boot/uEnv.txt`:

```ini
enable_uboot_overlays=1
[...]
dtb_overlay=/lib/firmware/SAMPLER-GPIO-00A0.dtbo
# disable these capes, we don't need them
disable_uboot_overlay_emmc=1
disable_uboot_overlay_video=1
disable_uboot_overlay_audio=1
disable_uboot_overlay_wireless=1
disable_uboot_overlay_adc=1
```



After rebooting the BeagleBone, the overlay shall be loaded.