# Garmin generic ARC

This very simple but versatile gauge can be used to display plenty of values.

# Configuration
Its behaviour is configured within the panel specific config.json.
See the example of the [RealAir Duke Turbine V2](https://github.com/joeherwig/portable-sim-panels/blob/master/public/panels/RealAir%20Duke%20Turbine%20V2/config.json) for the `ENG_1_TORQUE` for instance:

```
  "ENG_1_TORQUE": {
    "label": "TRQ LB/ft",
    "rangemin": 0,
    "rangemax": 2000,
    "calculatedValue": "x /14 * 12",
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

## Properties


<img src="https://github.com/joeherwig/portable-sim-panels/wiki/img/GARMIN_generic_arc_ENG_TRQ.png"/>
<img src="https://github.com/joeherwig/portable-sim-panels/wiki/img/GARMIN_generic_arc_TRIM+FLAPS.png"/>
