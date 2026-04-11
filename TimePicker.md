> TimePicker is a clock component to display or select Time on an analog clock (12h am/pm)

https://github.com/user-attachments/assets/aee19d1b-cad5-4d5c-a3ea-7f3c52ec6d59

### OML

     {"selector:TimePicker ":{CONFIG}}

### Config

     {
         "precision" : 15, //in minutes
         "time": "09:00",  //in 24h time, default to current time,
         "callbacks" : {
              "change": OPTIONAL_CALLBACK
         }
     }

### Methods

     my_time_picker.val(__time);   //sets or gets current time (24h time)
     
### Callbacks

     my_time_picker.onChange = ()=>{};
