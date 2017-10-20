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
- HASH buffers are assigned from bank 2 when SELDSK is first called on a given drive. Floppies allocate based on the maximum directory entries listed above. SASI non-removable partitions allocate based on the DPB DRM field.
  - If the requested hash space is not available, the drive will have hashing disabled.
  - Because HASH buffers are allocated when SELDSK is called, consumption of HASH space will change depending on the order in which drives are initially accessed.
  - A request for a large HASH may fail, but subsequent smaller requests may succeed. So the order of access of drives does not necessarily dictate availability of HASH for a drive.

If a system supports inter-bank moves (such as done by MEM512K), then the data and directory buffers could be moved to any other bank. Currently, this requires modifying MBIOS3 (in the future this should be handled by the MEMxxx modules).

HASH buffers are currently limited to bank 2. However, this could even be extended to more banks, if available (according to @nbnk). This may require multiple pools to avoid wasted space.

The ALV and CSV buffers, especially for SASI disks, could be dynamically allocated at SELDSK time also. This allocation must use Bank 0 (or common memory) as it's heap. This requires knowing the end of the CCP storage area and the beginning of the BDOS (values are known to BIOS).

Both dynamic allocation schemes require sensible handling of "out of memory" conditions. Hashing can be turned off, but CSV and ALV are required. Theoretically, the disk could be made R/O if no CSV existed (and DPB modified), but if no ALV can be allocated then the disk must be disabled (true?).

One significant restriction on SASI partitions is the number of directory entries. Only removable disks are affected by the CSV limitation. Relaxing the ALV limitations means that smaller block sizes could be used (yielding less wasted space), and/or larger partitions allowed. The Z67-IDE+ presents 128M "SASI" disks, which currently require at least 4 partitions at 16K block size.

DEFSASI3 enforces these limits, but the directory size for non-removable disks is a soft limit (warning but not a restriction). The ALV limitation of 2048 blocks is a hard limit. When these limits become relaxed, DEFSASI3 will need to be recompiled with new values. It might be a good idea to try and abstract these limits such that a recompile is not necessary to change them - and even make them adapt dynamically to the system being used.