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

> Another example where other instances of FlexCells are embedded into the first instance of FlexCells

     "mystage/cells": {
           "default:FlexCells": {
               "children" : ["20%", "60%", "20%"],
               "axis" : "x",
               "node:OML":[
                   {
                       "default .ogx_flex_cell:FlexCells":{
                           "children" : ["20%", "50%", "30%"],
                           "axis" : "y"
                       }
                   }, 
                   {}, 
                   {
                       "default .ogx_flex_cell:FlexCells":{
                           "children" : ["20%", "20%", "20%", "20%", "20%"],
                           "axis" : "y"
                       }
                   }
               ]
           }
       }

### Mehods
> This component has no method