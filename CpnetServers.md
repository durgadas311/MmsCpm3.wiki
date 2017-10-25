Since MP/M servers are rare in modern times, there is JAVA software available to provide the CP/NET Server functionality on a modern computer. For the virtual H89, this software runs as part of the simulation. For real hardware, there must be a communication path between the H89 and the server. The server then runs the JAVA CP/NET Server code and connects to the other end of the "network device". The reference implementation uses Norberto's "USB" add-on (H89-USB-SERIAL or H8-USB) based on the FT245R device, although this code could be adapted to almost any serial port (at reduced speeds). The server connects to the "TTY" device associated with the FT245R USB, and the CP/NET SNIOS on the H89 communicates with the FT245R FIFO. The JAVA Server code allows access to local directories on the host PC, and also allows configuration of remote servers using sockets. The remote servers could also be running an instance of the JAVA CP/NET Server (for sockets), or they could be some other code that simulates CP/NET. Consider the following system:

![](Cpnet.png)

Here we see an H89 connect to a PC via a USB cable, attached to the FT245R on the H89-USB-SERIAL card. The H89 is running the NDOS3 extension to CP/M 3. The PC is running the CpnetSerialServer JAVA application on the associated USB TTY device.

CpnetSerialServer is configured with server 00 to be a local directory containing (at least) one subdirectory (in this example, named "m"). It is also configured with list device 0 set to the Diablo630-to-PostScript emulator, queuing output to a printer. Additional servers could be configured over sockets to similar applications on other PCs.

On the H89, the command `NETWORK P:=M:` will assign the subdirectory "m" on the PC to be drive P: on the H89. At that point, drive P: may be used just like any local drive on the H89 (with a few limitations). Not only may files be copied between the PC and the H89, but this drive may be used as a work disk or temporary drive. It potentially could be used as the system drive, although booting is not currently supported. From the PC, files in CP/NET subdirectories will appear with lower-case names. The contents of the files will be exactly as written by CP/M, though. Also, CP/NET modifies "$$$" strings in filenames for use on the server. If files are added to these subdirectories from the PC, they should be lower case but otherwise adhere to CP/M filename conventions, including the 8+3 file name and type format. Also, the contents of the files should match CP/M expectations, specifically line endings of text files should be CR+LF. The Ctrl-Z EOF character is not needed, though.

In addition, the command `NETWORK LST:=0` could be used to redirect LST: output to printer 0 on server 00. In this example, the server has it's List 0 device attached to the Diablo 630 emulation that produces post-script output. This component can be setup to submit the postscript to a real printer whenever an "end of job" is received. The H89 may use the ENDLIST command to manually trigger end-of-job, if the application does not do that automatically.

Devices not assigned to networked servers are handled normally on the local machine. Networked devices may be unassigned by using commands like `LOCAL P:`. The command `CPNETSTS` or `NETSTAT` will show current assignments:
```
A>netstat

CP/NET Status
=============
Requester ID = 02H
Network Status Byte = 10H
Device status:
  Drive P: = Drive M: on Network Server ID = 00H
  List Device = List #0 on Network Server ID = 00H
A>
```

A configuration file for this example on the server would be:
```
cpnet_tty=/dev/ttyUSB0
cpnet_cid=02
cpnet_server00 = HostFileBdos /home/drmiller/HostFileBdos P
#cpnet_server01 = Socket localhost 31103

hostfilebdos00_lst0 = Diablo630Stream file=out00-0.ps
#diablo630_nogui = true
diablo630_jobend = queue lpr -P printer1 %f
```

Note that "CpnetSerialServer" is actually an extension of the CP/NET Client (Requester) and maps the client node to all known nodes (00-FE) using HostFileBdos and Socket instances. In contrast, "CpnetSocketServer" is a single server node with a single HostFileBdos instance.

CP/NET defines a strictly client-server, request-response, protocol. However, it allows for extensions that could permit client-client communication if both sides agree on a protocol. CpnetSerialServer does not currently support defining client-client connections. In addition, clients would need to accept unsolicited messages, which complicates the CP/NET implementation.

The MMS 77422 "MagNet" network does supply each node with a "map" of the network, which identifies each node's current mode of operation (CP/NET, MP/M, etc.) and could be used to locate peer clients - as well as services. Demo apps were created for the West Coast Computer Fair to showcase this ability.

DRI created a MAIL.COM application, a pre-cursor to modern e-mail, that delivers mail to servers where the other clients must check for it. This still uses a strict client-server request-response protocol (in fact, the mail is simply accessed as files on servers). This actually closely mirrors modern e-mail, as our modern e-mail clients/apps must still contact a server someplace in order to pick up our mail (e.g. your smartphone does not receive e-mail, it contacts gmail.com (etc.) periodically and checks for new mail).