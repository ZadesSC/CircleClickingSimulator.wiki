From Osu!'s format there are 4 types of sliders: Linear, Catmull, Bezier, and Pass-through.  They are denoted by L, C, B, and P respectively in the beatmap files.

Catmull and Bezier follow their respective spline equations.

Pass-through sliders are simply arcs of an circle constructed by 3 points that goes from one point, passes through another, and ends at the 3rd point.  Any pass-through that goes above 3 points instantly becomes a Bezier.

Linear is just a straight line connecting 2 points.