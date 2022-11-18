> Table is a sortable table that renders content raw, or render its type instead if content is not `string` or `number`. It utilizes `DynamicList` to render the inner list and `Templater` to render the rows.

> Consider the following array

     [
          {"name" : "Eric", "bio" : "<p>some html</p>", "age": 30, "colors": ["red" "yellow"], "address" : {"street" ...}}, 
          {...}
     ]

> the first row will be rendered as (skipping the HTML rendering and object/array)

     "Eric", "</>", "30", "[...]", "{...}"

### OML

     {"#div:Table": {
          "id": "my_table",
          "max_rows" : 50,
          ...
     }}


### Config

     {
          "max_rows" : 30,  //max number of rows to display per page
          "prop_search" : 10,  //number of objects cycled to gather properties
          "list" : []  
     }

### Methods

#### val
> set list

     my_table.val([...]);

> get list

     my_table.val();

#### page
> get current page

     my_table.page();




     



