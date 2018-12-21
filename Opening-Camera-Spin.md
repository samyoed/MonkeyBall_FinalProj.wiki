Before the timer in starts, the camera does two 360 spins around the entire, allowing the player to see the everything before they start.

To get this camera movement to look right, there are three important objects that have their own code. Object A is the parent of B, and B is the parent of C. When looking at these three objects from the side, they should be spaced out where Object B is directly above object A.  Object C is the same height as object B, and perpendicular to object B and A.

Each object has an individual script. The individual scripts will make: 

-Object A slowly move down. 

-Object B spin around 360 degrees. 

-Object C start rotated looking down, and slowly orient back to 0 degrees.

In addition to this, each script has a timer that last the same length. Each rotation and vertical movement are mathematically planned so that it levels out back at the start once the timer hits zero.

The games camera is also attached to object C. Once the timer runs out, it moves to focus on the player.

