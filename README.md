Orbit.py and blueprint.py use semi-implicit Euler integration with O(n^2). This is the most basic implementation, or at least he most intuitive one I came up with.
I can get about 300 bodies at a fair but choppy fps. 

NumpyGravity, as the name suggests, is just the acceleration equation written in NumPy. I did this just to learn NumPy. It currently doesn't have collisions, so it can run 1,000 at a fair FPS,
but still this method has n^2 operations. To get this down, we need to make some sort of data tree, origionally i tried making a quadtree; I got the core structure of it, but I need to learn a lot more to make it functional
