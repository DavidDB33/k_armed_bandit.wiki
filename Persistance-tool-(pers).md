# persistance
## Persistance(object)
### set(s, a, v) -> None
Set a value for an state and action. This value is a tuple 'di' format (see [struct](https://docs.python.org/3/library/struct.html#format-characters))
The first field is the estimated reward of this state and action. The second is the number of rewards computed for this action. This means that the discount factor is 1/n.

### get(s, a, default = None) -> double
Get the tuple 'di' format (see [struct](https://docs.python.org/3/library/struct.html#format-characters)) stored. See 'set' function above for known what the tuple contains.

### get_items(s) -> generator<(k, v)>
Obtain a generator of items on the database. Key-value pairs.

### flush() -> None
Clean the database.