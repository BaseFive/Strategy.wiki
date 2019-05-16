This project has been inspired by Age of Empires 2: Age of Kings. The game is very early in development and serves mostly as a practice exercise for me as a new developer. Below is a brief description of the current state of the game.

# Units
Movable, killable objects that are selected with the left mouse button and moved with the right mouse button. Multiple selection is achieved by holding CTRL or clicking and dragging. Drag selection however does not show the selection box. Currently, multiple units moving toward the same destination will end up overlapping. Units only include soldiers, as villagers are yet to be added. Units, as well as enemies, are randomly spawned on their own halves of the screen using the Z and X keys for the purpose of quick testing.

## Soldiers
The behaviour of each soldier is based on their individual attack stance, which determines how long it will pursue a target for, as well as whether or not it will attack. When a target is found, the soldier will get into position  and begin to attack. Movement otherwise will result in overlapping of units.

### Swordsmen
Basic soldier that positions itself next to the target and perform a simple melee attack.

### Archers
Medium range units that fire arrows at their targets.

# Enemies
There are currently no computer players, so a temporary `Computer` class with its own units is used. One single enemy is controllable using the mouse and SPACE key in order to experiment with the behaviours of soldiers around it.

# To Do Next
- Make computer attack
- Refine units
- Add villagers