> [Wiki](Home) ▸ **API Reference**

##### *** Work in progress *** #####
## jsMaps.loader ##
The map can be loaded only after when the dom is ready, this function is simply wrapped arrowed that event.

##### Example #####
```javascript
jsMaps.loader(function (){
  // Map code goes here
});
```
This is similar to using Jquery's [$( document ).ready()](https://learn.jquery.com/using-jquery-core/document-ready/).

## Core Functions ##
### [jsMaps.api.init](jsMaps.api.init) (HTMLElement|Selector id, supplier, options, additional_options)  ###
Creates a new map inside of the given HTML container, which is typically a DIV element.

##### Reference #####
* [Constructor](jsMaps.api.init#constructor-details)
* [Options](jsMaps.api.init#options-1)
* [Events](jsMaps.api.init#events)
* [Methods](jsMaps.api.init#methods)
* [Properties](jsMaps.api.init#properties)

### [jsMaps.api.attach_event](jsMaps.api.attach_event) (object,event,fn,once)  ###
This method allows to listen for specific event triggered by the map object.

##### Reference #####
* [Constructor](jsMaps.api.attach_event#constructor-details)
* [Event callback object](jsMaps.api.attach_event#event-callback-object)
* [List of available events](jsMaps.api.attach_event#list-of-available-events)