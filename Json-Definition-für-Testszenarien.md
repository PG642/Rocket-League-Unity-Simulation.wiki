## Beschreibung
Die Json beschreibt eine Reihe an Testszenarien, in welchem Ball und Auto initial mit bestimmten Werten versehen werden, und danach Inputs des Autos in "Actions" simuliert werden, welche eine bestimmte Zeit lang zusammen ausgeführt werden. Nach dieser Zeit wird die nächste Action der Liste ausgeführt, solange, bis alle Actions der Liste ausgeführt wurden. Dann terminiert das Szenario und das nächste Szenario der Liste wird ausgeführt.

## Beispielhafter Aufbau der Json Datei
```json
{
  "time" : 0.0,
  "name" : "string",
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
Die Koordinatenachsen und Einheitengrößen sind so wie in Roboleague zu setzen.

### GameObjects
|Name|
|---|
|ball|
|car|

### Actions 

|Name| Wertebereich |
|---|---|
|jump| 0 oder 1 |
|boost| 0 oder 1 |
|handbrake| 0 oder 1 |
|throttle| -1 bis 1 |
|steer| -1 bis 1 |
|pitch| -1 bis 1 |
|yaw| -1 bis 1 |
|roll| -1 bis 1 |
