> ListPopup is a component to render extended content into a `Popup` from a click of an item from a `DynamicList`.

### Create

     const listpopup = new OGX.ListPopup({
          list: _INSTANCE_OF_DYNAMIC_LIST_, 
          content: {
              oml: _OML_OF_CONTENT_TO_RENDER_
          }
      });

### Methods

> Get the instance of `DynamicList`

      const list = listpopup.list();

> Set the instance of `DynamicList`

      listpopup.list(_DYNAMIC_LIST_INSTANCE_)
     
     

