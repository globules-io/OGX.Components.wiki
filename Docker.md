> Docker is a component to deal with multiple Popups. It acts as a dock, or taskbar, like you would find in an operating system.

## Stack

> Extends

     Uxi, Touch

> Requires

     Templater

## OML

> Format

     "selector:Docker":{CONFIG}

> Example

     {"#taskbar:Docker":{
           "groups":{
                "user":{   
                     "icon":{
                          "default":"/img/user.png",
                          "bind":{
                               "lookup": "Views.MyView",
                               "method": "getIcon",
                               "property": "icon" 
                          }
                     }
                 }     
            }          
     }}

