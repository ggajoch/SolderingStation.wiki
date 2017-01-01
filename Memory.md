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