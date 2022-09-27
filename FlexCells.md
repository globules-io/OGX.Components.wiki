> FlexCells creates a flex container with resize-able children. FlexCells extends `Uxi` and `Placeholder`.

### OML

     {"default:FlexCells":{
          "axis" : "x",
          "children" : ["50%", "25%", "25%"]
     }}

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