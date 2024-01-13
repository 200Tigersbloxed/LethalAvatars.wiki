Parameters are for having your avatar interact with the game, such as when you're walking or running. These parameters can be accessed by any AnimatorControllers registered on the AvatarControllers in the `Avatar` component.

## List of Parameters

Parameter Name | Parameter Type | Parameter Description
--- | --- | ---
MovementSpeed | `float` | How fast the player is moving
MovingForward | `bool` | If the player is moving forward
IsWalking | `bool` | If the player is walking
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
CurrentEmote | `int` | The emote number being played by the player