The skill descriptions should ideally include lore, gameplay, and implementation.

Skill Design Example:
# Skill Name

***
### Gameplay

This skill will allow the player to do flips...

### Lore 

The player character is very athletic and it makes sense that they can do flips...

### Implementation

* Jump twice
* Not allowed while climbing
* Must be in air to perform flip

...

Using a predefined animation making the camera flip 360 degrees backwards...

# Phantom Stride

***
### Gameplay

This skill will allow the player to leap forward disregarding gravity. Reaching otherwise unreachable places.

### Lore 

Using <Insert name of phantom power> the player is compressed into a shadow orb that can move a short distance before reconstructing the player in a new location

### Implementation

* Disable movement while in transition
* Collision box detection for destination should allow standing position
* Place particles along traveled path
* No collision tunneling allowed. Should stop at intersecting colliders
* Cooldown: 5s
* Max Distance: 7m

...

Using a predefined animation making the camera flip 360 degrees backwards...