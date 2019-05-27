This project has been inspired by Age of Empires 2: Age of Kings. The game is very early in development and serves mostly as a practice exercise for me as a new developer. Below is a brief description of the current state of the game.

# Units
Movable, killable objects that are selected with the left mouse button and moved with the right mouse button. Multiple selection is achieved by holding CTRL or clicking and dragging. Drag selection however does not show the selection box. Currently, multiple units moving toward the same destination will end up overlapping. Units, as well as enemies, are randomly spawned on their own halves of the screen using the Z, X, A and S keys for the purpose of quick testing.

## Soldiers
The behaviour of each soldier is based on its individual attack stance, which determines how long it will pursue a target for, as well as whether or not it will attack. Targets are found when within a soldier's range of sight, but can also be explicitly chosen using the right mouse button.

### Swordsmen
Melee unit that positions itself next to its target. It is spawned with the Z key while enemy soldiers are spawned with the X key.

### Archers
Medium range unit that fires arrows at its target. It is spawned with the A key while enemy archers are spawned with the S key.

# Enemies
There are currently no computer players, so a temporary `Computer` class with its own units is used. All enemy soldiers are on aggressive stance and will attack the nearest units.

# Structures
Buildings belonging to the player or computer that either attack or help in some way.

### Guard Towers
Towers that fire arrows at nearby enemies. Currently only available to the player, who can only spawn one by pressing the C key.

# To Do Next
- Add villagers