# Gear-indicator
The gear-indicator is used for retractable-gear-aircraft.
the three items for 
- GEAR_LEFT_POSITION
- GEAR_CENTER_POSITION
- GEAR_RIGHT_POSITION

are able to distinguish between 
- retracted: <img src="img/Gear-Indicator_retracted.png" width="100px">
- traveling: <img src="img/Gear-Indicator_traveling.png" width="100px">
- extended: <img src="img/Gear-Indicator_extended.png" width="100px">

<img src="https://github.com/joeherwig/portable-sim-panels/blob/master/public/standardgauges/gear-indicator.svg" width="50%">

# index.html - code
The Code to be added to the index.html is just:
```
<object id="GEAR_INDICATOR" data="../../standardgauges/gear-indicator.svg" type="image/svg+xml">
```