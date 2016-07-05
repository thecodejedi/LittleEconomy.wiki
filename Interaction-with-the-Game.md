# Landscape & Map
The main view of the Game is a 3d Model of randomly generated country.
The Size can be defined during setup of the game.

The map is shaped rectangular and the map is also separated rectangular.
The camera can be moved around freely.

Every tile can contain one Building of one company. 
Buying Buildings can only be done if you don't have a building already in that tile. The selling company than can build a building in that tile again.

The player can decide between 2 different views on the map:
* 3D graphic mode with Buildings etc
* Resource View, which shows all the natural resources on the map
In both views a overlay Menu is shown as well as the terrain

There are multiple Regions on the map, having different properties:
* Industrial Area
Boosts Industrie but no retail
Low wages

* Country Side
Moderate Industrie
Moderate Retail
Moderate Wages

* City
Low Industry but boosted retail
High Wages

* Uninhabitable zone
Nothing can be built here

# Buildings
## Create a new building
The player has to option to create a new Building by selecting the Building type from the menu. He has to select a valid spot for this Building Type. Every Building type needs different values from the Tile where they can be placed. If the company already owns a building in that tile it can not create a new one there.

## Removing buildings
Every owned building can be removed by paying a destruction fee.

## Reuse/Upgrade buildings
Buildings can change type or can be upgraded by paying a construction fee.

## Sell/Buy Buildings
Every building can be bought or sold by any company at any time but it has to change owner, so some company has to pay for it.
Unowned buildings can be bought at any time.

## Interior
Depending on the building type