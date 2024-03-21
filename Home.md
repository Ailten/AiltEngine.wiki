Welcome to the AiltEngine wiki!

AiltEngine is a toolbox for making video games in JS with canvas html.

example of game make with :
- [Less](https://ailten.itch.io/less)
- [Laser'n Monster](https://ailten.itch.io/lasernmonster)
- [Tackin](https://ailten.itch.io/tackin)
- [Garlic Dungeon](https://ailten.itch.io/garlic-dungeon)
- [Laser Bounce](https://ailten.itch.io/laser-bounce)

The start point is the index.html : load all script js and execute the main function.
initialising the canvas, inputs, levels, audio, update... etc.

after that, the update execute the level's update (every level you define can have an update function,
execute if the level is activated).
all level declarated was managing by Level.js.
in the level loadEntity function of every level, you can initialise every entity you need for this level 
(loadEntity was call when you active the level).

Every entities was managing by Entity.js and every entities can have parameter for details their fonctionality 
(details in comment of Entity.js).
All entities has an idLevel, for drop entities when the level was unactivated.

I know this tool box is not perfect, but I woold like to upgrade it little by little, and I'm enjoing making little game with.