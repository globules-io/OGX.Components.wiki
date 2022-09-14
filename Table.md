> Table is a sortable table that renders content raw, or its type. Consider

     [{"name" : "Eric", "bio" : "<p>some html</p>", "age": 30, "address" : {"street" ...}}, {...}]

> will be rendered, in a row as

     "Eric", "</>", "30", "{...}"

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


     



