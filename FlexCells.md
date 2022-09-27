> FlexCells creates a flex container with resize-able children. FlexCells extends `Uxi` and `Placeholder`.

### OML

     {"default:FlexCells":{
          "axis" : "x",
          "min" 10,
          "children" : ["50%", "25%", "25%"]
     }}

#### axis
> The axis, either horizontal represented by `x` or vertical `y`

#### min
> The minimum size in percent that a cell can be resized down to

#### children
> The original sizes for each children

### Example

> A full example with HTML Templates as sub nodes

     {"default:FlexCells":{
          "axis" : "x",
          "children" : ["50%", "25%", "25%"],
          "node:OML":[
               {"default:Templates.TemplateA"},
               {"default:Templates.TemplateB"},
               {"default:Templates.TemplateC"}
          ]
     }}

### Mehods
> This component has no method