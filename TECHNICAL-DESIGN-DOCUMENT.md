# Introduction
This document specifies the technical elements for "Banana".  It describes the software specifications for the project and is meant to be used by programmers to supplement development.

# Gameplay Requirement Specifications
## SYSTEM
* SYSTEM-001   The game shall have its Frames Per Second (FPS) capped at TBD.
* SYSTEM-002   Upon succeeding the non-final level, the game shall load a new level.
* SYSTEM-003   The game shall have 3 unique levels:
  * The first cycle, which acts as a tutorial.
  * The second cycle, which shows that Chronos has attempted to future proof Eilinia's journey.
  * The third (final) cycle, which shows that Chronos has taken extreme measures to prevent Eilinia's arrival.

## PLAYER
* PLAYER-001    Player shall be able to move Eilinia horizontally using the A and D keys.
* PLAYER-002    Player shall be able to have Eilinia jump by using the W key.
* PLAYER-003    Player shall be able to have Eilinia drop through applicable platforms (ledges) using the S key (see requirement PLATFORM-003)
* PLAYER-004    Player shall be able to interact with interactable objects by using the E key.
* PLAYER-005    Player shall be able to rewind time for a singular object using the LEFT MOUSE BUTTON if (see TIME requirements for further details):
  * Player has enough TIME ENERGY
  * The target can be rewound
* PLAYER-006    Player shall be able to reset to the last available checkpoint by using the BACKSPACE key.
* PLAYER-007    Player shall have TBD units of Time Energy.
* PLAYER-008    When the player has not rewound time for TBD seconds, they shall regain Time Energy at the rate of TBD.
* PLAYER-009    Interacting with an hour glass shall restore TBD Time Energy for the player.
* PLAYER-010    Player shall see their Time Energy available.
* PLAYER-011    If the Player were to fail the level, they shall reset to the last available checkpoint.

## PLATFORMING
* PLATFORM-001  Eilinia shall collide with solid platforms adjacent to her.
  * She shall walk on solid platforms (floors).
  * She shall walk into solid platforms (walls).
  * She shall jump into solid platforms (thick ceilings).
* PLATFORM-002  Eilinia shall be able to jump through thin platforms.  These platforms shall be referred to as LEDGES for the rest of this document.
  * When below the ledge, Eilinia shall jump through the ledge.
  * If Eilinia's position is above the ledge, she shall land on the ledge.
  * If Eilinia's position is never above the ledge, she shall phase back through the ledge.
* PLATFORM-003  Eilinia shall be able to drop through ledges.
  * When on top of a ledge, the player can press the S key to drop down.
  * Eilinia shall  fall freely until she reaches the next platform.
    * If the next platform is a ledge and the player is still holding the S key, Eilinia shall fall freely through that ledge as well.

## TIME
* TIME-001    Objects shall have a boolean value to distinguish whether they can or cannot have their time manipulated.  Objects that can have their time manipulated shall be referred to as SYNCHRONOUS OBJECTS for the rest of this document.
* TIME-002    Synchronous Objects shall have a queue tracking their position and secondary information (such as Object States).  This queue shall be referred to as POSITION HISTORY for the rest of this document.
* TIME-003    Synchronous Objects shall  query their position into their Position History every TBD seconds.
* TIME-004    A Synchronous Object's Position History shall l have a maximum queue size of TBD positions.
* TIME-005    Synchronous Objects shall  stop querying their position into their Position History when the object has been still for TBD seconds.
* TIME-006    When a Synchronous Object's Position History is full, the first index of the queue shall be popped, and the newest position shall be pushed onto the queue.
* TIME-007    When a Synchronous Object is being rewound, that object shall stop querying their position until rewinding has stopped.

## OBSTACLES
### TIME BLOCK
A TIME BLOCK is a SYNCHRONOUS OBJECT that when touched is destroyed after N seconds.
* OBSTTB-001  Time Blocks are Synchronous Objects.
* OBSTTB-002  Time Blocks have three object states:
  * Idle - The state when a Time Block is not yet activated.
  * Activated - The state when a Time Block has been touched.
  * Expired - The state after the post activation duration has been completed.
* OBSTTB-003  Time Blocks have an integer value DURATION, defined as the number of seconds post activation until the Time Block has expired.
* OBSTTB-004  When a Time Block is being rewound, it shall also take up the state it was in previously.
  * EXAMPLE:  A Time Block was Activated and Expired after 3 seconds.  
    * Eilinia rewinds time for 2 seconds.  The Time Block shall now be in its Activation State and expire after 2 seconds.
    * Eilinia rewinds time for 4 seconds.  The Time Block shall now be in its Idle State.
### GEAR BLOCK
A GEAR BLOCK is a SYNCHRONOUS OBJECT that travels along a rail.
* OBSTGB-001 Gear Blocks are Synchronous Objects.
* OBSTGB-002 Time Blocks shall travel along it's respective rail at a linear speed.
* OBSTGB-003 Time Blocks shall have a float value SPEED, defined as the speed the Time Block travels.
   