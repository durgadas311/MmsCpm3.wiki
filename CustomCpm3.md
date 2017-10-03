# Customizing MMS CP/M Plus
MMS CP/M Plus uses a modular BIOS, allowing customization for many different hardware configurations. Some modules are also configurable "at runtime" to provide even more flexibility.

Building a custom BIOS requires, at a minimum, the REL files for the modules and core BIOS. The core BIOS components are:
- MBIOS3.REL
- END.REL
- LPTBL.REL
- GETDP.REL
- SCB.REL

A working BIOS requires at least a console driver and a disk driver. For standard hardware, the module CHRIO3.REL will suffice. This supports the standard console serial port (INS8250 UART chip) and also the normal three add-on serial ports (also INS8250-based). Disk driver modules currently include:
- M316'3.REL
- M320'3.REL
- Z37'3.REL
- Z17'3.REL
- RD512K'3.REL

The complete BIOS resides in a file (typically) named BNKBIOS3.SPR. This file actually contains both the banked and resident portions of the code. This file is created using DRI LINK-80 to combine the REL files.
* The first module must be MBIOS3.REL.
* Typically CHRIO3.REL will be second.
* Disk driver modules follow, order is not particularly significant.
* The END.REL modules must immediately follow the last driver module.
* By convention, LPTBL.REL will follow END.REL.
* One banked memory module must be present, matching the memory expansion hardware.
  - MEM318.REL
  - MEMX2H8.REL
  - MEM512K.REL
* One RTC module must be present.
  - NORTC.REL
  - RTC72421.REL
* The GETDP.REL module to provide disk media modes and parameters.
* The SCB.REL module must be last.

LINK-80 options B and OS are also required. As an example, to build the BIOS for a standard system with Z37 controller and MMS 77318 memory, use:

    `LINK BNKBIOS3=MBIOS3,CHRIO3,Z37'3,END,LPTBL,NORTC,MEM318,GETDP,SCB[B,OS]`

Note that LPTBL.REL is typically an empty drive table. This means that the above BNKBIOS3.SPR file is not actually usable since the system will be unable to operate without any disk drives. The file LPTBL.ASM could be modified to pre-define the drive table, and then LPTBL.REL re-generated. Or else SETUP.COM can be used after linking to setup the drive table. Note that, although SETUP will display a viable drive table initially, that table is not saved in BNKBIOS3.SPR unless you hit the update key.

Once BNKBIOS3.SPR is created and configured, it must be combined with the BDOS components to form the system image CPM3.SYS. This is done using GENCPM.COM. GENCPM is a standard (unmodified) DRI utility. It operates with a file GENCPM.DAT (which is created if necessary) to setup your system. With MMS CP/M Plus, none of the buffer management is relegated to GENCPM, so most questions are simply user preferences. However, it is vital that the banked memory settings be correct. Different memory expansions use a different common memory base page. The normal configuration for MMS 77318 is base page E0. All other memory expansions, at present time, use base page C0.

Once CPM3.SYS is created, it must be put on a bootable disk of compatible configuration.