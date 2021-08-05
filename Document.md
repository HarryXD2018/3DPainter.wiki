# A Brief Introduction to Each Script
## HandTrackingModule.py
In `HandTrackingModule.py`, hand landmarks are extracted by `mediapipe` in a normalized 3-dimensional coordinate, with which each finger's status is computed.

## 3DPainter.py
This is the main file in this repo. 
* `display_init()` will generate the bottoms and texts in the Window. 

* `on_EVENT_LBUTTONDOWN()` is in charge of mouse interactions -- firstly capture the coordinate of the clicked mouse, then execute if the mouse is in a certain region. 

* `save_photo()` function saves the 2d result without the bottoms. 


## util3d.py
`util3d.py` contains `matplotlib` APIs to initialize the plot, and to draw 3d lines and spheres. `util3d.py` visualizes the 3d model during the painting progress, while the `gen3d.py` will generate the `ply` file based on the `trace.txt` recorded in `3DPainter.py`. 

## interaction.py
`interaction.py` contains the function to switch painting modes. There are 3 boolean variables: `opt.preview3d`, `opt.view3d` and `opt.export3d` namely. They are respectively in charge of:
- matplotlib 3d preview while running the program,
- the point cloud result after running,
- if the point cloud result export to `ply` file. 

## gen3d.py
`gen3d.py` will generate the `ply` file based on the `trace.txt` recorded in `3DPainter.py`. It also contains `numpy` based API to generate point cloud shapes like line, dot, sphere, and so on. 

Actually, function `pc_text` in `gen3d.py` can generate any string to point cloud format.

## view3d.py
`view3d.py` is an open3d template that you can easily browse the `ply` file you just generated. 