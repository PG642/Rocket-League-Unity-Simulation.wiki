## Beispielhafter Aufbau der Json Datei
```json
{
  "szenarien": [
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
### Actions 

|Name|
|---|
|Jump|
|Boost|
|Handbrake|
|Throttle|
|Steer|
|Pitch|
|Yaw|
|Roll|
