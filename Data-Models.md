The below objects represent the data and how its saved throughout the web app.

## allthings 
This is the global save object which holds all the data.
``` javascript
allthings = {
  runs: [],
  configs: [],
  evals: [],
  locations: [],
}
```

### runs[ ]
is an array of run objects
```javascript
runs [
    run = {
         "team" : "NERVE",
         "task":  "1-1-1"
         }
    ]
```

### configs[ ]
is an array of config objects
```javascript
configs [
    config = {
         "team" : "NERVE",
         "name":  "my quadcopter",
         "rotors": "6 inch props",
         "flightController": "Pixhawk",
         "height": "30 cm",
         "weight":  "3.26 kg"
         "notes": "There was an addtional sensor for logging specfic data"
         }
    ]
```

### evals[ ]
is an array of eval objects
```javascript
evals [
    eval = {
         "team" : "NERVE",
         "task":  "1-1-1",
         "result": "No Crash, Saftey Call",
         "percent": "75%",
         "config": "my quadcopter",
         "time":  "12:00 min"
         "goaltime": "6:45 min",
         "notes": "The quad was heading towards another vehilce"
         }
    ]
```
### locations[ ]
is an array of location objects
```javascript
locations [
    location = {
         "team" : "NERVE",
         "task":  "1-1-1",
         "latitude": "42.765366",
         "longitude": "-71.467566",
         "notes": "for extra information"
         }
    ]
```




