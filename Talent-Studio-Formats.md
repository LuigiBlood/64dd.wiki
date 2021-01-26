# TSTLT (Talent Studio TaLenT)
    0x00000 - Thumbnail (RGBA16 24x24)
    0x00480 - Header
        0x00 - u32   - Checksum (every byte starting from 0x484)
        0x04 - u32   - Always 0x0000015E
        0x08 - char* - "TSTLT01"
        0x10 - u16   - Unknown
        0x12 - u16   - Unknown
        0x14 - u32   - File Size
        0x18 - u32   - Unknown
        0x1C - u32   - Size of Head Segment
        0x20 - u32   - Size of Body Segment
        0x24 - u32   - Unknown
        0x28 - u32   - Size of Head Segment
        0x2C - u32   - Unknown
    0x004B0 - Face (RGBA16 64x94 Textures)
        0x0000 - Face
        0x2F00 - Face without Makeup
        0x5E00 - Face Skin
    0x12E78 - Audio Data (0x3800 bytes, Signed 8-bit PCM 14000 Hz)
    0x16680 - Talent Information (Shift-JIS)
        0x000 - u8[21] - Name
        0x015 - u8[21] - Job
        0x02A - u8     - Male (0) or Female (1)
        0x02B - u8     - Gender
        0x02C - u8     - Birthday Digit 1 & 2 (Nibbles)
        0x02D - u8     - Birthday Digit 3 & 4 (Nibbles)
        0x02E - u16    - Age Digit 1 & 2 & 3 (Nibbles)
        0x030 - u8[21] - Catchphrase
        0x045 - u8[41] - Free Space 1
        0x06E - u8[41] - Free Space 2
        0x097 - u8[41] - Free Space 3
        0x0C0 - u8[41] - Free Space 4
    0x16770 - Head Segment
        0x0000 - Helmet Patterns (32x32)
        0x1800 - Hat Patterns (32x32)
        0x3000 - Pattern (32x32)
        0x3800 - Pattern (32x32)
    0x????? - Body Segment (After Head Segment)