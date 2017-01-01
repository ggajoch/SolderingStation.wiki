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
    * Memory Version |4 bytes|
        * Empty Indicator |1 byte| (0xFF - empty, 0x00 - formatted)
        * Memory Version |2 bytes| (indicating if version of the memory is suitable for selected firmware)
        * CRC8 |1 byte| (indicator + version)
    * Settings |N bytes|
        * Data form struct
        * CRC8 |1 byte| (data form struct)
    * Dummy bytes, so data is aligned to 8 bytes page
* Volatile (work) memory - using wear leaving:
    * Empty Indicator |1 byte| (0xFF - empty, 0x00 - used)
    * Temperature |2 bytes|
    * CRC8 |1 byte|

Each read cycle:

Each Settings write cycle:

Each Work write cycle:

