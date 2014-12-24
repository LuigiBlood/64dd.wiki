## *.d64 format
 * LBA 0 Sector 0 - System Data (232 bytes padded to 256 with 0x00s)
 * LBA 14 Sector 0 - Disk ID (232 bytes padded to 256 with 0x00s)
 * User Area (ROM and RAM)

(Current dumps does not follow this format as LBA 0 & 14 are missing.)