# Getting CP/M Plus Running The First Time
A minimal CP/M 3 system disk contains the loader (on boot tracks), system image CPM3.SYS, and CCP.COM (the command shell).

The loader consists of a bootstrap module for the desired disk, the CP/M 3 loader program and (simplified) CP/M 2.2 BDOS and MMS BIOS, and a simplified MMS disk driver module. The The CP/M 3 loader (et al.) is provided in the file CPM3LDR.REL. Bootstrap modules are LDRBxxx.REL, where "xxx" indicates the type of disk. Note that there is a separate bootstrap module for 5.25" MMS 77316 disks vs. 8". Loader disk driver modules are LDRxxx.REL. The complete loader image file, LDRxxx.COM, is typically created by:
```
LINK LDRxxx=CPM3LDR,LDRxxx,LDRBxxx[OC,NR]
```

CPM3.SYS is the complete CP/M 3 system image, created by GENCPM.COM. See [[Customizing MMS CP/M Plus|CustomCpm3]] for more detail on creating this image.

CCP.COM is the Console Command Processor (command shell) distributed by DRI (or the modified version provided here).

Normally, an existing CP/M 2.2 system is required in order to create a bootable image for CP/M 3. This is typically done on floppy disk initially, and then transferred to a hard disk. COPYSYS.COM, which will run on both CP/M 2.2 and CP/M 3, is used to copy the boot loader image from a file or existing CP/M 3 boot disk to the boot tracks of the target disk. Then, CCP.COM and CPM3.SYS are copied to the floppy. This is the minimum content required to boot, although such a system is very limited. Depending on the number and model of floppy drives available, such a system may be inconvenient to run as well.

While some pre-built system images exist for certain configurations, your system will almost certainly require customization. Getting a minimal system running first is usually necessary, as many of the configuration utilities require CP/M 3.

An archived image of an original MMS CP/M Plus distribution exists at <http://sebhc.lesbird.com/software/CPM/mms_cpm3.zip>. This contains the IMD images for five MMS-format DD SS 5.25" floppies. Disk 1 is bootable on a Z37 controller. However, this requires software to create a floppy image from an IMD file. **TBD: links to help on that.** System requirements: Heath/Zenith 89/90 computer with the MMS 77318 128K RAM board and the Z37 controller with (at least) one drive.

Another method of getting started is to use a serial port file transfer utility to copy the necessary files onto a CP/M 2.2 system and then build and initialize a bootable floppy. Another method of accessing the files is to use CP/NET. However, that requires an operational CP/NET configuration running on CP/M 2.2.

Some modern hardware, such as Norberto's [[Z67 IDE+|http://koyado.com/Heathkit/Z67-IDE-plus.html]], allows initialization of a CP/M disk image from a host (modern) computer. For these cases, it may be possible to obtain a pre-built SASI disk image and initialize a partition with it directly. A few such images are stored here.  **TODO: Instructions to initialize a Z67-IDE partition**

It is also possible to use a virtual H89 to create disk images that can be transferred to legacy media (or things like the Z67-IDE+). The images stored here were created that way.