> [Wiki](Home) ▸ [[API Reference]] ▸ [[Events|API Reference#events]] ▸ **jsMaps.api.remove_event**

# jsMaps.api.remove_event #
Removes all listeners for the given event for the given instance.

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

  // This event will never run
  var event = jsMaps.api.attach_event(map,'click',function() {
     alert('clicked!');
  });

  // remove the event
  jsMaps.api.remove_event(map,event);
});
```

## Constructor Details ##
#### jsMaps.api.remove_event (object,eventObject) #
##### object 
*(object)* An instance of a map object (includes markers,info windows and vectors).
##### eventObject 
*(object)* Instance returned by [[jsMaps.api.attach_event]].