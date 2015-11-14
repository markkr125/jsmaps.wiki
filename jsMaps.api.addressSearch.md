> [Wiki](Home) ▸ [[API Reference]] ▸ [[Static API|API Reference#static-api]] ▸ **jsMaps.api.addressSearch**

# jsMaps.api.addressSearch #
Use the mapping supplier's geocoding API to turn an address into map coordinates.
##### Example:
```javascript
jsMaps.loader(function (){
   jsMaps.api.addressSearch('google','Eiffel Tower, Avenue Anatole France, Paris, France',function (data){
     console.log(data);
   });
});
```

##### Returned data Example:
```javascript
{
  "results": [
    {
      "address": "Eiffel Tower, 5 Avenue Anatole France, 75007 Paris, France",
      "result_type": [
        "premise"
      ],
      "partial": false,
      "geometry": {
        "location": {
          "lat": 48.8582606,
          "lng": 2.2945071000000326
        },
        "view_port": {
          "getTopLeft": {
            "lat": 48.8596096302915,
            "lng": 2.295856030291475
          },
          "getBottomRight": {
            "lat": 48.8569116697085,
            "lng": 2.293158069708511
          },
          "location_type": "ROOFTOP"
        }
      }
    }
  ]
}
```
## Constructor Details ##
#### jsMaps.api.addressSearch(supplier,address,callback)
##### supplier
*(string)* Mapping supplier to use, [[available values|Suppliers]]. The "native" backend has no static map api.
##### address
*(string)* Free text string to search.
##### callback
*(function)* Callback function that will be called when the geocoding results are ready. It will receive a parameter with a object containing the results. 