Draws an arrow made of lines with either Gizmos or Debug.Draw. 

It's possible to customize the arrow color, head size, head angle and head position in the body.

The head position is a normalized value between 0 (origin) and 1 (destination). In case of a fixed distance there is a helper function that can calculate that.

Arrows can be drawn based on origin/destination or origin/direction. Do be aware that the direction's magnitude will be used as the arrow's length.