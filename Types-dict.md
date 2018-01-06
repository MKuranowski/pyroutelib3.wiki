pyroutelib3.TYPES
=================

This is a constant dictionary containing routing profiles.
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

Each profile is a dictonary containg two keys: `weights` and `access`.

`weights` is another dictionary with the routing weights.
Each key is a highway/railway tag value (i.e. primary, narrow_guage, rail) -
its value is this tag's weight.
The weight then takes effect in calcuating cost of a way using this formula:
`cost = way_length / weight`.
Please also note that some tag values are changed using `pyroutelib3.Router().equivalent()` function.

`access` is a list of access tags to check before adding a way to the graph, in ascending priority. Only values `no` or `private` can forbid using a way.


### Modifing profiles

It is possible to change existing profile or create your own one,
you just have to assign a proper dictonary to `pyroutelib3.TYPES[<profile name>]` (i.e. `pyroutelib3.TYPES["car"]`)
