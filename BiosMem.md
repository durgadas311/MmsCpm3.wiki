# BIOS Memory Usage
The BIOS uses the following memory structures and buffers.

- Two 1K data buffers, in common memory. Referenced via @dtacb.
- Two 1K directory buffers, in bank 0. Referenced via @dircb.
- One 1K scratch buffer, in bank 0. Referenced via @scrbf.
- Each disk driver allocates it's own ALV and CSV buffers.
  - MMS 77316 8" Floppy disks allow a maximum of 608 allocation blocks and 256 directory entries.
  - MMS 77316 and Z37 5.25" Floppies allow a maximum of 400 allocation blocks and 256 directory entries.
  - Z17 5.25" Floppies allow a maximum of 188 allocation blocks and 64 directory entries.
  - SASI Partitions are allowed a maximum of 2048 allocation blocks and 1024 directory entries. This limits a SASI partition size to 32M (using 16K allocation blocks).
- HASH buffers are assigned from bank 2 by dividing the bank into 16 equal sized buffers.
  - This limits all disks, regardless of actual media/driver limitations, to 892 directory entries for MMS 77318 systems (56K banks) and to 764 directory entries for 48K-bank-size systems. **NOTE:** This further limits the directory size for SASI partitions.

If a system supports inter-bank moves (such as done by MEM512K), then the data and directory buffers could be moved to any other bank. Currently, this requires modifying MBIOS3 (in the future this should be handled by the MEMxxx modules).

HASH buffers are currently dynamically allocated at SELDSK time. However, the allocation uses a fixed size which is 1/16 of the bank size (0100h to Common Page). This could be expanded to allow more flexibility and efficiency. This could even be extended to more banks, if available (according to @nbnk). This requires a flexible hash allocation function, called during SELDSK.

The ALV and CSV buffers, especially for SASI disks, could be dynamically allocated at SELDSK time also. This allocation must use Bank 0 (or common memory) as it's heap. This requires knowing the end of the CCP storage area and the beginning of the BDOS.

Both dynamic allocation schemes require sensible handling of "out of memory" conditions. Hashing can be turned off, but CSV and ALV are required. Theoretically, the disk could be made R/O if no CSV existed (and DPB modified), but if no ALV can be allocated then the disk must be disabled (true?).