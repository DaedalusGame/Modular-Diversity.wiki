# Mechanical Power
## Syntax
```
{
    "type": "mysticalmechanics",
    "io-type": "input",
    "levelRequiredMin": 10,
    "levelRequiredMax": 20
}
```
```
{
    "type": "mysticalmechanics",
    "io-type": "output",
    "level": 10,
    "time": 20
}
```
## Parameters
* ### levelRequiredMin : double (optional)
  How much mechanical power is needed at least  
  0 if not provided
* ### levelRequiredMax : double (optional)
  How much mechanical power is need at most  
  +infinity if not provided
* ### level : double
  How much mechanical power is produced
* ### time : int
  How long mechanical power is produced
## Notes
* Needs mystical mechanics hatch