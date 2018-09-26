Welcome to the Modular-Diversity wiki!
All of the things currently contained in this addon fit in one page!

# How to use a Pumpjack Hatch

Make it a part of the machine definition.
Set any kind of fluid input on your desired recipe. Just use the syntax as described [here](https://github.com/HellFirePvP/ModularMachinery/wiki/4.-Custom-Machines:-Machine-Recipes).
The Pumpjack Hatch simply functions as a regular Fluid Input Hatch, but instead of taking input from a pipe, it takes input from an Immersive Petroleum Reservoir. If there's no reservoir in the chunk, the Pumpjack Hatch will contain nothing. And liquid input on your recipe that matches up with the liquid contained in the Pumpjack Hatch will use up liquid from the reservoir.

# How to use Mekanism Laser Acceptor
Make it a part of the machine definition.
Add an input/output condition to your [machine recipe](https://github.com/HellFirePvP/ModularMachinery/wiki/4.-Custom-Machines:-Machine-Recipes):
```
{
    "type": "meklaser",
    "io-type": "input",
    "energy": 20000000
}
```
type must be "meklaser"  
io-type MUST BE INPUT (OUTPUT FOR LASERS IS CURRENTLY NOT SUPPORTED)  
energy is a double representing the amount of energy in mekanism joules that is needed for the recipe to start.  
In the above example, the recipe requires 20 MJ of energy to start crafting. The Mekanism Laser Acceptor currently stores 5 GJ of energy (If that is not enough make an issue) and only starts the recipe after the total amount of energy is apparent in the block. Right clicking on the block will send you a message stating how much energy is being stored. Input of this energy can only be done by using mekanism's lasers. (Amplifiers, Lasers, etc.)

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

# How to use Biome Detector
Make it a part of the machine definition.
Add an input/output condition to your [machine recipe](https://github.com/HellFirePvP/ModularMachinery/wiki/4.-Custom-Machines:-Machine-Recipes):
```
{
    "type": "biome",
    "io-type": "input",
    "biome": [
        35,
        1
    ]
}
```
type must be "biome"  
io-type must be "input"  
biome can be a single number specifying the [ID](https://minecraft.gamepedia.com/Biome#Biome_IDs) of the biome, or an array of numbers specifying multiple IDs (as seen above)
Once the biome is specified, the recipe will only start once the Biome detector block that is part of your machine is in a biome that is acceptable as shown in the recipe.

# How to use Time Sensor
Make it a part of the machine definition.
Add an input/output condition to your [machine recipe](https://github.com/HellFirePvP/ModularMachinery/wiki/4.-Custom-Machines:-Machine-Recipes):
```
{
    "type": "daylight",
    "io-type": "input",
    "daylight": [
        12000,
        0
    ]
}
```
type must be "daylight"  
io-type must be "input"  
daylight must be an array that has two numbers in it as show above. These numbers must be between 0-23999. The numbers represent what time of day the crafting needs to take place during. The above example means that the time of day during the minecraft world needs to be between 12000 (Time the sun sets) to 0 (time the sunrises) effectively making a recipe that can only occur at night.

# How to use Weather Detector
Make it a part of the machine definition.
Add an input/output condition to your [machine recipe](https://github.com/HellFirePvP/ModularMachinery/wiki/4.-Custom-Machines:-Machine-Recipes):
```
{
    "type": "weather",
    "io-type": "input",
    "weather": 2
}
```
type must be "weather"  
io-type must be "input"  
weather must be 0, 1, or 2. The number represents what weather must be currently happening in the minecraft world for the crafting recipe to take place. 0 is clear skies, 1 is raining, and 2 is a thunderstorm. It should be noted that during the transition in the world from clear skies (0) to thunderstorm (2), raining (1) occurs for a few seconds.