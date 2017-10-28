# Setting Up CP/M Plus on a SASI Disk
MMS CP/M Plus uses a "magic sector" area on SASI disks to configure CP/M disks, partitions, and parameters. This area is located at SASI sector 0 and is (at most) 12 CP/M records long (1536 bytes total). This area contains SASI drive parameters, that describe the physical drive characteristics, as well as the MMS partition table and CP/M DPBs for each partition. This area also contains "preboot" code, to ascertain which partition is to be booted and then access the boot tracks of that partition. This "magic sector" must be created in order for MMS CP/M to use the SASI drive, however it is only setup once (since typically changing it would cause the loss of data on the disk). Each partition can be booted, and the boot images changed, without affecting the magic sector area.

The best way to setup SASI disks is to use DEFSASI3.COM. This program guides you through creating the magic sector area, as well as performing basic functions to test and format the SASI controller and drives. In addition, it will create a compatible (minimal) CP/M Plus module for use with the drive configuration. Once all these operations have been performed, then boot images may be created and written to the partitions.

### Notes for Z67-IDE ###
There is a problem with DEFASASI3 when used on multiple LUNs and very large disks, such as the Z67-IDE 128M drives. When DEFSASI3 builds the initial partition table, it consumes all 9 partitions before completing the first LUN, and does not create any partitions for other LUNs. There does not appear to be any way to create partitions for the other LUN(s). Using "+" to add a partition always uses the currently selected LUN. Still working on how to get past that.

DEFSASI3 has hard-coded the maximum LUN for XEBEC vs. "other" controllers, but the KOYADO Z67-IDE has the same limit as XEBEC but will be recognized as "other". It is up to the user to avoid adding more than 2 LUNs to the Z67-IDE, in fact this controller should always have exactly 2 LUNs.

While the Z67-IDE may allow different sizes of compact flash (CF) cards installed, the exposed SASI drive is always 128M. Therefor, DEFSASI3.DAT defines only one drive for the Z67-IDE. The selector switches on the Z67-IDE allow manual selection of the 128M chunk (logical drive) to be used.

### Setup Steps ###
TODO: Steps...