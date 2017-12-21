## Conclusion 1 : 
While mapping, when turtlebot arrives at a previously visited location from another route, initially noise is seen in the map(Two point-clouds of the same obstacle are seen in the map, one dislocated from the other). Later on, when the turtlebot identifies the apparently unvisited location as a previously visited location, it optimises the map by discarding the dislocated point-cloud and the noise gets removed. This is termed as Loop Closure. Rtabmap uses loop closure to optimise a map. Always obtain loop closure.
## Conclusion 2 :
Two scans of the same obstacle give better(thick and visible) boundaries in the map.
## Observation 1: 
The obstacle boundary is registered in a better manner(thick and visible) when the obstacle is towards the left of the Kinect IR Camera as compared to the time when the obstacle is to its right.
## Observation 2: 
While traversing close to a rack, (the rack is on the left of turtle), the left and the far away right obstacle boundaries are clearly registered. However, the right ones get all tracey upon approaching them. 
