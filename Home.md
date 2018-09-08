Welcome to the Modular-Diversity wiki!
All of the things currently contained in this addon fit in one page!

# How to use a Pumpjack Hatch

Make it a part of the machine definition.
Set any kind of fluid input on your desired recipe. Just use the syntax as described [here](https://github.com/HellFirePvP/ModularMachinery/wiki/4.-Custom-Machines:-Machine-Recipes).
The Pumpjack Hatch simply functions as a regular Fluid Input Hatch, but instead of taking input from a pipe, it takes input from an Immersive Petroleum Reservoir. If there's no reservoir in the chunk, the Pumpjack Hatch will contain nothing. And liquid input on your recipe that matches up with the liquid contained in the Pumpjack Hatch will use up liquid from the reservoir.

# How to use an Ember Hatch

Make it a part of the machine definition.
Add an input/output condition to your [machine recipe](https://github.com/HellFirePvP/ModularMachinery/wiki/4.-Custom-Machines:-Machine-Recipes):
```
{
    "type": "ember",
    "io-type": "output",
    "ember": 16.0
}
```
type must be "ember"
io-type can be either "input" or "output"
ember can be any double precision floating point number (possibly also infinity, but please don't do that).

Ember is consumed once when a recipe begins processing, not per-tick like FE usually is.
Ember can be input/output as usual with Emitters and Receptors

# How to use a Mana Hatch

Make it a part of the machine definition.
Add an input/output condition to your [machine recipe](https://github.com/HellFirePvP/ModularMachinery/wiki/4.-Custom-Machines:-Machine-Recipes):
```
{
    "type": "mana",
    "io-type": "input",
    "mana": 500
}
```
type must be "mana"
io-type can be either "input" or "output"
mana can be any integer amount.

Mana is consumed once when a recipe begins processing, not per-tick like FE usually is.
It works analogue to the Ember Hatch, but takes Mana instead. The way to input mana is via Mana Bursts (normally fired from a spreader but any other way of hitting the input hatch with a burst should also work). Outputting mana works by placing a mana spreader adjacent to the hatch (the hatch functions as a mana pool).

# How to use a Mechanical Hatch

Make it a part of the machine definition.
Add an input/output condition to your [machine recipe](https://github.com/HellFirePvP/ModularMachinery/wiki/4.-Custom-Machines:-Machine-Recipes):
```
{
    "type": "mechanical",
    "io-type": "input",
    "level": 1,
    "crank-allowed": true
}
```
type must be "mechanical"
io-type can be either "input" or "output"
level can be any integer amount. 1 usually stands for wooden power (wooden axles and gearboxes), 2 is the power output of an overpowered windmill. Anything equal to or larger than 2 can only be transmitted by steel gearboxes.
crank-allowed specifies whether a crank could be used to power the hatch (currently does nothing, and never does anything on outputs)

Mechanical Power is input/output via Axle or Handcrank. Wooden Input Hatches are bound to the same restriction as wooden Gearboxes, but will not explode. Mechanical Input/Output is "per-tick".

# How to use a Laser Hatch

Make it a part of the machine definition.
Add an input/output condition to your [machine recipe](https://github.com/HellFirePvP/ModularMachinery/wiki/4.-Custom-Machines:-Machine-Recipes):
```
{
    "type": "laser",
    "io-type": "input",
    "micro-mj": 30000000
}
```
type must be "laser"
io-type can be only "input", as no output hatch exists.
micro-mj can be any [long](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html). In this case, **30**000000 = 30 MJ. Lasers appear to have a hardcap of 4 MJ/t per Laser.

MJ is input via a Buildcraft Laser. Placement is as with an Assembly Table (if an Assembly Table in the spot where the hatch is can see a laser, the hatch can also see the laser). MJ is per-tick, so the actual total power requirement is dependent on your recipe time. If your recipe takes 120 ticks at 30 MJ/t, it will require 3600 MJ total.
