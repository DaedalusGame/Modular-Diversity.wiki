Welcome to the Modular-Diversity wiki!
All of the things currently contained in this addon fit in one page!

# How to use a Pumpjack Hatch

Make it a part of the machine definition.
Set any kind of fluid input on your desired recipe. Just use the syntax as described [here](https://github.com/HellFirePvP/ModularMachinery/wiki/4.-Custom-Machines:-Machine-Recipes).
The Pumpjack Hatch simply functions as a regular Fluid Input Hatch, but instead of taking input from a pipe, it takes input from an Immersive Petroleum Reservoir. If there's no reservoir in the chunk, the Pumpjack Hatch will contain nothing. And liquid input on your recipe that matches up with the liquid contained in the Pumpjack Hatch will use up liquid from the reservoir.

# How to use an Ember Hatch

Make it a part of the machine definition.
Set any kind of energy input or output on your desired recipe. Just use the syntax as described [here](https://github.com/HellFirePvP/ModularMachinery/wiki/4.-Custom-Machines:-Machine-Recipes).
The Ember Hatch functions as a regular energy hatch, but it's an ember container (so the usual ember transmission methods apply, place an emitter or receiver on the hatch). The ember is converted into an internal energy value that is used to power the machine. You can set the conversion rate in the config. By default, 1 ember == 10 FE. So if your recipe uses up 128 FE/t and takes 20 ticks, the recipe will consume 2560 energy == 256 ember.

# How to use a Mana Hatch

Make it a part of the machine definition.
It works analogue to the Ember Hatch, but takes Mana instead. The way to input mana is via Mana Bursts (normally fired from a spreader but any other way of hitting the input hatch with a burst should also work). Outputting mana works by placing a mana spreader adjacent to the hatch (the hatch functions as a mana pool). Mana is converted into internal energy as above, with a default conversion rate of 1 mana == 10 FE, again configurable in the config.