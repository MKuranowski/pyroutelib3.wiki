pyroutelib3.Datastore()
=======================

This is an object representing a routing graph.
It is also responsible for parsing informations in an OSM file.


### Initialising

There are two arguments, one required, one optional:

- **transport**:
  A string representing the routing profile. See pyroutelib3.TYPES dictionary documentation.

- **localfile** (optional):
  The location of .osm XML file on disk with routing data.

  If ommited, the Datastore will automatically download tiles from web into the tilescache/ directory.

```python
  Datastore = pyroutelib3.Datastore(transport, localfile)
```

### Attributes

- **Datastore.routing**:
  A dictonary containg information about connections between nodes.

  Its structure looks like this: `{from_node: {to_node: cost, ⋅⋅⋅}, ⋅⋅⋅}`

- **Datastore.rnodes**:
  A dictionary containg node positions.

  The structore is `{node_id: (latitude, longnitutde), ⋅⋅⋅}`

- **Datastore.tiles**:
  An array of tileIDs downloaded from OSM. Empty if localFile is used.

- **Datastore.transport**:
  The transport type.

- **Datastore.localFile**:
  Location of local OSM file. If this is not used this is an empty string.

- **Datastore.type**:
  The profile dictionary aquired from pyroutelib3.TYPES.

- **Datastore.api**:
  An osmapi.OsmApi object for downloading OSM tiles, or None if localFile is used.


### Methods

- **Datastore.getArea(lat, lon)**:
  Loads data around lat, lon and returns location of downloaded tile.

  If localFile is used or tile is already loaded, returns nothing.

- **Datastore.getElementAttributes(element)**:
  Returns attributes of an OSM element.

- **Datastore.getElementTags(element)**:
  Returns tags of an OSN element.

- **Datastore.parseOsmFile(filename)**:
  Returns a list of elements included in a OSM XML file.

  This list should look like this:
  `[{"type": "node"/"way"/"relation", data: {"tags": {(key: value pairs)}, (other attributes)}}, ⋅⋅⋅]`

- **Datastore.loadOsm(filename)**:
  Loads data from OSM XML file located at filename into the Datastore's memory.
  Should return True.

- **Datastore.storeWay(wayID, tags, nodes)**:
  Check if way can be routed, and if so store routing information about this way.

- **Datastore.makeNodeRouteable(node)**:
  Save node location in the Datastore.rnodes dictionary.
  Node is a tuple: (node_id, lat, lon)

  *Warning!* This may be removed in future!

- **Datastore.addLink(from_node_id, to_node_id, cost)**:
  Save information about the cost of going from from_node to to_node.

  *Warning!* This may be removed in future!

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

- **Datastore.report()**:
  Print loaded nodes and routes.
