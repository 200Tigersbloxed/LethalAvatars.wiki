Parameters are for having your avatar interact with the game, such as when you're walking or running. These parameters can be accessed by any AnimatorControllers registered on the AvatarControllers in the `Avatar` component.

## List of Parameters

Parameter Name | Parameter Type | Parameter Description
--- | --- | ---
MovementSpeed | `float` | How fast the player is moving
MovingForward | `bool` | If the player is moving forward
IsWalking | `bool` | If the player is walking
IsSprinting | `bool` | If the player is running
IsExhausted | `bool` | If the player is out of stamina
IsJumping | `bool` | If the player is jumping
IsFallingFromJump | `bool` | If the player is falling after jumping
IsPlayerSliding | `bool` | If the player is sliding
TakingFallDamage | `bool` | If the player is taking fall damage
IsCrouching | `bool` | If the player is crouching
IsFallingNoJump | `bool` | If the player is falling not after jumping
IsMovementHindered | `bool` | If the player cannot move efficiently or at all
IsSinking | `bool` | If the player is sinking
IsUnderwater | `bool` | If the player is underwater
UsingJetpack | `bool` | If the player is using a jetpack
DisablingJetpackControls | `bool` | If the player is disabling a jetpack
IsDead | `bool` | If the player is dead
IsControlled | `bool` | If the player is being controlled (such as by Comedy)
IsClimbing | `bool` | If the player is climbing a ladder
HoldingTwoHandedItem | `bool` | If the player is holding a two-handed item
CanEmote | `bool` | If the player is allowed to emote
Emote | `int` | The emote number being played by the player
ReelingUp | `bool` | If the player is reeling an item up (such as a shovel)
Grabbing | `bool` | If the player is currently holding an item
Level | `int` | The player's current level
HasBeta | `bool` | If the player has a beta badge