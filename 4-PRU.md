# PRU (programmable real-time unit)

## General Info

The BeagleBone has two PRUs which can be run seperated from the CPUs. Each PRU is capable of using 

## Using the PRU

### Installing the Compiler

Just download the [PRU Code Generation Tools](http://software-dl.ti.com/codegen/non-esd/downloads/download.htm#PRU) and install them by executing the downloaded `.sh`-file.

If you want to use our bundled generation tools, use the following commands to set up the toolchain:

```bash
echo "export PRU_CGT=/usr/share/ti/cgt-pru" >> /~/.bashrc
export PRU_CGT=/usr/share/ti/cgt-pru
cp -r ./pru/demos/pru-software-support-package/include $PRU_CGT/includeSupportPackage
cp ./pru/demos/pru-software-support-package/lib/rpmsg_lib.lib $PRU_CGT/lib
```

### Compiling the Firmware

To compile the firmware, just run this command:

```bash
cd pru/src
make all
```

This will compile the firmwares for both PRUs, copy them to the correct destination (`/lib/firmware`) and (re)start the firmware.

### (Re)Starting the firmware

If you want to start the firmware, the firmware shall be stopped beforehand:

```bash
rmmod pru_rproc -f
```

Now you can start the firmware by running:

```bash
modprobe pru_rproc
```

