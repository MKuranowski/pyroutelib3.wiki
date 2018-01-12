pyroutelib3.Router()
====================

This is an object responsible for routing over OSM file, and eventually downloading tiles on-the-fly.

### Initialising

There are two arguments, one required, one optional:

- **transport**:
  A string representing the routing profile. See pyroutelib3.TYPES dictionary documentation.

- **localfile** (optional):
  The location of .osm XML file on disk with routing data.

  If ommited, the Datastore will automatically download tiles from web into the tilescache/ directory.

```python
  Router = pyroutelib3.Router(transport, localfile)
```


### Attributes

- **Router.data**:
  A pyroutelib3.Datastore object for storing and managing routing graph.


### Methods

- **Router.distance(node_1, node_2)**:
  Returns distance between node_1 and node_2 in ~~degrees~~ kilometers, using haversine formula.

  *Changed in 0.8: calculate distance using haversine formula instad of pythagorean calculation*

- **Router.nodeLatLon(node_id)**:
  Returns (lat, lon) tuple of position of given node_id.

- **Router.doRoute(start_node_id, end_node_id)**:
  Returns (status, node_ids_list) tuple as a result of routing between start_node.

  There are four possible statuses:
  `success`, `no_route`, `no_such_node`, `gave_up`

  If status is different than `success`, the node_ids_list is an empty array.
