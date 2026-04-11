> TimePicker is a clock component to display or select Time on an analog clock (12h am/pm)

### OML

     {"selector:TimePicker ":{CONFIG}}

### Config

     {
         "precision" : 15,
         "time": "09:00", 
         "cb_change": OPTIONAL_CALLBACK
     }

### Methods

     my_timeband.val(__time);   //sets or gets current time
     
### Callbacks

     my_timeband.onChange = ()=>{};
