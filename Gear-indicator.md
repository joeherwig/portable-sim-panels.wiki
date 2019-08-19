# Gear-indicator
The gear-indicator is used for retractable-gear-aircraft.
the three items for 
- GEAR_LEFT
- GEAR_CENTER
- GEAR_RIGHT

are able to distinguish between 
- retracted (empty circle)
- traveling (orange filled circle)
- extended (green filled circle)

<img src="https://github.com/joeherwig/portable-sim-panels/blob/master/public/standardgauges/gear-indicator.svg" width="50%">

# index.html - code
The Code to be added to the index.html is just:
```
<object id="GEAR_INDICATOR" data="../../standardgauges/gear-indicator.svg" type="image/svg+xml">
```