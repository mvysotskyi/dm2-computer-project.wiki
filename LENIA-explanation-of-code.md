### LENIA explanation of code

## Visualisation

The necessary modules have been imported:
numpy for numerical operations
pygame for visualization
Lenia from the lenia module, which represents the Lenia cellular automaton
multiprocessing for parallel processing
imageio for creating GIF animations
Image from the PIL library for manipulating images

The LeniaVisualizer class is defined. It initializes the necessary attributes, including a lenia instance, screen_width, and screen_height. It also customizes the Pygame screen.

The __draw method is defined. It sets the window's caption, fills the screen with black, converts the Lenia world to a three-dimensional RGB array, scales the array values to the range 0-255, creates a Pygame surface from the array, and displays it on the screen. The commented code using pygame.draw.rect is an alternative way to draw each cell as a rectangle.

The run method is defined as the main visualization loop. It repeatedly calls __draw, advances the Lenia world one step with self.lenia.next(), and limits the frame rate to 30 frames per second with self.clock.tick(30). It also captures each frame, converts it to a PIL image, and stores it in a frame list. The loop runs for a predefined number of iterations (1000 in this case).

After the main rendering cycle, the list of frames is saved as a GIF animation using imageio.mimsave.

Block if __name__ == '__main__': creates an instance of the Lenia class, configures the LeniaVisualizer with the Lenia instance, and determines the number of processes to be processed in parallel (based on the number of processors). Then it creates a multiprocessing.Pool and uses pool.map to execute visualizer.run() for each process in parallel.
Finally, pool.close() and pool.join() are used to properly close and merge the processes.
```python
'''
Visualization module for Lenia using Pygame
'''

# Importing all of the necessary modules
import numpy as np
import pygame
from lenia import Lenia
import multiprocessing
import imageio
from PIL import Image


class LeniaVisualizer(object):
    '''
    Visualizing for LeniaVisualizer class using Pygame
    '''
    def __init__(self, lenia: Lenia, screen_width: int = 512, screen_height: int = 512):
        '''
        Initialization Visu class \

        It initializaes of all the necessary attributes
        '''
        self.lenia = lenia
        self.screen_width = screen_width
        self.screen_height = screen_height
        self.screen = pygame.display.set_mode((screen_width, screen_height))
        self.clock = pygame.time.Clock()

    def __draw(self):
        pygame.display.set_caption('Lenia')
        self.screen.fill((0, 0, 0)) # Makes black screen
        # Draws the world
        cell_size = self.screen_width // self.lenia.size
        world = np.dstack(self.lenia.world) # Makes '3D-array for RGB visualization'
        world *= 255 # Scalar multiplying
        surf = pygame.surfarray.make_surface(world)
        self.screen.blit(surf, (0, 0))
        # for x in range(self.lenia.size):
        #     for y in range(self.lenia.size):
        #         # color = world[x, y] * 255
        #         pygame.draw.rect(self.screen, tuple(world[x, y]), (x * cell_size, y * cell_size, cell_size, cell_size))
        pygame.display.update()

    def run(self):
        '''
        Main loop for the visualization
        '''
        frames = []
        for _ in range(1000):

        # while True:
            self.__draw()
            self.lenia.next()
            self.clock.tick(30)

            frame = pygame.surfarray.array3d(self.screen)
            frame = Image.fromarray(frame)
            frames.append(frame)

            for event in pygame.event.get():
                if event.type == pygame.QUIT:
                    pygame.quit()
                    quit()
            # frame = self.screen.copy()
            # frames.append(frame)

        imageio.mimsave('lenia.gif', frames)

        # pygame.quit()
        # quit()


if __name__ == '__main__':
    _lenia = Lenia(pattern = 'pacman', size = 512, scale = 2, start_x = 5, start_y = 5)
    visualizer = LeniaVisualizer(_lenia, screen_height = 512, screen_width = 512)

    num_processes = multiprocessing.cpu_count()
    pool = multiprocessing.Pool(processes = num_processes)
    pool.map(visualizer.run(), range(num_processes))
    pool.close()
    pool.join()

```