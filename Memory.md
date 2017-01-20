## Higher level structures

Settings - 28 bytes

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

WorkingSpace - 2 bytes

	struct WorkingSpace {
		uint16 targetTemperature
	}

## Memory layout

SettingsLayout - 32 bytes

	struct SettingsLayout {
		uint16 memoryVersion (0x00)
		Settings settings
		uint8 CRC8 (calculated over memoryVersion and settings)
		uint8 padding[1]
	}

WorkingSpaceLayout - 4 bytes

	struct WorkingSpaceLayout {
		uint8 emptyIndicator (0x00 - used, 0xFF - empty)
		WorkingSpace workingSpace
		uint8 CRC8 (calculated over emptyIndicator and workingSpace)
	}


## Memory Scan:

1. Find **last used** memory cell
2. Check CRC, in case of fail mark this cell as **empty** and start over
3. Discard (mark as **empty**) all other memory cells
4. Read all memory and check for consistency, in case of fail stop execution and inform user "memory fail"


## Start-up

1. Invoke memory scan, check for memory consistency
2. If no settings are available, popup info "Connect to PC"
3. Read last cell into RAM memory, if no available write temperature '0' and repeat.


## Write settings memory

1. Only during PC connection, by PC command
2. Heating disabled during process

## Write work memory
1. Mark actual cell as **empty**
2. Check for correct write, if not reboot
3. Increment memory pointer
4. Write new cell

