Step 1: First we are importing the necessary libraries.

After that, we are defining the width and height of the window in which the game will be played.
And define the color in RGB format that we are going to use in our game for displaying text.

Step 2: After importing libraries we need to initialize Pygame using pygame.init() method. 

Create a game window using the width and height defined in the previous step.
Here pygame.time.Clock() will be used further in the main logic of the game to change the speed of the snake.

Step 3: Initialize snake position and its size.

After initializing snake position, initialize the fruit position randomly anywhere in the defined height and width.
By setting direction to RIGHT we ensure that, whenever a user runs the program/game, the snake must move right to the screen.

