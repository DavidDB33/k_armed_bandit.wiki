# Pers
## Persistance(object)
### set(s, a, v) -> None
Set a value for an state and action. This value is a tuple 'di' format (see [struct](https://docs.python.org/3/library/struct.html#format-characters))
The first field is the estimated reward of this state and action. The second is the number of rewards computed for this action. This means that the discount factor is 1/n