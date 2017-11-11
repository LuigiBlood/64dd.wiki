## * Commands (ASIC_CMD) *
If the command ends with 0001, a disk is needed.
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
    ASIC_DATA << 0x000T0000 (T = Disk Type, rest is ignored)  
    ASIC_CMD << 0x000B0001

- Request Status  
    ASIC_CMD << 0x000C0000  
    ASIC_DATA >> 0xSSSS0000 (SSSS = Status)  
    Bitmask & Sense Code:
    - `00010000` Self-Diagnostic Error (DIAGNOSTIC_FAILURE - Error 02)
    - `00020000` Not Good Servo Information Read (NO_REFERENCE_POSITION_FOUND - Error 24)
    - `00040000` Not Good Index Gap (DRIVE_NOT_READY - Error 01)
    - `00080000` Timeout (NO_SEEK_COMPLETE - Error 21)
    - `00100000` Undefined Command (DEVICE_COMMUNICATION_FAILURE - Error 41)
    - `00200000` Data out of range (INCOMPATIBLE_MEDIUM - Error 11)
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
                 0x00030000 (???)

- Read Calibration Data  
    ASIC_DATA << 0xOO00000 (OO = Offset)  
    ASIC_CMD << 0x001C0000  
    ASIC_DATA >> 0xOODD0000 (OO = Offset, DD = Data)

- Write Calibration Data  
    ASIC_DATA << 0xOODD0000 (OO = Offset, DD = Data)  
    ASIC_CMD << 0x001D0000  
    ASIC_DATA >> 0x00000000