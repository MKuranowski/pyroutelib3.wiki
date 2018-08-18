pyroutelib3.Router()
====================

An extension to [Datastore](https://github.com/MKuranowski/pyroutelib3/wiki/Datastore-object) with [A* algorithm](https://en.wikipedia.org/wiki/A*_search_algorithm) to calculate routes.

### Initialising

The Router does **not** overwrite the init function of Datastore, so the arguments stay the same:

- **transport**:
  
  Accepts a string representing the name of default routing profile, or a dict defining costs/access keys to consider.
  See more in [pyroutelib3.TYPES](https://github.com/MKuranowski/pyroutelib3/wiki/Types-dict) dictionary documentation.

- **localfile** (optional):
  
  Accepts a file-like object with [OSM XML](https://wiki.openstreetmap.org/wiki/OSM_XML) with routing data, or
  a path-like/string with path to such OSM XML file.

  If its logical value is `False` (or parameter is omitted), data will be stored in tiles in `tilescache/` directory.

- **expire_data** (optional):
  
  If using auto-download, you can define how long, in days, how long a tile will be stored in `tilescache/` before downloading new data.

  If you **always** want to download new tiles, give this argument value `0`,

  And if you **never** want to download new tiles, give this argument value `math.inf`/`float("inf")`.


```python
  Router = pyroutelib3.Router(transport, localfile, expire_data)
```


### Attributes

Same as [Datastore's](https://github.com/MKuranowski/pyroutelib3/wiki/Datastore-object)


### Methods

All methods from [Datastore](https://github.com/MKuranowski/pyroutelib3/wiki/Datastore-object), plus:

- **Router.doRoute(start_node_id, end_node_id)**:
  Returns (status, node_ids_list) tuple as a result of routing between start_node_id and end_node_id.

  There are four possible statuses:
  `success`, `no_route`, `no_such_node`, `gave_up`

  If status is different than `success`, the node_ids_list is an empty array.
