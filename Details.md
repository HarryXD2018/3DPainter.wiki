# Principle of Infinite Canvas
There are 3 coordinates -- the coordinate for the screen (c1), for the canvas (c2), and for 3d result (c3). `interaction.py` defines functions to convert between coordinates. 

The finger location is estimated with the c1 coordinate. 

The origin point of c2 is changing while expanding the canvas. The mean purpose of the c2 coordinate is to display the canvas at the right location. 

The c3 coordinate is the real-world coordinate, which is used for plotting both 2d and 3d results. 

The relationship of coordinates and layers are c1 to `img`, c2 to `plain`, and c3 to `plain` as well. 