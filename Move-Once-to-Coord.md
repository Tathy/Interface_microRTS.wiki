Move Once to Coord works in the same method as [Move to Coord](https://github.com/Tathy/Interface_microRTS/wiki/Move-to-Coord), sending a specific type of units to a coordinate x and y. However, there are two new behaviors that differ this command from the other. Move Once to Coord sends a quantity of pre-defined units to the coordinates, and when one of these units reached the coordinates, the command is disabled. It means the command will not execute any action after being disabled. The textual structure is showed as:

### moveOnceToCoord(`<Type>`,`<x-coordinate>`,`<y-coordinate>`,`<Quantity>`)

The interfaces simplify the process showing the options graphically, according to the picture below.

![MoveOnce](imagens/Move_Once_to_Coord_1.png)


In commands like that, when you need to define coordinates, keep in mind how the coordinates are defined in the MicroRTS. The picture below shows an example in a map of size 8x8. 

![Coordinates](imagens/coordinates_1.png)