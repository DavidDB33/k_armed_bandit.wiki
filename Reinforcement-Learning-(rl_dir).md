# rl
## RL(object)
### get_best_action(s) -> int
Return the greedy action for the actual policy.

### get_action_value(s, a) -> (double, int)
Return the expected reward and the number of times that this action was explored.

### get_actions(s) -> [int]
Return all possible actions.

### get_actions_values(s) -> [(double, int)]
Like sorted(get_action_value(s, x) for x in get_actions(s)). Combine get action_value and get_actions

### get_max_value(s) -> (double, int)
Get max expected reward for this state. This is useful when you change between states and you want to know the expected reward of an state.

### set(s, a, v) -> None
Set a value for a state and action.

### update(s, a, r) -> None
Update the policy with the reward. Use the basic algorithm for updating values.
