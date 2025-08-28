> FlipBook is a component to create books with flip-able pages

### OML

     {"default:FlipBook":{
         "node:OML" : [ ... ]
     }}

### Config Default

     {
        index: 0,
        capture: false,       
        callbacks:{
            change: null
        },
        display: null,
        displays: null
     }

### Methods
#### index
> Get current page

      myFlipBook.index();

> Flip pages until index __n and wait __delay (ms - defaults to 100) between flips.

     myFlipBook.index(__n, __delay);

#### render

> Render sheets from OML

     myFlipBook.render(__oml, __data);

#### list

> Render sheets from a list (display must be set)

     myFlipBook.list(__list);

### Events

     OGX.FlipBook.FLIP 


### Example

     {"default:FlipBook":{
         "node:OML" : [
             {"default:Html":{
                "html" : "Front Outer Cover"
             }},
             {"default:Html":{
                "html" : "Front Inner Cover"
             }},
             {"default:Html":{
                "html" : "Page 1"
             }},
             {"default:Html":{
                "html" : "Page 2"
             }},
             {"default:Html":{
                "html" : "Back Inner Cover"
             }},
             {"default:Html":{
                "html" : "Back Outer Cover"
             }}
         ]
     }}

