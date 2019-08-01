What's coming up in this page are mostly advices from me on how to do GOOD 64DD emulation.

 * **Make it so we can change disks DURING gameplay.** There's even a bit that tells the disk might have changed on the 64DD I/O.
   * Some games uses this to copy files between games, like F-Zero X Expansion Kit that actually has Mario Artist data in it, you need to run Mario Artist Paint Studio, THEN change the disk to access the pictures.
 * **I also suggest to make a seperate file for the RAM area.** I'm not too keen on replacing data on the actual dump data.
   * Not to mention that you can then just legally send the RAM area alone for custom content. Should be cool enough.
 * **LBA 12 (Cylinder Track 6 Head 0)** read must be treated in a way that it would do a read error when it is a retail disk, and a successful read when it is a development disk.
 * **Retail Japan, Retail US and Development Disk Drives must be handled seperately.** Also Disk Drive region detection may infinite loop if the expected region is wrong, without a message. This may get confusing for users.
   * We could auto-select the retail drive region, but it could also depend on the disk image.
 * **There are special cases for disk image formats**, please read the [[Disk Image Formats]] page and keep these in mind:
   * **For .ndd Disk Image Format**: It is possible to detect a retail / development disk because of the sector size for the main system data being different in between. Because it is a repeated pattern, it can be detected easily.
   * **For MAME Disk Image Format**: This uses really few calculations because of the blocks being in physical order. The ordering makes it really hard for modding, so this is not a popular format. The same retail / development disk detection pattern can be used here.
   * **For .d64 Master Disk Images**: Because there's no disk formatting data included, the emulator must add it by itself. It is not possible to detect retail or development purposes.
     * The LBA area boundaries must be used for RAM Area content and prevent read access to unformatted blocks.