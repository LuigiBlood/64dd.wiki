# MA2D1 (Mario Artist 2D picture version 1)
Basic 2D Image File

    0x00000 - Thumbnail (RGBA16 24x24)
    0x00480 - Header
        0x00 - Image Type (4 ASCII chars): "RGBA" (RGBA16 image) or "NCMP" (Yay1 compressed RGBA16 image)
        0x04 - X Dimension Size (3 ASCII decimal chars)
        0x07 - Y Dimension Size (3 ASCII decimal chars)
        0x0A - Image Data Size (6 ASCII decimal chars), should be file size - 0x490
    0x00490 - Image Data (see Image Type)

# PSPPM (Paint Studio ParaParaManga)
2D Animation File

    0x00000 - Thumbnail (RGBA16 24x24)
    0x00480 - Header
        0x00 - ?
        0x01 - Amount of Frames
        0x02 - ?
        0x03 - ?
    0x00490 - Image Frame Data (RGBA16 216x202), one image right after another.

# PSSEA (Paint Studio Sea World)
3D World - Sea World Texture Data

    To be documented.

# PSDNS (Paint Studio DiNoSaur)
3D World - Jurassic World Texture Data

    To be documented.

# PSMAS (Paint Studio MArS)
3D World - Planet Mars Texture Data

    To be documented.

