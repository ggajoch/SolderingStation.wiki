Main memory:

	struct{
		memoryType
		backlight
		contrast
		nbOfTips
		tipParams[...] struct{
			name[16]
			p
			i
			d
			offset
			gain
			}
	}

Work Memory:

	struct{
		temperature
		selectedTip
	}