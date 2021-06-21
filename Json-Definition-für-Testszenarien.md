## Beispielhafter Aufbau der Json Datei
```json
{
  "scenarios": [
    {
      "startValues": [
        {
          "gameObject": "string",
          "position": {
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
          },
          "velocity": {
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
          },
	 "angularVelocity": {
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
          },
          "rotation": {
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
          }
        }
      ],
      "actions": [
        {
          "duration": 0.0,
          "inputs": [
            {
              "name": "string",
              "value": 0.0
            }
          ]
        }
      ]
    }
  ]
}
```

## Beschreibung
### GameObjects
|Name|
|---|
|ball|
|car|

### Actions 

|Name| Wertebereich |
|---|---|
|Jump| 0 oder 1 |
|Boost| 0 oder 1 |
|Handbrake| 0 oder 1 |
|Throttle| -1 bis 1 |
|Steer| -1 bis 1 |
|Pitch| -1 bis 1 |
|Yaw| -1 bis 1 |
|Roll| -1 bis 1 |
