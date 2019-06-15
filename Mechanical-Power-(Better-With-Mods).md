# Mechanical Power
## Syntax
```
{
    "type": "mechanical",
    "io-type": "input",
    "level": 1,
    "crank_allowed": "false"
}
```
```
{
    "type": "mechanical",
    "io-type": "output",
    "level": 1
}
```
## Parameters
* ### level: int
  how much power is required/output
* ### crank_allowed: boolean (optional)
  whether a handcrank can be used to supply power for this recipe  
  false if not provided
## Notes
* Needs BWM hatch