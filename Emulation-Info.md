What's coming up in this page are mostly advices from me on how to do GOOD 64DD emulation.

Basics:
 * **PI DMAs must not be instant for the main 64DD driver library (libleo) to work properly and therefore running ANY official game.**
 * **CIC and IPL3 data (0x40 to 0x1000) in the 64DD IPL ROM is different from the rest** and requires the following checksum seed:  
`0xDD` for Japanese IPL (CIC 8303 / 8401), and `0xDE` for American IPL.
 * **LBA 12 (Cylinder Track 6 Head 0)** read must be treated in a way that it would do a read error when it is a retail disk, and a successful read when it is a development disk.
 * **There are special cases for disk image formats**, please read the [[Disk Image Formats]] page and keep these in mind:
   * **For .ndd Disk Image Format**: It is possible to detect a retail / development disk because of the sector size for the main system data being different in between. Because it is a repeated pattern, it can be detected easily.
   * **For MAME Disk Image Format**: This uses really few calculations because of the blocks being in physical order. The ordering makes it really hard for modding, so this is not a popular format. The same retail / development disk detection pattern can be used here.
   * **For .d64 Master Disk Images**: Because there's no disk formatting data included, the emulator must add it by itself. It is not possible to detect retail or development purposes.
     * The LBA area boundaries must be used for RAM Area content and prevent read access to unformatted blocks.

Suggestions:
 * **Make it so we can change disks DURING gameplay.** There's even a bit that tells the disk might have changed on the 64DD I/O.
   * Some games uses this to copy files between games, like F-Zero X Expansion Kit that actually has Mario Artist data in it, you need to run Mario Artist Paint Studio, THEN change the disk to access the pictures.
   * **The implementation in Project64 was done in this way:**
     * The games checks if the disk was ejected first by polling the ASIC_STATUS register, so the disk present bit is set to 0.
     * Then after polling the Status register 50 times, set disk present bit and disk changed bit to 1 together. The swapped disk should be detected properly.
     * It is possible to use a timer for this, but this has been reliable for every game.
 * **I also suggest to make a seperate file for the RAM area.** I'm not too keen on replacing data on the actual dump data.
   * Not to mention that you can then just legally send the RAM area alone for custom content. Should be cool enough.
 * **Retail Japan, Retail US and Development Disk Drives must be handled seperately.** Also Disk Drive region detection may infinite loop if the expected region is wrong, without a message. This may get confusing for users.
   * We could auto-select the retail drive region, but it could also depend on the disk image.