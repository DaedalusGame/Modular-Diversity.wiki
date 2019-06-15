# Heat
## Syntax
```
{
    "type": "mekheat",
    "io-type": "input",
    "temperatureRequiredMin": 10,
    "temperatureRequiredMax": 100,
    "temperature": 1000
}
```
```
{
    "type": "mekheat",
    "io-type": "output",
    "temperatureRequiredMin": 10000,
    "temperature": 1000
}
```
## Parameters
* ### temperatureRequiredMin : double (optional)
  how much temperature the hatch must be at at least
  0 if not provided
* ### temperatureRequiredMax : double (optional)
  how much temperature the hatch can be at at most  
  +infinity if not provided
* ### temperature : double (optional)
  how much temperature the hatch is set to    
  0 if not provided
## Notes
* Needs a mekanism heat hatch
* All parameters can be used for input and output