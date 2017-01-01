Main memory:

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

Work Memory:

	struct{
		targetTemperature
	}

In physical eeprom:

* Memory Version [4 bytes]
    * Empty Indicator [1 byte] (0xFF - empty, 0x00 - formatted)
    * Memory Version [2 bytes] (indicating if version of the memory is suitable for selected firmware)
    * CRC8 [1 byte]