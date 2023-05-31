## Ant colony simulation 

Board class: Represents the colony board. Has methods for creating obstacles, ant breeding points and food points.

Ant class: Represents an automaton ant. Each ant has a position on the board, a search state, a return state, a remaining life time, pheromone strength, and other attributes. The make_move method updates the ant's position based on a given move and checks the surrounding cells to determine the ant's behavior.

The PheromoneBoard class: Represents a map of pheromones on a board. Has a two-dimensional array to store the pheromone levels in each cell and methods to evaporate pheromones over time.

Game classroom: Serves as the game engine that controls the simulation. It initializes the game with a board size, creates the environment by adding obstacles and food points, creates a base for the ants, and generates ants. The run method runs the simulation by iteratively moving ants, updating their positions, and changing the pheromone levels on the pheromone boards. It also handles pheromone evaporation. The generate_nearbase method generates a region near the base.

functions generate_circle_coords and generate_rectangle_coords: These helper functions generate coordinates for obstacles or other shapes on the board.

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

![Example of simulation](https://drive.google.com/file/d/1HzPWqubXGZOnbD1g80CBBmCFKFof_Lsx/view?usp=share_link)
