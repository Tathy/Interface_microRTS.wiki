In this section, we define some important information about the MicroRTS and which units, obstacles, and possibilities you can find. The image below shows a typical MicroRTS map:

![Simple MicroRTS' Screen](imagens/microRTS_screen_1.png)

### Map Geography 
By default, the MicroRTS' map is a gridded square as shown by the picture above, and contains some elements.

![geo1](imagens/geo_map_1.png): Cells in black are considered empty positions. It means that units can move freely to these positions or build some structure there.

![geo2](imagens/geo_map_2.png): Cells colored as light-green are called sources and they can be collected by units called _Workers_. Resources are special elements in the maps used to build structures or train units. They are non-renewable, which means that once the player collects all quantity of resources available (the number displayed in the light-green cell appoints how many resources it contains) the original place where the resource was, is turned into an empty position.

![geo3](imagens/geo_map_3.png): Cells colored as dark-green are fixed obstacles in the map and can't be removed. Units can't cross through obstacles or destroy them. However, ranged units (we will introduce these units later) can attack over.

### Units' Characteristics 
* **Cost**: The number of resources necessary for training units or build structures.
* **Hit Points (HP)**: Correspond to the amount of damage a unit or structure can suffer. If the HP reaches zero, the units or structure is removed do the game.
* **Range**: Distance that a unit can interact with another. It is important because defining the attack distance, for example.
* **Damage**: The quantity of HP subtracted from a unit when the attacker performs an attack action.

### Structures 
![geo3](imagens/barrack_1.png) **Barracks**: This structure trains three kinds of special units: Light, heavy, and ranged. His status is:
* Cost: 5 resources 
* HP: 4 points

![geo3](imagens/base_1.png):

### Units
![geo3](imagens/worker.png)
![geo3](imagens/light.png)
![geo3](imagens/ranged.png)
![geo3](imagens/heavy.png)

### Basic Target Definitions

### Attack Directions
***

In resume, the units, maps, and options allowed in MicroRTS are:
![Original image from default repository](https://raw.githubusercontent.com/santiontanon/microrts/master/help.png)

> _Image linked from [Original MicroRTS' Github](https://github.com/santiontanon/microrts)_