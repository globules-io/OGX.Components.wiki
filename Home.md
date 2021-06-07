> Welcome to the OGX.Components wiki! 

> OGX.Components are a set of additional components for OGX.JS. Some or most extend or use the framework in one way or the other and most probably cannot be used outside of the framework.

## Components

### Notifier
> Notifier is a component to display a sliding notification on the body of the page. These are the default settings

     var notifier = new OGX.Notifier({
           message:'<span class="title">{{$title}}</span><span class="body">{{$body}}</span>',
           el:'body',
           read_time:4000,
           interval:1000
     });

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
> ContextMenu is a simple context menu based on DynamicList. To use this component, set `disable_context:true` in your app `options`

     var cmenu = new OGX.ContextMenu({
           x:100,
           y:100,
           callback:myCallback,
           list:[{label:'Insert Item'}, {label:'Remove Selected Item'}]
     });







