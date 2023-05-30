## Ant colony simulation 

Board class: Represents the colony board. Has methods for creating obstacles, ant breeding points and food points.

Ant class: Represents an automaton ant. Each ant has a position on the board, a search state, a return state, a remaining life time, pheromone strength, and other attributes. The make_move method updates the ant's position based on a given move and checks the surrounding cells to determine the ant's behavior.

The PheromoneBoard class: Represents a map of pheromones on a board. Has a two-dimensional array to store the pheromone levels in each cell and methods to evaporate pheromones over time.

Game classroom: Serves as the game engine that controls the simulation. It initializes the game with a board size, creates the environment by adding obstacles and food points, creates a base for the ants, and generates ants. The run method runs the simulation by iteratively moving ants, updating their positions, and changing the pheromone levels on the pheromone boards. It also handles pheromone evaporation. The generate_nearbase method generates a region near the base.

functions generate_circle_coords and generate_rectangle_coords: These helper functions generate coordinates for obstacles or other shapes on the board.

## Main

Import the necessary modules: numpy, random, time, and visualization.

Next, the Board class is defined to represent the game board. It initializes a two-dimensional grid of size n x m with zeros.
The Board class has three methods:
create_obstacle(self, x, y): Sets the specified cell with coordinates (x, y) on the board as an obstacle (-1).

choose_spawn_point(self, x, y): Sets the specified cell at (x, y) on the board as a spawn point (-2).

choose_food_point(self, x, y): Sets the specified cell with coordinates (x, y) on the board as the food point (-3).

Next, the Ant class is defined to represent the ant in the simulation. It contains various properties and methods related to the ant's behavior.

The Ant class has a pheromone_max attribute that is equal to 1, which represents the maximum pheromone strength for the ant.

The Ant class also has a food_collected class attribute initialized to 0, representing the total amount of food collected by all ants.

The Ant class has an ant_z class attribute initialized to 0, representing the total number of ants created.

The Ant class has an attribute of the board class, initialized as an instance of the Board class of size 100x100.
The Ant class has a __init__ method that is called when an ant object is created. It initializes various attributes of the ant, such as its position, lifespan, pheromone strength, and others. It also increments the ant_z attribute and sets the geni attribute to True for the 500th ant.
The Ant class has a make_move method that is called when an ant wants to move to a new position. It updates the ant's position and checks the state of the neighboring cells. If the ant's lifetime reaches 0, -1 is returned. Otherwise, the updated pheromone strength is returned.
The Ant class has a check_surround method that is called to check the state of a neighboring cell. Based on this state, it updates the ant's search and return state, increases the food_collected attribute if necessary, and adjusts the pheromone strength.
The Ant class has getter properties for the x and y coordinates of the ant's position.
After the Ant class, the Pheromone_board class is defined. It represents the levels of pheromones on the playing field.
The Pheromone_board class has an evaporate method that reduces the level of pheromones on the board based on a given evaporation rate. It also clears cells with very low pheromone levels.
The Pheromone_board class has a create_feromon method that adds a given level of pheromone to a cell with given coordinates.
Next, the Game class is defined, which represents the general simulation.

After defining the Game class, an instance of Game is created with the following code.

The next step involves creating the environment and placing obstacles and food points on the board. Then we create obstacles with defined method create_obstacle. 

Also we create base of ants and set colony: set number of ants and their lifespan.

This loop runs the run method of the Game object 3000 times, simulating the movement and behavior of the ants. After each iteration, the draw_board function from the visualisation module is called to display the current state of the board.

The run method is responsible for executing the behavior of the ants in each step. It iterates through all the ants in the colony, calculates the possible moves for each ant, estimates the attractiveness of those moves, selects a move based on attractiveness, and updates the pheromone levels on the board accordingly.

## Visualisation 

The module imports the necessary functions from the math module and the game module.

Several color constants are defined using RGB values for various board elements, such as search cells, empty cells, food cells, obstacles, ants, base cells, and return cells.

The dimensions of the game screen are set using the FIRESCREEN_WIDTH and FIRESCREEN_HEIGHT variables.

The fire_screen is created using pygame.display.set_mode() with the specified dimensions.

The draw_board() function is designed to draw a board on the screen based on the current state of the simulation.
It receives the parameters screen, board (a two-dimensional array representing the state of the board), height (the number of rows on the board), width (the number of columns on the board), cell_size (the size of each cell in pixels), and maxes (a tuple of arrays representing the maximum values of various parameters).

The function iterates over each cell of the board and assigns a color to it based on its state.
It uses pygame.Surface() to create a surface for each cell and applies the corresponding color to it.

For certain cell states, such as ants or pheromone trails, additional transparency effects are applied based on the maximum values of certain parameters.

The colored surfaces are then blended (i.e. copied) onto the game screen in the appropriate location.

Finally, pygame.display.flip() is called to refresh the display and show the drawn board.
