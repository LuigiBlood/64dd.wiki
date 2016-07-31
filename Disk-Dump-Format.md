## *.d64 format
Output format of the official N64 SDK.

 * LBA 0 Sector 0 - System Data (232 bytes padded to 256 with 0x00s)
 * LBA 14 Sector 0 - Disk ID (232 bytes padded to 256 with 0x00s)
 * User Area (ROM and RAM)

## *.ndd format
Contains all User Data that the SDK can get, including System Area. (not physical dump)