# Introduction
This document specifies the technical elements for "Banana".  It describes the software specifications for the project and is meant to be used by programmers to supplement development.

# Gameplay Requirement Specifications
## PLAYER
* PLAYER-001    Player shall be able to move Eilinia horizontally using the A and D keys.
* PLAYER-002    Player shall be able to have Eilinia jump by using the W key.
* PLAYER-003    Player shall be able to have Eilinia drop through applicable platforms (ledges) using the S key (see requirement PLATFORM-003)
* PLAYER-004    Player shall be able to interact with interactable objects by using the E key.
* PLAYER-005    Player shall be able to rewind time for a singular object using the LEFT MOUSE BUTTON if:
  * Player has enough TIME ENERGY
  * The target can be rewound
* PLAYER-006    Player shall be able to reset to the last available checkpoint by using the BACKSPACE key.

## PLATFORMING
* PLATFORM-001  Eilinia shall collide with solid platforms adjacent to her.
  * She will walk on solid platforms (floors).
  * She will walk into solid platforms (walls).
  * She will jump into solid platforms (thick ceilings).
* PLATFORM-002  Eilinia shall be able to jump through thin platforms.  These platforms will be referred to as LEDGES for the rest of this documentation.
  * When below the ledge, Eilinia will jump through the ledge.
  * If Eilinia's position is above the ledge, she will land on the ledge.
  * If Eilinia's position is never above the ledge, she will phase back through the ledge.
* PLATFORM-003  Eilinia shall be able to drop through ledges.
  * When on top of a ledge, the player can press the S key to drop down.
  * Eilinia will fall freely until she reaches the next platform.
    * If the next platform is a ledge and the player is still holding the S key, Eilinia will fall freely through that ledge as well.