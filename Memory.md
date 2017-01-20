Settings:

	struct{
		pidParams struct{
			Kp
			Ki
			Kd
			}
		tipParams struct{
			offset
			gain
			}
		contrast
		backlight
	}

Work:

	struct{
		targetTemperature
	}

In physical eeprom:

* Non-volatile |N * 8 bytes|:
    * Memory Version |2 bytes|
    * Data form struct
    * CRC8 |1 byte| (data form struct + version)
    * Empty bytes (to fit full 8 bytes)
* Volatile (work) memory - using wear leaving:
    * Empty Indicator |1 byte| (0xFF - empty, 0x00 - used)
    * Temperature |2 bytes|
    * CRC8 |1 byte|

Volatile Memory Scan:

1. Start form the end of the memory
2. Search first record with Empty Indicator equal 0x00
3. If found check crc (ok - 4, error - 5)
4. If crc correct save data and index for return and go to 6.
5. If crc not correct - set record's empty indicator to 0xFF and go to 2.
6. Check if none of the other than found in 4. records is marked as not empty, if so - set record's empty indicator to 0xFF
