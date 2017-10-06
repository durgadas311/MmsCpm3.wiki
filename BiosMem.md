# BIOS Memory Usage
The BIOS uses the following memory structures and buffers.

- Two 1K data buffers, in common memory. Referenced via @dtacb.
- Two 1K directory buffers, in bank 0. Referenced via @dircb.
- One 1K scratch buffer, in bank 0. Referenced via @scrbf.
- Each disk driver allocates it's own ALV and CSV buffers.
  - MMS 77316 8" Floppy disks allow a maximum of 608 allocation blocks and 256 directory entries.
  - MMS 77316 and Z37 5.25" Floppies allow a maximum of 400 allocation blocks and 256 directory entries.
  - Z17 5.25" Floppies allow a maximum of 188 allocation blocks and 64 directory entries.
  - SASI Partitions are allowed a maximum of 2048 allocation blocks and (for removable disks) 1024 directory entries. This limits a SASI partition size to 32M (using 16K allocation blocks).
- HASH buffers are assigned from bank 2 by dividing the bank into 16 equal sized buffers.
  - This limits all disks, regardless of actual media/driver limitations, to 892 directory entries for MMS 77318 systems (56K banks) and to 764 directory entries for 48K-bank-size systems. **NOTE:** This further limits the directory size for SASI partitions.

If a system supports inter-bank moves (such as done by MEM512K), then the data and directory buffers could be moved to any other bank. Currently, this requires modifying MBIOS3 (in the future this should be handled by the MEMxxx modules).

HASH buffers are currently dynamically allocated at SELDSK time. However, the allocation uses a fixed size which is 1/16 of the bank size (0100h to Common Page). This could be expanded to allow more flexibility and efficiency. This could even be extended to more banks, if available (according to @nbnk). This requires a flexible hash allocation function, called during SELDSK.

The ALV and CSV buffers, especially for SASI disks, could be dynamically allocated at SELDSK time also. This allocation must use Bank 0 (or common memory) as it's heap. This requires knowing the end of the CCP storage area and the beginning of the BDOS.

Both dynamic allocation schemes require sensible handling of "out of memory" conditions. Hashing can be turned off, but CSV and ALV are required. Theoretically, the disk could be made R/O if no CSV existed (and DPB modified), but if no ALV can be allocated then the disk must be disabled (true?).

One significant restriction SASI partitions is the number directory entries. Only removable disks are affected by the CSV limitation, but the HASH limit affects all. And given the typical size of SASI partitions (and their directories), the need for HASH buffers is significant. Clearly, fixing the HASH problem would help a lot. Next would be to relax the ALV limitations so that smaller block sizes could be used (yielding less wasted space), or larger partitions allowed. The Z67-IDE+ presents 128M "SASI" disks, which currently require at least 4 partitions at 16K block size.

DEFSASI3 enforces these limits, but the directory size for non-removable disks is a soft limit (warning but not a restriction). The ALV limitation of 2048 blocks is a hard limit. Even though DEFSASI3 allows larger directories, the affect can be detrimental as it results in overflowing HASH buffers - possibly overrunning the upper TPA. When these limits become relaxed, DEFSASI3 will need to be recompiled with new values. It might be a good idea to try and abstract these limits such that a recompile is not necessary to change them - and even make the adapt to the system being used.