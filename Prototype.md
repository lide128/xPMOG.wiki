# Prototype
A proof of concept in Java to test out ideas

## Code Organization
* Main 
* Player
* Envrionment
  - GenerateMap
  - GameMap
  - GameSquare
  - GameElement
* System
  - GameObject

## Game Mechanics

### The Game Map
* The basic component of the map is the GameSquare
* The playable area is a 10 by 15 region of GameSquares
   #### Coordinate System
   * Origin (0, 0) is in the lower right hand corner
   * x is the horizontal axis, and y is the vertical axis

### GameSquare
* A square element of playable space that can be occupied with 0..n GameElements or GameObjects

### GameElement
* Are the raw elements to be mined
* Any other type of resource that can be mined in the GameSquare or found on it
* Are also map features such as; boulders, water, foliage, the dirt, regolith or soil
   #### Attributes:
   * 1. String name     - the name of the element
   * 2. int difficulty  - how difficult the element is to mine or to breakdown/move scale of 1..5
   * 3. int value       - how much it is worth to the player scale of 1..5

### GameObject
* Usually interactive
* Including the player and other players
* Machines, mining machines, transportation
* Found components, programming additions
* Items