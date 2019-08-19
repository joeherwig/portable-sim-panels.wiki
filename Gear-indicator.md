# Gear-indicator
The gear-indicator is used for retractable-gear-aircraft.
the three items for 
- GEAR_LEFT_POSITION
- GEAR_CENTER_POSITION
- GEAR_RIGHT_POSITION

are able to distinguish between 
- retracted: <img src="https://raw.githubusercontent.com/wiki/joeherwig/portable-sim-panels/img/Gear-indicator_retracted.png" width="100px">
- traveling: <img src="https://raw.githubusercontent.com/wiki/joeherwig/portable-sim-panels/img/Gear-indicator_traveling.png" width="100px">
- extended: <img src="https://raw.githubusercontent.com/wiki/joeherwig/portable-sim-panels/img/Gear-indicator_extended.png" width="100px">

# index.html - code
The Code to be added to the index.html is just:
```
<object id="GEAR_INDICATOR" data="../../standardgauges/gear-indicator.svg" type="image/svg+xml">
```