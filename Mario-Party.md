**Mario Party is a rebooter game. It loads a portion of code from disk and executes it.**

**A few details:**
* The game is notable for having a European PAL version that supports the Japanese Retail 64DD unit.
* The game checks for the following Disk Game ID:
  * `ELBJ` (Japanese)
  * `ELBE` (USA & Europe)
* The game performs the following when a Mario Party Expansion Disk is detected:
  * Load LBA 49 to `80400000`.
  * Load `*(80400004)` block amount starting from LBA `*(80400000)` to `80400000`.
  * Use LeoBootGame function (`80082890` in US version) to boot the loaded code at `80400000`.
