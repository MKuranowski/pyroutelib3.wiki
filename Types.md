pyroutelib3.TYPES
=================

This is a _constant_ dictionary containing routing profiles.
Each profile comes with default weights and access tags.


### Default Profiles

- **car**
- **bus**
- **cycle**
- **horse**
- **foot**
- **tram**
- **train**


### Profile Structure

Each profile is a dictionary containing three keys: `name`, `weights` and `access`.

`name` is the name of the profile, used in keys like `oneway:<name>`.

`weights` is another dictionary with the routing weights.
Each key is a highway/railway tag value (i.e. primary, narrow_guage, rail) -
its value is this tag's weight.
The weight then takes effect in calculating cost of a way using this formula:
`cost = way_length / weight`.
Please also note that some tag values are changed using `pyroutelib3.Datastore().equivalent()` function.

`access` is a list of access tags to check before adding a way to the graph, in ascending priority. Only values `no` or `private` can forbid using a way.


### Modifying default profiles

It is possible to change existing profile, just change the corresponding dictionary to `pyroutelib3.TYPES[<profile name>]` (i.e. `pyroutelib3.TYPES["car"]`) to your needs. Note that this has to be done before initializing the `pyroutelib3.Router` instance.


### Adding your own profiles

You can provide a dict (instead of string) for a transport type when initializing Router/Datastore.

If done as such, the profile dict has to have an additional key: `"name"`.
It's required for tags like `oneway:<transport_name>` or `type=restriction:<transport_name>`.

Example dict that could be passed when initializing Datastore:
```python
{
  "weights": {
        "primary": 0.05, "secondary": 0.15, "tertiary": 0.3, "unclassified": 1,
        "residential": 1, "track": 1.5, "service": 1, "bridleway": 5, "path": 1.5
  },
  "name": "horse",
  "access": ["access", "horse"]
}
```

pyroutelib3.TypeDescription
===========================

This is a [typing.TypedDict](https://docs.python.org/3/library/typing.html#typing.TypedDict) that describes a single profile, purely for type-hinting. 