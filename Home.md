# penv
## Penv (object)
### info() -> [Info]
Gets info about environment. Return a list of Info objects.

### step(action) -> double
Makes a step in the environment and change the state and return a reward. In this case, there is only one state, so the state doesn't change.

## Info (namedtuple)
This class is only used for get the means obtained randomly when a Penv object is initialized.
### mean
Has the mean of this arm. The standard deviation is the same for all arms (at this version).
