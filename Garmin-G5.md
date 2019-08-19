# The Garmin G5 electronic flight instrument

the [Garmin G5](https://buy.garmin.com/en-US/US/p/570665) is a great flight instrument that is cappable of showing a couple of information on one single display.

<img src="https://github.com/joeherwig/portable-sim-panels/blob/master/public/standardgauges/Garmin-G5.svg" width="50%"/>

- Attitude (artificial Horizon)
  - Pitch
  - Bank
- PLANE HEADING DEGREES MAGNETIC
- Altitude
- Indicated Air Speed (IAS)
- Groundspeed (GS)
- Barometric Pressure
- Indicated Altitude
- Vertical Speed
- Turn and slip indicator
- NAV1 Glideslope (GSI)
- NAV1 Course Deviation Indicator (CDI)
- AUTOPILOT HEADING LOCK
- AUTOPILOT HEADING LOCK DIRECTION
- AUTOPILOT ALTITUDE LOCK
- AUTOPILOT ALTITUDE

<<<<<<< HEAD
# index.html - code
The Code to be added to the index.html is just:
```
<object id="Garmin-G5" data="../../standardgauges/Garmin-G5.svg" type="image/svg+xml"></object>
```
=======
# Configuration
within the [config.json](config.json) you can configure the speed indicators using the following parameters
```
  "AIRSPEED_INDICATED": {
    "whitebarstart": 56,
    "whitebarend": 122,
    "greenbarstart": 58,
    "greenbarend": 230,
    "yellowbarstart": 230,
    "yellowbarend": 290,
    "marker": {
      "fe": 120,
      "ge": 140,
      "vne": 290,
      "r": 290,
      "x": 100,
      "y": 135,
      "cc": 145,
      "aprf": 95,
      "aprc": 105
    }
  }
```
With this parameters you can set the colored ranges and markers being shown on your IAS-bar so that you have the corresponding hints always available without the need of remembering each aircraft speed.
>>>>>>> 5c2e345e69c75d567e79b3a31ddbe4e34bdbd76d
