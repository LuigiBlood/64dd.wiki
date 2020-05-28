**Mario Party is a rebooter game. It loads a portion of code from disk, disables N64 OS and executes it.**

# Technical Details
* The game checks for the following 64DD units:
  * Japanese Retail Unit (Japan & **Europe**)
  * American Retail Unit (USA)
  * Development Unit? (All?) [To be determined]
* The game checks for the following Game Codes:
  * `ELBJ` (Japan)
  * `ELBE` (USA & Europe)
* The game performs the following when a Mario Party Expansion Disk is detected:
  * Load LBA 49 to `80400000`.  
    The format is the following:  
    ```
    LLLLLLLL SSSSSSSS

    LLLLLLLL = LBA Start
    SSSSSSSS = LBA Block Amount
    ```
  * Load \<LBA Block Amount\> starting from \<LBA Start\> to `80400000`.
  * Decrypt and boot the loaded code at `80400000` via LeoBootGame function (`80082890` in US version).
    * **The first 0x100 bytes of the loaded code are encrypted.** See 64ddutils' [_bootcodecrypto.c_](https://github.com/LuigiBlood/64dd/blob/master/64ddutils/bootcodecrypto.c) for the crypto process.
