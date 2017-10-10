# Action Flow

Two layers of actions are implemented :

* thunk (using redux-thunk middleware) : corresponding to the wrapper of UI Action
* plain action : corresponding to actions catched by reducers

## Thunk

The game logic is implemented through action thunk in two steps :
* First, get a status through a check-status function (implemented in ...Logic librairies)
* Then, based on the retrieved status, dispatch plain action to reducers

Avalaible status are exported as constant, similarly to plain actions, whith a S_ prefix in the name to avoid confusion whith plain actions.

## Plain Action

It represents an action in the redux pattern : a plain object that will occur modifications to the state. They implement non of the game rules (implemented mainly in ...Logic librairies). 