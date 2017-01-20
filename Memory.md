	struct Settings {
		struct pidParams {
			float Kp
			float Ki
			float Kd
		}
		struct tipParams {
			float offset
			float gain
		}
		float contrast
		float backlight
	}

	struct WorkingSpace {
		uint16 targetTemperature
	}


In physical eeprom (from low address/beggining of memory):

* Non-volatile |N * 8 bytes|:
    * Memory Version |2 bytes|
    * Data form struct |28 bytes|
    * CRC8 (calculated over version + data form struct) |1 byte|
    * Padding to 8 bytes |1 byte|
* Volatile (work) memory - using wear leaving:
    * Empty Indicator |1 byte| (0xFF - empty, 0x00 - used)
    * Temperature |2 bytes| (encoded 1 LSB = 1 centigrade)
    * CRC8 (calculated over indicator + temperature) |1 byte|

Volatile Memory Scan:

1. Find **last used** memory cell
2. Check CRC, in case of fail mark this cell as **empty** and start over
3. Discard (mark as **empty**) all other memory cells
4. Read all memory and check for consistency, in case of fail stop execution and inform user about **memory fail**