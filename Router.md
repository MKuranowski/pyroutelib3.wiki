pyroutelib3.Router()
====================

An extension to [Datastore](https://github.com/MKuranowski/pyroutelib3/wiki/Datastore) with [A* algorithm](https://en.wikipedia.org/wiki/A*_search_algorithm) to calculate routes.

### Initializing

The Router inherits from the Datastore, so look at the documentation for that.


### Attributes

Same as [Datastore](https://github.com/MKuranowski/pyroutelib3/wiki/Datastore)


### Methods

All methods from [Datastore](https://github.com/MKuranowski/pyroutelib3/wiki/Datastore), plus:

- **Router.doRoute(start, end)**:
  Returns (status, node_ids_list) tuple as a result of routing between start_node_id and end_node_id.

  There are three possible statuses: `success`, `no_route`, `gave_up`

  If status is different than `success`, the node_ids_list is an empty array.
