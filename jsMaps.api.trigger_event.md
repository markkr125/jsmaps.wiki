> [Wiki](Home) ▸ [[API Reference]] ▸ [[Events|API Reference#core-functions]] ▸ **jsMaps.api.trigger_event**

# jsMaps.api.trigger_event #
Triggers an event on a given object.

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

  // Trigger the click event when the loop ends
  for (i = 0; i < 10; i++) { 
     if (i == 10) {
       jsMaps.api.trigger_event('map','click');
     }
  }
});
```
## Constructor Details ##
#### jsMaps.api.trigger_event (object,eventName)
##### object 
*(object)* An instance of a map object (includes markers,info windows and vectors).
##### eventName 
*(string)* The name of the event you wish to trigger.