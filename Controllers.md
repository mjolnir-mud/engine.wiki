Provided by the [`controllers plugin`](), controllers are responsible for handling interactions from the player. A 
controller implements the [`Controller`]() interface.

Controllers can be used to build any number of different functionalities into a game. For example, one could build
a message board controller, complete with in-game post editor. Another example would be a controller that allows
players to enter an "afk" mode, where they can still receive messages, but their character is otherwise removed from
the game world.

The default [`GameController`]() provided in the template is a simple example of a controller that passes player input
to the command parser. Other more complex controller examples can be found in the [`accounts plugin`]().

Controllers should gracefully handle errors, and should not panic. If a controller encounters an error, it should
return the error to the caller. Panics will cause the game to crash, and should be avoided at all costs.
