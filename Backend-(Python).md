# General
The backend is split between two functional parts.
* __Transfer__: Scripts which transfer Commands/Arguments to/from the Backend
* __Execution__: Scripts to execute the command on the Tables LED-Matrix

# Modules 
## General
### Main.py
Main.py runs constanly in the background, it checks __/python/.exchange__ for new commands from __Transfer scripts__ that need to be executet. When a command got executed it deletes the executed command from the file.

## Transfer
### getPixelValue.py
### setPixel.py
### setAllPixel.py
### setAnimation.py
### setRunningMagazine.py

## Execution
### animations.py
Available functions:
* colorWipe(strip, color, wait_ms=50)
* theaterChase(strip, color, wait_ms=50, iterations=10)
* wheel(pos)
* rainbow(strip, wait_ms=20, iterations=1)
* rainbowCycle(strip, wait_ms=20, iterations=5)
* theaterChaseRainbow(strip, wait_ms=50)

### validData.py
Available functions:
* isHex(number)
* isInt(number)
* strLengthIs(str,size)
* isSupportedByRunningMagazine(str)

