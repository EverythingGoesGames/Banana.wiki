# Introduction
This document specifies the technical elements for "Banana".  It describes the software specifications for the project and is meant to be used by programmers to supplement development.

# Gameplay Requirement Specifications
## SYSTEM
* SYSTEM-001   The game shall have its Frames Per Second (FPS) capped at TBD.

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
* PLAYER-008    When the player has not rewound time for TBD seconds, they will regain Time Energy at the rate of TBD.
* PLAYER-009    Interacting with an hour glass will restore TBD Time Energy for the player.
* PLAYER-010    Player shall see their Time Energy available.
* PLAYER-011    If the Player were to fail the level, they shall reset to the last available checkpoint.

## PLATFORMING
* PLATFORM-001  Eilinia shall collide with solid platforms adjacent to her.
  * She will walk on solid platforms (floors).
  * She will walk into solid platforms (walls).
  * She will jump into solid platforms (thick ceilings).
* PLATFORM-002  Eilinia shall be able to jump through thin platforms.  These platforms will be referred to as LEDGES for the rest of this document.
  * When below the ledge, Eilinia will jump through the ledge.
  * If Eilinia's position is above the ledge, she will land on the ledge.
  * If Eilinia's position is never above the ledge, she will phase back through the ledge.
* PLATFORM-003  Eilinia shall be able to drop through ledges.
  * When on top of a ledge, the player can press the S key to drop down.
  * Eilinia will fall freely until she reaches the next platform.
    * If the next platform is a ledge and the player is still holding the S key, Eilinia will fall freely through that ledge as well.

## TIME
* TIME-001    Objects shall have a boolean value to distinguish whether they can or cannot have their time manipulated.  Objects that can have their time manipulated will be referred to as SYNCHRONOUS OBJECTS for the rest of this document.
* TIME-002    Synchronous Objects shall have a queue tracking their position.  This queue will be referred to as POSITION HISTORY for the rest of this document.
* TIME-003    Synchronous Objects will query their position into their Position History every TBD seconds.
* TIME-004    A Synchronous Object's Position History will have a maximum queue size of TBD positions.
* TIME-005    Synchronous Objects will stop querying their position into their Position History when the object has been still for TBD seconds.
* TIME-006    When a Synchronous Object's Position History is full, the first index of the queue will be popped, and the newest position will be pushed onto the queue.
* TIME-007    When a Synchronous Object is being rewound, that object will stop querying their position until rewinding has stopped.