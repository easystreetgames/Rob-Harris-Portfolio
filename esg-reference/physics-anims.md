# Physics Anims

Physics anims provide Box2D-based physics simulation using Planck.js. Create physics worlds, rigid bodies, forces, impulses, springs, joints, and collision handling.

**Note:** All anims inherit [basic anim parameters](./core-anims.md#basic-anim-parameters) (wait, in, out, block, destroy, reset, make, set) which are not repeated in each section below.

## physics

Creates a physics world with gravity, substeps, and debug visualization. Should be attached to a container or empty object to manage physics simulation.

### Parameters for physics

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- gravity / g (float): gravity magnitude in m/s² (default: 9.8)
- gravityAngle / gAngle (float): gravity direction in degrees, 90 = down (default: 90)
- substeps (int): number of physics substeps for accuracy (default: 1)
- debug / showDebug (boolean): show debug visualization of bodies, fixtures, and joints
- paused (boolean): pause physics simulation
- pauseOn (string): event that pauses the simulation; bodies freeze in place and keep their velocity (default: physics.stop)
- resumeOn (string): event that resumes the simulation from where it paused, without replaying the paused time (default: physics.start)

### Example: physics

```script
// Basic physics world with default gravity
Container(
  physics()
)
```

```script
// Low gravity environment with debug visualization
Container(
  physics(gravity=1.6 gravityAngle=90 debug)
)
```

```script
// Zero gravity space simulation
Container(
  physics(gravity=0)
)
```

```script
// Custom gravity direction (sideways gravity)
Container(
  physics(gravity=9.8 gravityAngle=0)
)
```

```script
// Stop physics for 5 seconds, then start it again
_(id=world
  physics()
  Circle(id=ball r=20 y=-300 color=red body())
)
_(anim(wait=500 out=physics.stop))
_(anim(wait=5500 out=physics.start))
```

## body

Makes a GameObject a physics body with mass, friction, and restitution. Automatically creates appropriate shapes (circle, box, polygon) based on the object type.

### Parameters for body

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- mass / m (float): mass in kilograms (default: 1.0)
- friction / fric (float): surface friction coefficient 0-1 (default: 0.5)
- restitution / bounce / rest (float): bounciness coefficient 0-1 (default: 0.5)
- drag / frictionAir (float): linear damping/air resistance (default: 0)
- fixed / static (boolean): if true, creates immovable static body (default: false)
- vx / velocityX (float): initial velocity in m/s along x-axis (default: 0)
- vy / velocityY (float): initial velocity in m/s along y-axis (default: 0)
- angularVelocity / angVel (float): initial rotation velocity in degrees/s (default: 0)
- sensor (boolean): if true, body detects collisions but doesn't respond physically (default: false)
- box / rect (boolean): force box shape instead of auto-detecting from object type (default: false)

### Example: body

```script
// Bouncing ball with high restitution
Circle(x=400 y=100 radius=30
  body(mass=1.0 restitution=0.8)
)
```

```script
// Static ground platform
Rectangle(x=400 y=550 width=600 height=50
  body(fixed)
)
```

```script
// Moving object with initial velocity
Circle(x=200 y=300 radius=20
  body(mass=0.5 vx=5 vy=-10)
)
```

```script
// Sensor body (ghost collision)
Rectangle(x=400 y=300 width=100 height=100
  body(sensor)
  contact(onStart='trigger-event')
)
```

```script
// Polygon physics body
Polygon(points='0,0 50,0 25,50'
  body(mass=2.0 friction=0.8)
)
```

## force

Apply continuous forces to physics bodies. Forces accumulate and are affected by mass. Supports magnitude/angle specification, local/world space, wave oscillation, and easing curves.

The force is pushed once per fixed physics step (60 a second), not once per frame, so the result is the same at any frame rate. Its clock (`duration`, `ease`, `wave`) is physics time: it stands still while the world is paused, so a timed force made before `physics(paused)` resumes starts counting at the resume. A force only pushes while its anim runs: in a State machine, a `force` inside a State stops the moment the object leaves that State.

### Parameters for force

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- fx / forceX (float): force along x-axis in Newtons (default: 0)
- fy / forceY (float): force along y-axis in Newtons (default: 0)
- magnitude / mag (float): force magnitude (takes precedence over fx/fy when used with angle)
- angle / direction (float): force direction in degrees (use with magnitude)
- duration / dur (int): duration in milliseconds, -1 for continuous (default: -1)
- local (boolean): if true, force is in body's local space (default: false)
- target (string): ID of target object to apply force to (default: current object)
- followRotation (boolean): auto-rotate force vector with body rotation (default: false)
- wave (string): oscillation pattern - 'sin', 'cos', or 'pulse' (default: null)
- frequency / freq (float): wave frequency in Hz (default: 1)
- ease / easing (string): easing curve - 'linear', 'easeIn', 'easeOut', 'easeInOut' (default: null)
- fade (boolean): with `duration`, the strength eases from full down to 0 instead of up (default: false). Uses `ease` for the curve, linear if none

### Example: force

```script
// Continuous upward force (like a thruster)
Circle(
  body(mass=1.0)
  force(fy=-2 continuous)
)
```

```script
// Force at specific angle with magnitude
Circle(
  body(mass=1.0)
  force(magnitude=5 angle=45)
)
```

```script
// Timed force with easing
Circle(
  body(mass=1.0)
  force(fx=10 duration=2000 ease='easeOut')
)
```

```script
// Leaky balloon: lift fades from 3 to 0 over 5 seconds
Circle(
  body(mass=0.1)
  force(fy=-3 duration=5000 fade)
)
```

```script
// Oscillating force for hovering effect
Circle(
  body(mass=1.0)
  force(fy=2 wave='sin' frequency=2)
)
```

```script
// Local space force (forward thrust)
Rectangle(
  body(mass=1.0)
  force(fx=5 local)
)
```

## impulse

Apply instant velocity changes to physics bodies. Supports direct velocity changes, magnitude/angle, radial explosions, and source-based direction.

### Parameters for impulse

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- vx / velocityX (float): velocity change along x-axis in m/s (default: 0)
- vy / velocityY (float): velocity change along y-axis in m/s (default: 0)
- magnitude / mag (float): impulse magnitude in m/s (use with angle or source)
- angle / direction (float): impulse direction in degrees (use with magnitude)
- local (boolean): if true, impulse is in body's local space (default: false)
- target (string): ID of target object to receive impulse (default: current object)
- source (string): ID of source object to calculate direction from (use with magnitude)
- fromX (float): x-coordinate of radial impulse center (for explosions)
- fromY (float): y-coordinate of radial impulse center (for explosions)
- radius (float): radius of radial impulse effect (for explosions)
- falloff (string): distance falloff - 'none', 'linear', or 'quadratic' (default: 'linear')

### Example: impulse

```script
// Jump impulse
Circle(
  body(mass=1.0)
  impulse(vy=-10 in='jump')
)
```

```script
// Impulse with magnitude and angle
Circle(
  body(mass=1.0)
  impulse(magnitude=15 angle=135)
)
```

```script
// Pool cue strike - impulse from cue toward ball
Circle(id='cueball'
  body(mass=0.17)
  impulse(source='cue' magnitude=5)
)
```

```script
// Radial explosion affecting all bodies in radius
_(
  impulse(fromX=400 fromY=300 radius=200 magnitude=20 falloff='quadratic')
)
```

```script
// Local space impulse (forward boost)
Rectangle(
  body(mass=1.0)
  impulse(magnitude=8 angle=0 local)
)
```

## spring

Creates elastic connections between two bodies or a body and a fixed point using distance joints with frequency/damping.

### Parameters for spring

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- targetA (string): ID of first body to connect to (required)
- targetB (string): ID of second body to connect to (optional, uses current object if not specified)
- anchorX (float): x-coordinate of fixed anchor point (alternative to targetA)
- anchorY (float): y-coordinate of fixed anchor point (alternative to targetA)
- anchorAX / anchorAY (float): x/y offset in pixels of the tie point on body A (`targetA`), in A's own frame, so it turns with A (default: 0, A's centre). Same names as [joint](#joint). Ignored with a fixed anchorX/anchorY point
- anchorBX / anchorBY (float): x/y offset in pixels of the tie point on this body (default: 0)
- stiffness (float): spring stiffness 0-1, higher = stiffer (default: 0.5)
- damping (float): damping ratio 0-1, 0 = no damping, 1 = critical (default: 0.1)
- restLength / len / length (float): rest length in pixels; if not specified, the distance between the two tie points when the spring is made
- visible (boolean): show spring visualization (default: false)
- color (string): spring line color (default: 'white')
- thickness (float): spring line thickness (default: 2)

### Example: spring

```script
// Spring connecting two bodies
Circle(id='ball1' x=200 y=200 body(mass=1.0))
Circle(id='ball2' x=400 y=200 body(mass=1.0)
  spring(targetA='ball1' stiffness=0.3 visible color='yellow')
)
```

```script
// Spring anchored to fixed point
Circle(x=300 y=200 body(mass=1.0)
  spring(anchorX=300 anchorY=100 restLength=100 visible)
)
```

```script
// Soft spring with low stiffness
Circle(id='anchor' body(fixed))
Circle(id='bob' body(mass=1.0)
  spring(targetA='anchor' stiffness=0.1 damping=0.3 visible)
)
```

```script
// Rope to a hook off the crate's centre: the balloon's pull turns the crate
Rect(id='crate' w=100 h=60 body(mass=3))
Circle(id='balloon' r=20 x=-40 y=-120 body(mass=0.1)
  force(fy=-3)
  spring(targetA='crate' anchorAX=-40 anchorAY=-30 damping=0.8 visible)
)
```

```script
// Chain of connected bodies
Circle(id='link1' x=200 y=200 body(mass=1.0))
Circle(id='link2' x=250 y=200 body(mass=1.0)
  spring(targetA='link1' visible)
)
Circle(id='link3' x=300 y=200 body(mass=1.0)
  spring(targetA='link2' visible)
)
```

## joint

Creates rigid or constrained connections between bodies. Supports revolute (hinge), distance (rod), rope, prismatic (slider), and weld (rigid) joint types.

### Parameters for joint

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- targetA (string): ID of first body to connect (required)
- targetB (string): ID of second body to connect (optional, uses current object if not specified)
- type (string): joint type - 'revolute', 'distance', 'rope', 'prismatic', 'weld' (default: 'revolute')
- anchorAX (float): x-offset of anchor point on body A in pixels (default: 0)
- anchorAY (float): y-offset of anchor point on body A in pixels (default: 0)
- anchorBX (float): x-offset of anchor point on body B in pixels (default: 0)
- anchorBY (float): y-offset of anchor point on body B in pixels (default: 0)
- limitAngle (boolean): enable angle limits for revolute joints (default: false)
- minAngle (float): minimum angle in degrees for revolute joints (default: 0)
- maxAngle (float): maximum angle in degrees for revolute joints (default: 0)
- limitDistance (boolean): enable distance limits for prismatic joints (default: true)
- minDistance / min (float): minimum distance in pixels for prismatic joints (default: 0)
- maxDistance / distance / max / dist (float): maximum distance in pixels (default: 100)
- visible (boolean): show joint visualization (default: false)
- color (string): joint visualization color (default: 'cyan')

### Example: joint

```script
// Pendulum with angle limits
Rectangle(id='anchor' width=20 height=20 x=400 y=100 body(fixed))
Circle(id='bob' radius=30 x=400 y=300 body(mass=2.0)
  joint(targetA='anchor' type='revolute' anchorAY=10
        limitAngle minAngle=-45 maxAngle=45 visible)
)
```

```script
// Rope constraint
Circle(id='ball1' x=200 y=200 body(mass=1.0))
Circle(id='ball2' x=300 y=200 body(mass=1.0)
  joint(targetA='ball1' type='rope' maxDistance=150 visible)
)
```

```script
// Prismatic joint (sliding platform)
Rectangle(id='rail' width=200 height=20 x=300 y=200 body(fixed))
Rectangle(id='slider' width=40 height=30 x=300 y=200 body(mass=1.0)
  joint(targetA='rail' type='prismatic'
        limitDistance minDistance=-80 maxDistance=80 visible)
)
```

```script
// Distance joint (rigid rod)
Circle(id='ball1' x=200 y=200 body(mass=1.0))
Circle(id='ball2' x=300 y=200 body(mass=1.0)
  joint(targetA='ball1' type='distance' visible)
)
```

```script
// Weld joint (completely rigid connection)
Rectangle(id='base' x=300 y=300 body(mass=1.0))
Rectangle(id='attached' x=320 y=250 body(mass=0.5)
  joint(targetA='base' type='weld')
)
```

## contact

Handles collision events for physics bodies. Triggers events when collisions start or end, and can store information about the colliding object.

### Parameters for contact

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- onStart / onCollisionStart / beginContact (string): event name to trigger when collision begins
- onEnd / onCollisionEnd / endContact (string): event name to trigger when collision ends
- storeOther / keyOut / var (string): variable name to store the other object's ID

### Example: contact

```script
// Trigger event on collision
Circle(
  body(mass=1.0)
  contact(onStart='hit-sound' onEnd='stop-sound')
)
```

```script
// Store colliding object's ID
Circle(id='player'
  body(mass=1.0)
  contact(onStart='player-hit' storeOther='lastHit')
)

Def(id=player-hit
  log(text='Hit by: $lastHit')
)
```

```script
// Collision-based state transitions
Circle(
  body(mass=1.0)
  state(id='falling'
    contact(onStart='landed')
  )
  state(id='grounded'
    contact(onEnd='airborne')
  )
)
```

```script
// Sensor trigger zone
Rectangle(x=400 y=300 width=100 height=100
  body(sensor)
  contact(onStart='enter-zone' onEnd='exit-zone')
)
```

## gravity

Changes the gravity of the nearest physics world while it runs. Place it inside the `physics()` object (or any of its children). It sets the new direction and/or strength, then wakes every sleeping body so they all respond at once.

### Parameters for gravity

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- angle / direction (float): gravity direction in degrees: 90 = down, 180 = left, 270 = up, 0 = right (default: keep the current direction)
- inc (float): degrees added to the direction each time it runs: added to `angle` when set, otherwise to the current direction, so `inc=90` turns gravity a quarter turn clockwise (default: 0)
- strength (float): gravity strength, in the same units as `physics(gravity=)`; 0 = zero-G (default: keep the current strength)

### Example: gravity

```script
// Buttons that turn gravity left, up, a quarter turn, or off
_(id=world
  physics()
  Circle(id=ball r=20 color=red body())

  gravity(in=click.left.btn angle=180)
  gravity(in=click.up.btn angle=270)
  gravity(in=click.turn.btn inc=90 <)
  gravity(in=click.off.btn strength=0)
)
Text(id=left.btn "LEFT" x=-300 y=400)
Text(id=up.btn "UP" x=-100 y=400)
Text(id=turn.btn "TURN" x=100 y=400)
Text(id=off.btn "OFF" x=300 y=400)
```
