## * Commands (ASIC_CMD) *
If the commands ends with 0001, a disk is needed.
It's actually ignored by the 64DD, but it's there.

Notice also that when each command are done, MECHA_INT is issued.

`<<` : Send data to register.  
`>>` : Returned data.

- No operation  
    ASIC_CMD << 0x00000000

- Seek (Read)  
    ASIC_DATA << 0xHTTT0000 (Replace TTT with Track number; H with Head number [0-1])  
    ASIC_CMD << 0x00010001

- Seek (Write)  
    ASIC_DATA << 0xHTTT0000 (Replace TTT with Track number; H with Head number [0-1])  
    ASIC_CMD << 0x00020001

- Recalibration (?)  
    ASIC_CMD << 0x00030001

- Sleep  
    ASIC_CMD << 0x00040000

- Start  
    ASIC_CMD << 0x00050001

- Set Standby Delay  
    ASIC_DATA << 0x00SS0000 (Replace SS with seconds)  
    ASIC_CMD << 0x00060000

- Set Sleep Delay  
    ASIC_DATA << 0x00SS0000 (Replace SS with seconds)  
    ASIC_CMD << 0x00070000

- Clear Disk Change flag  
    ASIC_CMD << 0x00080000

- Clear Reset & Disk Change flag  
    ASIC_CMD << 0x00090000

- Read ASIC version  
    ASIC_CMD << 0x000A0000  
    ASIC_DATA >> 0x????0000

- Set Disk Type  
    ASIC_DATA << 0xTTTT0000 (TTTT = Disk Type)  
    ASIC_CMD << 0x000B0001

- Request Status  
    ASIC_CMD << 0x000C0000  
    ASIC_DATA >> 0xSSSS0000 (SSSS = Status)  
    Bitmask & Sense Code:
    - `00010000` DIAGNOSTIC_FAILURE
    - `00020000` NO_REFERENCE_POSITION_FOUND
    - `00040000` DRIVE_NOT_READY
    - `00080000` NO_SEEK_COMPLETE
    - `00200000` INCOMPATIBLE_MEDIUM
    - Every other bit does DEVICE_COMMUNICATION_FAILURE sense code.

- Standby  
    ASIC_CMD << 0x000D0000

- Index Lock Retry (?)  
    ASIC_CMD << 0x000E0001

- Set Year/Month Time  
    ASIC_DATA << 0xYYMM0000 (YY = Year, MM = Month, BCD)  
    ASIC_CMD << 0x000F0000

- Set Day/Hour Time  
    ASIC_DATA << 0xDDHH0000 (DD = Day, HH = Hour, BCD)  
    ASIC_CMD << 0x00100000

- Set Minute/Second Time  
    ASIC_DATA << 0xMMSS0000 (MM = Minute, SS = Second, BCD)  
    ASIC_CMD << 0x00110000

- Get Year/Month Time  
    ASIC_CMD << 0x00120000  
    ASIC_DATA >> 0xYYMM0000 (YY = Year, MM = Month, BCD)

- Get Day/Hour Time  
    ASIC_CMD << 0x00130000  
    ASIC_DATA >> 0xDDHH0000 (DD = Day, HH = Hour, BCD)

- Get Minute/Second Time  
    ASIC_CMD << 0x00140000  
    ASIC_DATA >> 0xMMSS0000 (MM = Minute, SS = Second, BCD)

- Set LED Timer  
    ASIC_DATA << 0xIIOO0000 (II = LED-ON Time, OO = LED-OFF Time)  
    ASIC_CMD << 0x00150000

- Feature Inquiry  
    ASIC_CMD << 0x001B0000  
    ASIC_DATA >> 0x00010000 (if LEO_MOTOR_BREAK is supported)  
                 0x00000000 (if LEO_MOTOR_BREAK is NOT supported)