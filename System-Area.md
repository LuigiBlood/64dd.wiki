# System Area Map
* **Retail Disk (Grey) - 232 bytes sector size**
  * LBA 0-1: System Data
  * LBA 2-3: [READ ERROR]
  * LBA 4-5: Initial System Data Formatting
  * LBA 6-7: Unknown Data
  * LBA 8-9: System Data
  * LBA 10-11: [READ ERROR]
  * LBA 12: Development Disk Detection [READ MUST FAIL]
  * LBA 13: 00s
  * LBA 14-15: Disk ID
  * LBA 16-23: [READ ERROR]
* **Development Disk (Blue) - 192 bytes sector size**
  * LBA 0-1: [READ ERROR]
  * LBA 2-3: System Data
  * LBA 4-5: Initial System Data Formatting
  * LBA 6-7: Unknown Data
  * LBA 8-9: [READ ERROR]
  * LBA 10-11: System Data
  * LBA 12: Development Disk Detection [READ MUST SUCCEED]
  * LBA 13: 00s
  * LBA 14-15: Disk ID [232 bytes sector size]
  * LBA 16-23: [READ ERROR] [232 bytes sector size]

_Some of the Read Errors still outputs data similar to the other kind of disk._

## Retail System Data
* 0x00: Region (32-bit)
  * ***E848D316*** - Japanese
  * ***2263EE56*** - USA
* 0x04: Always 0x10 (8-bit)
* 0x05: Disk Type (8-bit)
* 0x06: IPL LBA 0 Number of blocks to load (16-bit)
* 0x08: 8-bit Offsets to list of alternate tracks [Base Offset = 0x20]
  * 0x08: Head 0 Zone 1
  * 0x09: Head 0 Zone 2
  * 0x0A: Head 0 Zone 3
  * 0x0B: Head 0 Zone 4
  * 0x0C: Head 0 Zone 5
  * 0x0D: Head 0 Zone 6
  * 0x0E: Head 0 Zone 7
  * 0x0F: Head 1 Zone 1
  * 0x10: Head 1 Zone 2
  * 0x11: Head 1 Zone 3
  * 0x12: Head 1 Zone 4
  * 0x13: Head 1 Zone 5
  * 0x14: Head 1 Zone 6
  * 0x15: Head 1 Zone 7
  * 0x16: Head 1 Zone 8
* 0x17: Offset to Area Mapping (8-bit) [Base Offset = 0x20] [Usually to 0xE0]
* 0x18: Always 0xFFFFFFFF (32-bit)
* 0x1C: IPL RAM Load Address (32-bit)
* 0x20: Alternate Tracks List (Begins with Head 0 Zone 0)
* 0xE0: ROM Area LBA End (16-bit) [Base LBA = 24]
* 0xE2: RAM Area LBA Start (16-bit) [Base LBA = 24]
* 0xE4: RAM Area LBA End (16-bit) [Base LBA = 24]
* 0xE8: Always 0xFFFF (16-bit)

## Development System Data
* 0x00: Always 0x00000000 (32-bit)
* 0x04: Always 0x10 (8-bit)
* 0x05: Disk Type (8-bit)
* 0x06: IPL LBA 0 Number of blocks to load (16-bit)
* 0x08: 8-bit Offsets to list of alternate tracks [Base Offset = 0x20]
  * 0x08: Head 0 Zone 1
  * 0x09: Head 0 Zone 2
  * 0x0A: Head 0 Zone 3
  * 0x0B: Head 0 Zone 4
  * 0x0C: Head 0 Zone 5
  * 0x0D: Head 0 Zone 6
  * 0x0E: Head 0 Zone 7
  * 0x0F: Head 1 Zone 1
  * 0x10: Head 1 Zone 2
  * 0x11: Head 1 Zone 3
  * 0x12: Head 1 Zone 4
  * 0x13: Head 1 Zone 5
  * 0x14: Head 1 Zone 6
  * 0x15: Head 1 Zone 7
  * 0x16: Head 1 Zone 8
* 0x17: Offset to Area Mapping (8-bit) [Base Offset = 0x20] [Usually non existent]
* 0x18: Always 0xFFFFFFFF (32-bit)
* 0x1C: IPL RAM Load Address (32-bit)
* 0x20: Alternate Tracks List (Begins with Head 0 Zone 0)

**Disk Type:**  
0x1T:  
* T = Disk Type

**Development Disk Detection Check:**  
Full of 0xFF, except the last 208 bytes, made of 0x4E. (READ ERROR happens)  
If read is successful, disk is considered development.

## Disk ID
* 0x00 - Game ID code `[ASCII] (4 bytes)`
* 0x04 - Version `[BCD] (1 byte)`
* 0x05 - Disk Number `[BCD] (1 byte)`
* 0x06 - RAM Use `(1 byte)`
  * `0x00` Does not use MFS
  * `0x01` Does use MFS
* 0x07 - Disk Use `[BCD] (1 byte)`
* 0x08 - Factory Line Number `[BCD] (8 bytes)`
* 0x10 - Production Time `[BCD] (8 bytes)`
* 0x18 - Company Code `[ASCII] (2 bytes)`
* 0x1A - Free Area `(6 bytes)`
