# Overview of CP/NET on CP/M 3
CP/NET on CP/M Plus is implemented using the CP/M Plus RSX facility, allowing a program to reside in the system and trap BDOS calls. In contrast to CP/NET 1.2 (for CP/M 2.2), using an RSX allows for removing the CP/NET code without doing a cold boot (RESET hardware and Boot). In addition, this version of CP/NET implements more BDOS functions, to support CP/M Plus.

The bulk of the CP/NET functionality is the NDOS component. This component traps BDOS calls and selects whether to perform the operations locally (pass-through to BDOS) or on a networked server. For CP/M Plus, this component is called NDOS3. This component is not dependent on any given network hardware.

The network (hardware) dependent parts of CP/NET are contained in the SNIOS component. An SNIOS must exist for each type of network hardware that is supported. Only one SNIOS may be used at a time, although it is conceivable that one could write an SNIOS that supported multiple types of network hardware.

The NDOS3 RSX is built by linking NDOS3 with the desired SNIOS for the network hardware being used. The result of that linking is then turned into an RSX COM file using standard CP/M Plus procedures. In the following example, "xxx" is used to represent some identifier for the network hardware to be used. Code is assumed to be already assembled into REL files.

- LINK NDOS3=NDOS3,SNIOSxxx[OP]
- REN NDOS3.RSX=NDOS3.PRL
- GENCOM NDOS3 [NULL]

The resulting NDOS3.COM command may be used to start CP/NET. Note that this program does not prevent starting multiple instances of CP/NET, which will have unpredictable results. There is also a utility RSXRM that can be used to tell NDOS3 to remove itself, ending a CP/NET session.

The standard CP/NET 1.2 utilities will work with NDOS3. In addition, NTPDATE.COM and NETSTAT.COM are provided for convenience. Some other utilities, such as TR.COM and TPA.COM, may also be useful in CP/NET environments.

NTPDATE is used to set the local time based on a server's time. This program may also be linked with an SNIOS to allow using it when CP/NET is not loaded, or else it may be linked with the stub SNIOS000.REL to limit to use with CP/NET only. Generally, this program would not be used if the local computer contains an RTC. However, NTPDATE may be useful for initially setting the RTC (when battery power was lost) or for periodically synchronizing the local clock with a server.

Since MP/M servers are rare in modern times, there is JAVA software available to provide the CP/NET Server functionality on a modern computer. For the virtual H89, this software runs as part of the simulation. For real hardware, there must be a communication path between the H89 and the server. The server then runs the JAVA CP/NET Server code and connects to the other end of the "network device". The reference implementation uses Norberto's "USB" add-on (H89-USB-SERIAL or H8-USB) based on the FT245R device, although this code could be adapted to almost any serial port (at reduced speeds). The server connects to the "TTY" device associated with the USB, and the CP/NET SNIOS on the H89 communicates with the FT245R FIFO. The JAVA Server code allows access to local directories on the host PC, and also allows configuration of remote servers using sockets. The remote servers could also be running an instance of the JAVA CP/NET Server (for sockets), or they could be some other code that simulates CP/NET. **TODO:** Setup link to information on the JAVA CP/NET servers.