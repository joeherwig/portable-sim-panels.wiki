# GARMIN generic arc

This very simple but versatile gauge can be used to display plenty of values.

<img src="https://github.com/joeherwig/portable-sim-panels/wiki/img/GARMIN_generic_arc_ENG_TRQ.png"/>
<img src="https://github.com/joeherwig/portable-sim-panels/wiki/img/GARMIN_generic_arc_TRIM+FLAPS.png"/>

# Configuration
Its behaviour is configured within the panel specific config.json.
See the example of the [RealAir Duke Turbine V2](https://github.com/joeherwig/portable-sim-panels/blob/master/public/panels/RealAir%20Duke%20Turbine%20V2/config.json) for the `ENG_1_TORQUE` for instance:

```
  "ENG_1_TORQUE": {
    "label": "TRQ LB/ft",
    "rangemin": 0,
    "rangemax": 2000,
    "calculatedValue": "x * 6 / 7",
    "baseStyle": {
      "rulerwidth": 2,
      "arcMinAngle": -100,
      "arcMaxAngle": 110
    },
    "ranges": [
      {
        "color": "green",
        "minValue": 0,
        "maxValue": 1400,
        "width": 2
      },
      {
        "color": "red",
        "alerttype": "warning",
        "alerttext": "high",
        "minValue": 1450,
        "maxValue": 2000,
        "width": 2,
        "activewidth": 60
      }
    ]
  }
```

See the detailed description of the different configuration parameters at [config.json Description](config.json).

As you can see in those rendered examples the ranges (min-max) and the start and end-angle can be defined per gauge. Also the colors and values for warning and ranges as well as the respective labels.

# Properties
- `label` is displayed above the clear-text value
- `rangemin` defines the lowest numeric value to be displayed. 
- `rangemax` defines the highest numeric value to be displayed. 
- `calculatedValue` offers you the ability to assign a recalculation that is evaluated for each received value.
- `baseStyle.rulerwidth` can be optionally used to set the standard ruler width. (defaults to `2` if not set
- `baseStyle.arcMinAngle` can be optionally used to set the starting angle measured from the 12 'o clock position. Defaults to `-140` if not set explicitly
 - `baseStyle.arcMaxAngle` can be optionally used to set the starting angle measured from the 12 'o clock position. Defaults to `110` if not set explicitly
**Example**: An assigned String with the text `"x * 6 / 7"` equals to the formula
<img src="https://latex.codecogs.com/svg.latex?\Large&space;value=x*\frac{6}{7}" /> and will first replace the `x` with the received value and afterwards evaluate the whole expression, before rendering the calculated value.
- `ranges` define different colored marked ranges on the gauge. As this is an array, you can define multiple ranges per gauge.
  - `color` sets the color of the range-mark
  - `minValue` defines, where the range starts
  - `maxValue` defines, where the range ends
  - `width` defines the thickness of the range to be displayed when the hand is not within the range
  - `activewidth` defines the thickness of the range to be displayed when the hand is within the range. this can be used to bring the pilots attention to specific values. See above example for *TRQ LB/ft (left version)* or *Elev trim*.

# index.html - code
The Code to be added to the index.html is just:
```
<object id="ENG_1_N1_RPM" data="../../standardgauges/Garmin-generic-arc.svg" type="image/svg+xml"></object>
```
