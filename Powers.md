# Powers

Powers are actions a player can use during his turn.
A "tapped" power can't be used.
A power used will be "tapped" til the next turn and can't usually be re-used during the current turn.

Powers have a category:
* Exploration
* Technology
* Economy
* Military

At start, each power has a default effect based on its category (fixme: ambigous naming, as Power refers to the action case and the effect attached to the action case).

Cards could be picked to increase powers' effect.
Each card has a category (same as powers) and picking a card would replace the current power effect, based on category, with the effect attached to the card.

[not implemented]Playing a power will usually drop the effect attached to it (the card), and be back to its original default effect.

At the beginning of a new turn, all avalaible powers are refreshed.

## Exploration powers (green)
Based on revealing/hiding cells, they use an "eye symbol" whith white stroke for revealing, black stroke for hidding.
They use the below properties :
* radius: define the radius of the revealed/hidden zone

Default power : Reveal 1 cell (radius: 0) for 0 cost.

## Technology powers (blue)
Based on upgrading others powers, they offers draw capabilities as tech enhancements.
They use the below properties :
* enhancement : list of "enhancement object
   ** enhancment object : ...

## Economic powers
TBD
## Military powers
TBD