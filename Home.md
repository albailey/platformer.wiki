This wiki is temporarily being used to describe the current and next steps for this platformer engine:

Current:
  Basic joypad input (left, right, up down)

Next:   
  Acceleration and Friction 



### Friction
  Friction applies to the movement of the player when the joypad is released.
  Friction can also affect the ability to start moving from a standstill.
  Different surfaces can have different friction. For example: "ground" would have more friction than "ice".
  Different states (like jumping) can have different friction (ie: air).

  Formula:
     LEFT:  (if previously travelling right, apply friction).  Then apply acceleration to velocity. 
     RIGHT:  (if previously travelling left, apply friction).  Then apply acceleration to velocity. 
     NEITHER PRESSED:  Apply friction.
     
    Friction can only reduce the velocity to zero.
    Velocity has an absolute max value.
    Velocity is added to player position each frame.
    
 



