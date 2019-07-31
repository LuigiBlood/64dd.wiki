## *.d64 format
Master disk output format of the official N64 SDK produced with n64mdisk.

 * Offset 0x000: System Data (Equivalent to LBA 0 / 2)
 * Offset 0x100: Disk ID (Equivalent to LBA 14 / 15)
 * Offset 0x1E8: Disk Destination Code
 * Offset 0x200:
   * User ROM Area _(Padded with 0xFF to fit the exact LBA byte size)_
   * User RAM Area _(Padded with 0xFF to fit the exact LBA byte size)_

### Details
**Note that all disk formatting specific data is zeroed out** and that everything before the user data is padded with 0x00. The only supplied system data are the disk type, Initial load block amount, IPL Load Address, and LBA boundaries. See System Area page for more information.

This master disk file being as small as possible also means **all unnecessary data are not present** unlike a fully dumped disk.

**Therefore, to find the User RAM Area, you have to calculate the size of the User ROM Area using the supplied ROM Area LBA End information in the System Data at offset 0xE0.**

### Disk Destination Code
These are all Destination Codes recognized by n64mdisk.

 * 00 = JAPAN
 * 01 = NOA
 * 02 = EUROPE
 * 03 = EUROPE (NOTH)
 * 06 = EUROPE (FRANCE)
 * 07 = HOLLAND
 * 08 = SPAIN
 * 09 = GERMANY
 * 0A = ITARY
 * 0B = CHINA
 * 0D = KOREA
 * 0F = CANADA
 * 10 = BRAZIL
 * 11 = AUSTRALIA

## *.ndd format
Contains all User Data that the SDK can get, including System Area. (not physical order dump)