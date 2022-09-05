> Welcome to the OGX.Components wiki! 

> OGX.Components are a set of additional components for OGX.JS. Some or most extend or use the framework in one way or the other and most probably cannot be used outside of the framework.

## Components

### Notifier
[[Notifier]]((Notifier))
> Notifier is a component to display a sliding notification on the body of the page. These are the default settings

     var notifier = new OGX.Notifier({
           message:'<span class="title">{{$title}}</span><span class="body">{{$body}}</span>',
           el:'body',
           read_time:4000,
           interval:1000
     });

     myUxi.add(notifier);

> Add new notification to the queue

    notifier.add({title:'New Player', body:'John Doe has joined the game!'});

> Clear the whole queue

    notifier.clear();

> Enable/disable

    notifier.enable();
    notifier.disable();

> When the end use taps/click the notification, an event is broadcasted with the original notification

    OGX.Notifier.TAP

### ContextMenu
> ContextMenu is a simple context menu based on DynamicList. To use this component, set `disable_context:true` in your [app options](https://github.com/globules-io/OGX.JS/wiki/Core#options).

> Here we create a context menu and then add it as a node to the current stage

     var cmenu = new OGX.ContextMenu({
           x:100,
           y:100,
           callback:myCallback,
           list:[{label:'Insert Item'}, {label:'Remove Selected Item'}]
     });
     app.getStage().add(cmenu);

> Complete code creating from a `View` and instancing on active `Stage` on `right click`

     myview.el.on(myview.touch.down, function(__e){
           if(myview.touch.isRightClick(__e)){
               __e.preventDefault();
               __e.stopImmediatePropagation();
               __e = myview.event(__e);
               if(app.cfind('ContextMenu', 'context')){
                   app.remove('ContextMenu', 'context');
               }                   
               var l = [{label:'Add Class', action:'add', type:'class'}, {label:'Add Event', action:'add', type:'event'}];                             
               app.getStage().create('ContextMenu', {
                   id:'context',
                   x:__e.pageX,
                   y:__e.pageY,
                   callback:onContextSelect,
                   list:l
               });
               return false;
           }
       });        

       function onContextSelect(__item){ ... }   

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


     







