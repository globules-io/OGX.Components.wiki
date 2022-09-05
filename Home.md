> Welcome to the OGX.Components wiki! 

> OGX.Components are a set of additional components for OGX.JS. Some or most extend or use the framework in one way or the other and most probably cannot be used outside of the framework.

## Components

* [Notifier](Notifier)
* [ContextMenu](ContextMenu)




### Swapper
> Swapper is an infinite horizontal scroller that uses 3 containers and swaps them around to keep a low number of containers.

#### From OML

     {"#swapper:Swapper": {
          "id": "swapper"
     }

#### Set map at runtime

     let swapper = app.cfind('Swapper', 'swapper');
     swapper.map([myFunction, myFunction, myFunction]);
    
     function(__pt){
          //__pt holds the absolute and relative points
          //compute and return some html based on __pt
          let html = YOUR_HTML;
          reeturn html;
     }


     







