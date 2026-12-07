# CSC-122-Submarine-adventure
We're going to make a game about exploring the ocean in a submarine! We will be expanding this project for portfolios 2 and 3, so make sure your code is well organized and extensible.



Here's the rough outline:

The submarine starts on the surface of the ocean and descends
The submarine has a limited supply of oxygen, which depletes as it explores
The submarine can find interesting things underwater, such as treasures
The submarine eventually can return to the surface, where it will restore its oxygen before another adventure


## Motion:


The submarine can move around a grid based environment, in any of the cardinal directions. One tile of movement will occur each turn.

On the player's turn, they may type in W, A, S, or D, to move Up, Left, Down, or Right respectively.

The player can move freely through open ocean, but cannot move against a wall, or against the borders of the level. If the player makes an invalid move, you should display a message explaining why the move didn't work, and let them try again, without wasting their turn (no oxygen should be lost)

Ex)

```
 @  
    #
#####﻿
 
Enter a move: S
     
     
  @ #
#####﻿
 
 
Enter a move: S
You can't move into a wall! Try again!
Enter a move:
```

## The Level and the Camera


You should design a large level (at least 10 x 10 tiles), and use walls to make interesting features, such as the seafloor, cliffs, and coral outcroppings.

The entire level should not be visible at once. On each turn, you should display a 5x5 segment of the level that is centered around the player. If the player moves within 2 tiles of the edge of the level, the camera should not move with the player, so as to maintain the 5x5 size.

(Note that in the example, I'm representing open ocean with a blank tile.)

Ex)
```
  @  
##  #
#####
 
Enter a move: D
﻿﻿
     
     
  @  
#  ##
#####﻿
```
## The Surface and Oxygen


The player should begin the adventure at some designated spot on the surface. They will start with some amount of oxygen, and their current oxygen should be displayed every turn. Every turn will spend oxygen. If the player runs out of oxygen, they lose and the game should return to a main menu that allows them to start over. If the player ever returns to the surface (at any location), their oxygen is refilled.

Ex)
```
~~@~~
    #
   ##
 
Oxygen: 50/50
 
Enter a move: S
   
     
~~~~~
  @ #
   ##
  ###
 
Oxygen: 49/50
```
## Finding Treasure:


The player can find treasure or other interesting objects in the depths.

On the player's turn, they can opt to inspect the area around them.

If there are interesting objects adjacent to the player, information about those objects is displayed. If there is treasure, it is collected and its value is displayed.

Inspecting should not spend the player's turn.



Your game should have several different pieces of treasure, and at least a few interesting objects that don't do anything (a skeleton, a weird plant, etc)



When the player returns to the surface, the value of all pieces of treasure found on that descent are added to their total earnings, which is displayed.
Ex)
```
  ###
   ##
  @ #
  * #
#####
 
Oxygen: 32/50
 
Enter a move: inspect
 
You found a gold coin! (Value: $5)
 
Enter a move:
 
...
 
     
     
~~@~~
    #
   ##
 
You reached the surface!
Oxygen refilled.
Treasure collected:
Gold coin: +$5
Bronze Sword: +$80
Earnings this descent: +$85
 
Total Earnings: $105
 
Oxygen: 50/50
 
Enter a move:
﻿
```
## Other:


When you launch the game or die, you are shown a main menu which allows you to start the game, or quit.



Input should be validated at every step of the game! Invalid input should not spend the player's turn.

# Portfolio 2

## New Areas:
Now, it's time to go deeper. Hidden in the seafloor are paths, leading to caves, ruins, or something else that's interesting to explore. You need to design a second area for your game, which can be accessed by traveling through gaps at the bottom or edges of your existing area. Each area should be a separate object in your code - if you try to have an entire large world exist at once, it will strain your computer's memory and cause performance issues!

```
111
11@
111
 
Enter a move: D
 
222
@22
222
```

Entering an area does not collect treasure, restore oxygen, or anything. It is a continuation of the in progress descent. You're not done until you return to the surface back in area 1!

Make sure your new area is still populated with treasures and stuff to find!

## Bubbles
Going so deep can make your sub run out of oxygen, leaving you in a watery grave. Luckily, scattered throughout the depths are safe areas with additional oxygen.

Touching an oxygen bubble should restore your sub's oxygen, but not collect your treasure. You still have to make it back to the surface for that ;)

Oxygen bubbles are permanent, once the sub leaves the square, the bubble should still be visible.

```
    OO 
   @OOO
       
Oxygen: 50/100
Enter a move: D
 
     OO 
    @OO
 
Oxygen: 100/100
Enter a move: A
 
     OO 
   @OOO
```
Part of this portfolio is making a game that plays reasonably well. Make sure there's enough oxygen available for the sub to explore everything. Not necessarily on one trip though.
## Levers and Doors

Within the ocean, you may find ruins of an ancient civilization, still locked behind ancient mechanisms. There's probably good treasure in there!

Your sub may come across closed doors. While closed, the doors act as solid blocks.

Every door has an index number, corresponding to a lever.

When the sub uses "inspect" near a door, it will tell them what index the door has.

When the sub uses "inspect" near a lever, all doors with a matching index will be opened. Opened doors are treated like empty water.

Using the lever again will close the doors.

```
#####
    |
 @  |
 \  |
#####
 
Enter a move: inspect
 
Lever 4 used! Corrsponding doors have opened
 
#####
    
 @  
 /  
#####
﻿
Enter a move: inspect
 
Lever 4 used! Corrsponding doors have closed
 
#####
    |
 @  |
 \  |
#####



```



# Portfolio 3
To wrap up our game, we want to have some sense of long term progression. To do that, we're going to implement an upgrade system, and the ability to save our game.



First, let's give our submarine some sort of strength it can upgrade.

To do this, we'll need breakable walls.


```
   ##
   ##
  @X 
   X 
#####
``` 
inspect
This wall has a durability of 3


When the player is near a breakable wall, they may inspect to see a durability value for that wall. If the player's "strength" stat is >= that durability, the wall is destroyed, becoming open ocean. Otherwise, it acts like a wall.



When the player returns to the surface, they may spend their money on upgrades.

Increase oxygen supply
Increase camera range
Increase strength


When on the surface, the player's existing stats should be displayed, then they should be given an option to purchase one of these upgrades, spending money from the total amount they've earned so far.



Finally, while on the surface, the player may choose to save their game. This should create a file, which saves the player's current position, stats, money, and the state of the world. The last bit means that it keeps track of which treasures have been collected, the state of each lever/door, and if a breakable wall has been destroyed.



When the player closes the program and relaunches it, they will be given the option to load a save, which should return them to exactly where they left off.
