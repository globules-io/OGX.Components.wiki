> FlipBook is a component to create books with flip-able pages

### OML

     {"default:FlipBook":{
         "node:OML" : [ ... ]
     }}

### Methods
#### index
> Get current page

      myFlipBook.index();

> Flip pages until index __n and wait __delay (ms) between flips

     myFlipBook.index(__n, __delay);

### Events

     OGX.FlipBook.FLIP 


### Example

     {"default:FlipBook":{
         "node:OML" : [
             {"default:Html":{
                "html" : "Page A"
             }},
             {"default:Html":{
                "html" : "Page B"
             }},
             {"default:Html":{
                "html" : "Page C"
             }}
         ]
     }}

