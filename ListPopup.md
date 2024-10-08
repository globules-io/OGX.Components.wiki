> ListPopup is a component to render extended content into a `Popup` from a click of an item from a `DynamicList`.

### Create

     const listpopup = new OGX.ListPopup({
          list: _INSTANCE_OF_DYNAMIC_LIST_, 
          content: {
              oml: _OML_OF_CONTENT_TO_RENDER_
          },
          render_mode: _INT_
      });

#### Render Modes
> ListPopup offers different render modes, so you can adjust depending on the complexity of what you are rendering

     0 : Everything happens at the same time, can be laggy if you are rendering complex OML
     1 : The content is rendered once the Popup has opened, while the initial DynamicList item is shrinking
     2 : The content us rendered once the Popup has opened and after the DynamicList item has shrunk

### Methods

> Get the instance of `DynamicList`

      const list = listpopup.list();

> Set the instance of `DynamicList`

      listpopup.list(_DYNAMIC_LIST_INSTANCE_)
     
     

