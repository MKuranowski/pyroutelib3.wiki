pyroutelib3.Datastore()
=======================

Object representing a routing graph.


### Initializing

These are all of the accepted arguments.

- **transport**:
  
  Accepts a string representing the name of default routing profile, or a dict defining costs/access keys to consider.
  See more in [pyroutelib3.TYPES](https://github.com/MKuranowski/pyroutelib3/wiki/Types) dictionary documentation.

- **localfile** (optional):
  
  Accepts a file-like object with OSM data, or a path-like/string with path to such OSM file.  
  This file can contain [OSM XML](https://wiki.openstreetmap.org/wiki/OSM_XML), OSM GZ, OSM BZ2 or OSM PBF data.  
  However, for data formats different then OSM XML, the *localfileType* has to be provided.

  If its logical value is `False` (or parameter is omitted), data will be stored in tiles in `tilescache/` directory.

- **localfileType** (optional):
  
  Used to denote localFiles in formats different then OSM XML. Only values `xml`, `gz`, `bz2` and `pbf` are accepted.

- **expireData** (optional):
  
  If using auto-download, you can define how long, in days, a tile will be stored in `tilescache/` before downloading new data.

  If you **always** want to download new tiles, give this argument value `0`,  
  And if you **never** want to download new tiles, give this argument value `math.inf`/`float("inf")`.

- **ignoreDataErrs** (optional):
  If set to true (the default) some of the issues with invalid turn restrictions will be ignored.

- **distFunction** (optional):
  
  A distance function (`((float, float), (float, float)) -> float`) for calculating the distance between two nodes. Defaults to using Haversine formula for on-Earth calculations. See [pyroutelib3.distHaversine and pyroutelib3.distEuclidian](https://github.com/MKuranowski/pyroutelib3/wiki/Other).

```python
  Datastore = pyroutelib3.Datastore(transport, localfile, localfileType, expireData, _, distFunction)
```

### Attributes

- **Datastore.rnodes**:
  A dictionary containing node positions.

  The structure is `{node_id: (latitude, longitude), ⋅⋅⋅}`

- **Datastore.routing**:
  A dictionary containing information about connections between nodes.

  Its structure looks like this: `{from_node: {to_node: cost, ⋅⋅⋅}, ⋅⋅⋅}`

- **Datastore.mandatoryMoves**:
  A dictionary with info about only_* turn restrictions.

  Each item's is a pair of "activating" nodes (`node1_id, node2_id`), which when traversed, can only be followed by corresponding item's value.

  The structure is `{(node1_id, node2_id): [node3_id, ⋅⋅⋅], ⋅⋅⋅}`

- **Datastore.forbiddenMoves**:
  A dictionary with info about no_* turn restrictions.
  Keys represent last 3 nodes of a restricted move for faster checks, and the corresponding values is the full forbidden nodes.

  Its structure: `{(node-3_id, node-2_id, node-1_id): [node1_id, ⋅⋅⋅], ⋅⋅⋅}`

- **Datastore.distance**:
  The distance function used to calculate distance between 2 nodes.

- **Datastore.transport**:
  The transport type name (for use in e.g. `oneway:<transport>` tags)

- **Datastore.type**:
  The profile dictionary, as passed on init, or copied from pyroutelib3.TYPES.
  See <https://github.com/MKuranowski/pyroutelib3/wiki/Types> for more info.

- **Datastore.localFile**:
  A boolean if local file was used to load data.

- **Datastore.tiles**:
  A set of downloaded tiles (`int, int` tuples).

- **Datastore.expireData**:
  If using auto tile download, any tile older then amount of **seconds** defined by this attribute will be re-downloaded.

### Methods

- **Datastore.getArea(lat, lon)**:
  Loads data in tile around lat, lon. If localFile is used or tile is already loaded, does nothing.

- **Datastore.loadOsm(osm_file, osm_file_format)**:
  Loads data from an OSM file located at filename into the Datastore's memory.
  *osm_file* can be either a file-like object, a path-like object or a string (containing path to OSM file).

  The *osm_file_format* defines the format of the osm data. Has to be one of (`"xml"`, `"gz"`, `"bz2"`, `"pbf"`). Defaults to xml.

- **Datastore.storeWay(way, knownNodes)**:
  Check if way can be routed, and if so store routing information about this way. Returns a bool if the way was actually stored.

- **Datastore.storeRestriction(rel, usedWays)**:
  Store information about turn restriction, if it applies to current transport type. Returns a bool if the way was stored.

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

- **Datastore.report()**:
  Print loaded nodes and routes.
