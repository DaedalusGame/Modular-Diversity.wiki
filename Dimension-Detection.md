Make it a part of the machine definition. Add an input/output condition to your machine recipe:

`{
    "type": "dimension",
    "io-type": "input",
    "dimension": [0, -1, 1]
}`

type must be "dimension"
io-type must be "input"
weather must be any dimension ID (0) Overworld, (1) The End, (-1) The Nether
At the moment, only numeric values are possible.