pyroutelib3.Datastore()
=======================

This is an object representing a routing graph.
It is also responsible for parsing informations in an OSM file.


### Initialising

There are three arguments, one required, two optional:

- **transport**:
  
  Accepts a string representing the name of default routing profile, or a dict defining costs/access keys to consider.
  See more in [pyroutelib3.TYPES](https://github.com/MKuranowski/pyroutelib3/wiki/Types-dict) dictionary documentation.

- **localfile** (optional):
  
  Accepts a file-like object with OSM data, or a path-like/string with path to such OSM file.  
  This file can contain [OSM XML](https://wiki.openstreetmap.org/wiki/OSM_XML), OSM GZ, OSM BZ2 or OSM PBF data.  
  However, for data formats different then OSM XML, the *localfileType* has to be provided.

  If its logical value is `False` (or parameter is omitted), data will be stored in tiles in `tilescache/` directory.

- **localfileType** (optional):
  
  Used to denote localFiles in formats different then OSM XML. Only values `xml`, `gz`, `bz2` and `pbf` are accepted.

- **expire_data** (optional):
  
  If using auto-download, you can define how long, in days, a tile will be stored in `tilescache/` before downloading new data.

  If you **always** want to download new tiles, give this argument value `0`,  
  And if you **never** want to download new tiles, give this argument value `math.inf`/`float("inf")`.

- **storage_class** (optional):
  
  A class to be used to store routing data. Defaults to dict.
  Can be used for huge graphs and little RAM with libraries like [dictondisk](https://pypi.org/project/dictondisk/)

```python
  Datastore = pyroutelib3.Datastore(transport, localfile, expire_data, storage_class)
```

### Attributes

- **Datastore.routing**:
  A dictonary containg information about connections between nodes.

  Its structure looks like this: `{from_node: {to_node: cost, ⋅⋅⋅}, ⋅⋅⋅}`

- **Datastore.rnodes**:
  A dictionary containg node positions.

  The structure is `{node_id: (latitude, longitude), ⋅⋅⋅}`


- **Datastore.mandatoryMoves**:
  A dictionary with info about only_* turn restrictions.

  Each item's key is a string in form `node1_id,node2_id`, which when traversed, can only be followed by corresponding item's value.

  The structure is `{"node1_id,node2_id": [node3_id, ⋅⋅⋅], ⋅⋅⋅}`

- **Datastore.forbiddenMoves**:
  A set of combinations of moves forbidden by no_* turn restrictions.

  Its structure: `{"node1_id,node2_id,node3_id,⋅⋅⋅", ⋅⋅⋅}`

- **Datastore.tiles**:
  A set of tileIDs downloaded from OSM. Empty if localFile is used.

- **Datastore.expire_data**:
  If using auto tile download, any tile older then amount of **seconds** defined by this attribute will be re-downloaded.

- **Datastore.localFile**:
  A boolean if local file was used to load data.

- **Datastore.transport**:
  The transport type name (for use in e.g. `oneway:<transport>` tags)

- **Datastore.type**:
  The profile dictionary, as passed on inint, or copied from pyroutelib3.TYPES.

### Methods

- **Datastore.getArea(lat, lon)**:
  Loads data in tile around lat, lon. If localFile is used or tile is already loaded, does nothing.

- **Datastore.parseOsmFile(file)**:
  
  Returns 3 OrderedDicts with data from *file*: First with nodes, 2nd with ways and 3rd with relations.

  *File* can be either a file-like object, a path-like object or a string (containing path to OSM XML file).
  
  Only ways with highway=* or railway=* will be returned, as well as only turn restrictions are included.

  This list should look like this:
  `{ElementId: {"tags": {(key: value pairs)}, (other attributes)}}, ⋅⋅⋅}`.

  Each way will have attribute `"nd"` with list of IDs nodes, and each relation will have an attribute `"member"`, a list of each member's attributes.

- **Datastore.loadOsm(file)**:
  Loads data from OSM XML file located at filename into the Datastore's memory.
  *File* can be either a file-like object, a path-like object or a string (containing path to OSM XML file).

- **Datastore.storeWay(wayId, tags, nodes)**:
  Check if way can be routed, and if so store routing information about this way.

- **Datastore.storeRestriction(relId, restrictionType, members)**:
  Store information about turn restriction, if it applies to current transport type.

- **Datastore.equivalent(tag)**:
  Simplify a bunch of tags to nearly-equivalent ones. Most of them are left unchanged, except for:

  ```
  motorway_link → motorway
  trunk_link → trunk
  primary_link → primary
  secondary_link → secondary
  tertiary_link → tertiary
  minor → unclassified
  pedestrian → footway
  platform → footway
  ```

- **Datastore.findNode(lat, lon)**:
  Find nearest node to lat, lon; download data if required.

- **Datastore.nodeLatLon(nodeId)**:
  Return (latitude, longitude) of given nodeId.

- **Datastore.distance((lat1, lon1), (lat2, lon2))**:
  
  Calculate distance in kilometers using [Haversine formula](https://en.wikipedia.org/wiki/Haversine_formula).

  Accepts two arguments, each one is a tuple (latitude, longitude).

- **Datastore.report()**:
  Print loaded nodes and routes.
