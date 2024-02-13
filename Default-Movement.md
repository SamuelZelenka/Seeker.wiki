Create a input system compatible with keyboard + mouse and game pad support.

***

### Sneaking
Walking is the default state.

Multipliers:
* **Speed Multiplier** = 1x
* **Sound Distance Multiplier** = 1x

***

### Sprinting
Sprinting should be done using Shift(Default) or B(Default) on gamepad(XBOX).

Multipliers:
* **Speed Multiplier** = 1.8x
* **Sound Distance** = 5x

***

### Crouching
Crouching is done by holding CTRL or X(Default) on gamepad(XBOX)

Multipliers:
* **Speed Multiplier** = 0.3x
* **Sound Distance Multiplier** = 0.2x

***

### Climbing

Climbing is a separate controller state disabling crouching and sprinting from the move set. 

* if player jumps on ladder the character should jump away from the ladder in the direction the player is facing. 

* if the player jumps while facing the ladder the player jumps backwards in the face direction.

* if the player is facing upwards while climbing the velocity in the up(Y-axis) direction should be faster depending on how much the player is looking upwards. Same for downwards.

* The player should have full XZ-plane movement while climbing to be able to easily move out of the bounding box of the climbable trigger.

* if no move input is received the character shall remain stationary at it's current position. no sliding.

Multipliers:
* **Speed Multiplier** = 0-2x determined by yaw angle of the camera
* **Sound Distance Multiplier** = 2x