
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
   #### Attributes:
   * List<GameElement> elements  - a list of what GameElements are currently on the GameSquare  
   * List<GameObject> objects    - a list of what GameObjects are currently on the GameSquare
   * Point coordinates        - the coordinates in the GameMap of the GameSquare
   * boolean playerOccupied   - whether or not there is a player on the GameSquare

### GameElement
* Are the raw elements to be mined
* Any other type of resource that can be mined in the GameSquare or found on it
* Are also map features such as; boulders, water, foliage, the dirt, regolith or soil
   #### Attributes:
   * String name     - the name of the element
   * int difficulty  - how difficult the element is to mine or to breakdown/move scale of 1..5
   * int value       - how much it is worth to the player scale of 1..5
   * int rarity      - how common it occurs in the map scale of 1..5

[List of GameElements](https://github.com/lide128/xPMOG/wiki/List-of-Game-Elements)

### GameObject
* Usually interactive
* Including the player and other players
* Machines, mining machines, transportation
* Found components, programming additions
* Items