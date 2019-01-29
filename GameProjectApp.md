GameProjectApp is the main class of this project.
it handles all the mayor functions, like setting up the game and getting input from the player.
the game window is set to 1440x900 and the gameMenu from FXGL is disabled. 

InitGame set the config class, the tileSize, the entityfactory, gameWorldEntity class and the viewPort
i have chosen to not run InitBackground, since it doesn't work when running the .jar, it cant find the 
required textuer.

initUI sets the first UI nodes, which are 3 buttons making the player choose between 3 races, but only Human is implemented in 0.1 
Whent that choice is made, 3 new buttons replaces the 3 race buttons, these represent 3 professions/classes but only Warrior is implemented in 0.1
once that choice is made the buttons are removed and the game world is set and a new player Entity is build and attached to the screen. the inputs are loaded and the basicInfoView, equipmentView and inventoryView is added as UI nodes. Then a 2d array is populated with lists of enemies with the gameWorldEntities.loadEnemies method

createPlayer builds a player Entity from PlayerComponent, professionComponent and RaceComponent which are set when clicking a button in the second choice

initNewInput sets the player inputs. these are set after PlayerComponent is created since the input calls methods in PlayerComponent. the inputs are the arrow keys and they move the player in a corresponding direction

onUpdate checks to see if the player entity has exceeded the map size and calls the worldTransistion method with the next map and the location the player entity should be set. If the player exceeds the right side of the map, the map to the right of the current map is loaded. The map consists of a grid with x and y coordinate and written as "world(x,y).json" where x and y are saved as currentX and currentY and updated appropriately when the player exceeds the bound of the current map.

worldTransistion set a new lvl with setLevelFromMap, then creates a builds a new player entity and builds the enemies appropriate of the map, and then reinstates the collisionhandler. 

createEnemy builds a new enemy entity based on current map and type of enemy

initPhysics sets gravity to 0. Since this is a topdown game any gravity would make any entity with physics fall off the screen. It then creates a new collisionhandler.

newCollisionHandler creates 2 collisionhandlers one for collisions between player and enemy entities and the other between player and chest entities, but chests hasn't been implemented yet.
On player and enemy collision the battle method is called

Battle pauses the inputs, saves the location of the player before transitioning to the battle map, since all entities are removed between maps a new player entity is build and a number of enemy entities are also build depending on which enemy the player collided with then it call createBattleUI

createBattleUI creates 2 buttons, attack and defend. Both buttons call playerAction with the buttons text as parameter

playerAction checks if the player has selected an enemy entity, if the player has then if attack is clicked it will check a random roll + the players attack bonus against the enemy's armor, if above the attack hits, an explosion is build on the enemy and the enemy takes an amount of damage from the player based on lvl and weapon, if this drops the enemy down to 0 or below health it is removed and the player is rewarded exp, then the enemy is removed. If there are no more enemies on the map the battleEnd method is called.
if the player clicked the defend button, the player recieves only half damage from the enemies.
on either button being clicked the enemyTurn method is called

enemyTurn, each enemy on the map attacks the player with their preffered attack, in 0.1 every enemy type has only a physical attack. their attack is checked againt the player's armor if above the enemy hits the player and the player takes damage from the enemy and and explosion is build on the player

battleEnd removed the 2 battle buttons, removed the enemy the player collided with from the list of enemies in enemies. The map is set back to the current map.

rollDice chooses a random number a number of times adds them together then adds the attack bonus and return the result

main calls launch
