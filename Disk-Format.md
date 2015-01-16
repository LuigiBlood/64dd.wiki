## Disk Format
A disk contains **2 heads** (top and bottom), each 8 different zones:  
* Head 0: Zone 0 to 7  
* Head 1: Zone 1 to 8

Those are physical zones, read from the periphery to the center of the disk.

Each zone has a specific number of tracks depending on the head, which **each contains 2 blocks**:  
* Head 0
 * Zone 0: 146 tracks, 292 blocks total (including System Area)
 * Zone 1: 146 tracks, 292 blocks total
 * Zone 2: 137 tracks, 274 blocks total
 * Zone 3: 137 tracks, 274 blocks total
 * Zone 4: 137 tracks, 274 blocks total
 * Zone 5: 137 tracks, 274 blocks total
 * Zone 6: 137 tracks, 274 blocks total
 * Zone 7: 102 tracks, 204 blocks total
* Head 1
 * Zone 1: 146 tracks, 292 blocks total
 * Zone 2: 146 tracks, 292 blocks total
 * Zone 3: 137 tracks, 274 blocks total
 * Zone 4: 137 tracks, 274 blocks total
 * Zone 5: 137 tracks, 274 blocks total
 * Zone 6: 137 tracks, 274 blocks total
 * Zone 7: 137 tracks, 274 blocks total
 * Zone 8: 102 tracks, 204 blocks total

A total of **2158 (0x86E) tracks**, for a total of **4316 (0x10DC) blocks**.

If you add 4 alternate tracks to all of the zones, there's a total of 2222 (0x8AE) tracks = 4444 (0x115C) blocks.

## Sector Size
* Zone 0: 232 bytes
* Zone 1: 216 bytes (-16)
* Zone 2: 208 bytes (- 8)
* Zone 3: 192 bytes (-16)
* Zone 4: 176 bytes (-16)
* Zone 5: 160 bytes (-16)
* Zone 6: 144 bytes (-16)
* Zone 7: 128 bytes (-16)
* Zone 8: 112 bytes (-16)

You can also add up 7 bytes of C1 correction data, which is automatically done by the 64DD hardware, unlike C2 correction which needs to be done by the N64 software.

The number of sectors in each block is **constant**:  
* 85 User Sectors
* 4 C2 Correction Sectors
* 1 Gap Sector

Brings us to a total of **90 sectors**. But usually only 89 is read because the Gap Sector is unnecessary for use.

## Block Size (User Data only)
* Zone 0: 19720 bytes
* Zone 1: 18360 bytes
* Zone 2: 17680 bytes
* Zone 3: 16320 bytes
* Zone 4: 14960 bytes
* Zone 5: 13600 bytes
* Zone 6: 12240 bytes
* Zone 7: 10880 bytes
* Zone 8: 9520 bytes

## Total Disk Size
Total Disk Size including System Data: 64931840 bytes (0x3DEC800).

## Disk Areas and Types
The disk is made of 2 different areas:
* **ROM Area**
 * System Data: Actually hidden by the SDK for access, it contains TOC, Disk ID and other things.
 * User Data (ROM): Contains generic data.
* **RAM Area**
 * User Data (RAM): Contains generic saved data.

**Both ROM and RAM areas have different sizes**, depending on the **Disk Types**, which tells which zones are ROM/RAM:
* Type 0: ROM Zone 0~2 - RAM Zone 3~8
* Type 1: ROM Zone 0~3 - RAM Zone 4~8
* Type 2: ROM Zone 0~4 - RAM Zone 5~8
* Type 3: ROM Zone 0~5 - RAM Zone 6~8
* Type 4: ROM Zone 0~6 - RAM Zone 7~8
* Type 5: ROM Zone 0~7 - RAM Zone 8
* Type 6: ROM Zone 0~8 (ROM ONLY)

