> [Wiki](Home) ▸ [[API Reference]] ▸ **jsMaps.api.attach_event**

# jsMaps.api.attach_event #
Adds the given listener function to the given event name for the given object instance. Returns an identifier for this listener that can be used with [jsMaps.api.remove_event](jsMaps.api.remove_event).

##### Example
```javascript
jsMaps.loader(function (){
// Initialize the map on the "map" div with a given center and zoom
var map = jsMaps.api.init('#map','supplier',{
  center: {
    latitude: float,
    longitude: float
  },
  zoom: int
  });

  // Alert on click
  jsMaps.api.attach_event(map,'click',function() {
     alert('clicked!');
  });
});
```
## Constructor Details ##
#### jsMaps.api.attach_event (object,event,fn,once) #
##### object 
*(object)* An instance of a map object (includes markers,info windows and vectors).
##### event 
*(string)* Name of the event to trigger.
##### fn 
*(function)* Callback function that will be called when the event is triggered. The first parameter will be an instance of [jsMaps.Event](jsMaps.Event).

##### once
*(Boolean)*  The event will be caught only once and then handler removes itself.