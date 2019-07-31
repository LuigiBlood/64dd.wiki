## *.d64 format
Master disk output format of the official N64 SDK produced with n64mdisk.

 * Offset 0x000: System Data (Equivalent to LBA 0 / 2)
 * Offset 0x100: Disk ID (Equivalent to LBA 14 / 15)
 * Offset 0x1E8: Disk Destination Code (00 = Japan, 01 = USA, 02 = EUROPE)
 * Offset 0x200: User Area (ROM and RAM)

Note that all disk formatting specific data is zeroed out.

## *.ndd format
Contains all User Data that the SDK can get, including System Area. (not physical order dump)