### Disk Zone Order
Keep in mind that **the 64DD reads the ROM AREA FIRST no matter what.**  
Let me take an exemple from which order zones are read from Disk Type 0:
* **ROM area**
 * Head 0, Zone 0
 * Head 0, Zone 1
 * Head 0, Zone 2
 * Head 1, Zone 2
 * Head 1, Zone 1
* **RAM area**
 * Head 0, Zone 3
 * Head 0, Zone 4
 * Head 0, Zone 5
 * Head 0, Zone 6
 * Head 0, Zone 7
 * Head 1, Zone 8
 * Head 1, Zone 7
 * Head 1, Zone 6
 * Head 1, Zone 5
 * Head 1, Zone 4
 * Head 1, Zone 3

We know that Type 0 has ROM area using Zones 0-2. On Head 0 it reads from the periphery to the center, while on Head 1 it's the opposite, so it's incrementing on Head 0 and decrementing once on Head 1.

## LBA addressing
Keep in mind that most games uses LBA as an offset to read a block.
However it is not working like you may think it is. Remind you: each tracks are made of 2 blocks, but the way it reads is like this:
* LBA 0: Track 0, Block 0
* LBA 1: Track 0, Block 1
* LBA 2: Track 1, Block 1
* LBA 3: Track 1, Block 0  
[...]

The way to calculate which block is gonna be read is like this:  
`Block = LBA.bit0 XOR LBA.bit1`

And the way to calculate the track based on the LBA:  
`Track = LBA >> 1`

## System Data
* **Retail Disk (Grey)**
 * LBA 0: System Data 1
 * LBA 1: System Data 1
 * LBA 2: [READ ERROR]
 * LBA 3: [READ ERROR]
 * LBA 4: System Data 1 (Slightly different)
 * LBA 5: System Data 1 (Slightly different)
 * LBA 6: System Data 2
 * LBA 7: [READ ERROR]
 * LBA 8: System Data 1
 * LBA 9: System Data 1
 * LBA 10: [READ ERROR]
 * LBA 11: [READ ERROR]
 * LBA 12: False C2 data check (copy protection) [READ ERROR]
 * LBA 13: 00s
 * LBA 14: Disk ID (Spare)
 * LBA 15: Disk ID
 * LBA 16: [READ ERROR]
 * LBA 17: [READ ERROR]
 * LBA 18: [READ ERROR]
 * LBA 19: [READ ERROR]
 * LBA 20: [READ ERROR]
 * LBA 21: [READ ERROR]
 * LBA 22: [READ ERROR]
 * LBA 23: [READ ERROR]
* **Development Disk (Blue)**
 * LBA 0: Fake System Data
 * LBA 1: Fake System Data
 * LBA 2: System Data 1
 * LBA 3: System Data 1
 * LBA 6: System Data 2
 * LBA 8: Fake System Data
 * LBA 9: Fake System Data
 * LBA 10: System Data 1
 * LBA 11: System Data 1
 * LBA 12: False C2 data check (copy protection)?
 * LBA 13: 00s?
 * LBA 14: Disk ID
 * LBA 15: Disk ID?

Other blocks are unknown.

System Data 1:
* 0x00: Country? (32-bit)
* 0x04: Dummy (8-bit)
* 0x05: Disk Type (8-bit)
* 0x06: IPL LBA 0 Number of blocks to load (16-bit)
* 0x1C: IPL RAM Load Address (32-bit)
* 0xE0: ROM Area LBA End (16-bit) [Base LBA = 24]
* 0xE2: RAM Area LBA Start (16-bit) [Base LBA = 24]
* 0xE4: RAM Area LBA End (16-bit) [Base LBA = 24]

**Disk Type:**  
0xUT:  
* U = 0 (Dev Disk), 1 = (Retail Disk)
* T = Disk Type

**False C2 data check:**  
Full of 0xFF, except the last 208 bytes, made of 0x4E. (READ ERROR happens)

**Fake System Data**
Type is always 0, and boot address is not present.