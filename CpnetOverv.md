# Overview of CP/NET on CP/M 3
CP/NET on CP/M Plus is implemented using the CP/M Plus RSX facility, allowing a program to reside in the system and trap BDOS calls. In contrast to the CP/NET 1.2 (for CP/M 2.2), using an RSX allows for removing the CP/NET code without doing a cold boot (RESET hardware and Boot). In addition, this version of CP/NET implements more BDOS functions, to support CP/M Plus.

The bulk of the CP/NET functionality is the NDOS component. This component traps BDOS calls and selects whether to perform the operations locally or on a networked server. For CP/M Plus, this component is called NDOS3. This component is not dependent on any given network hardware.

The network (hardware) dependent parts of CP/NET are contained in the SNIOS component. An SNIOS must exist for each type of network hardware that is supported.

The NDOS3 RSX is built by linking NDOS3 with the desired SNIOS for the network hardware being used. The result of that linking is then turned into an RSX COM file using standard CP/M Plus procedures. In the following example, "xxx" is used to represent some identifier for the network hardware to be used. Code is assumed to be already assembled into REL files.

- LINK NDOS3=NDOS3,SNIOSxxx[OP]
- REN NDOS3.RSX=NDOS3.PRL
- GENCOM NDOS3 [NULL]

The resulting NDOS3.COM command may be used to start CP/NET. Note that this program does not prevent starting multiple instances of CP/NET, which will have unpredictable results. There is also a utility RSXRM that can be used to tell NDOS3 to remove itself, ending a CP/NET session.

The standard CP/NET 1.2 utilities will work with NDOS3. In addition, NTPDATE.COM and NETSTAT.COM are provided for convenience. Some other utilities, such as TR.COM and TPA.COM, may also be useful in CP/NET environments.