# Three Anims

Movement and rotation anims for [3D objects](./objects.md#3d-objects), used when a scene runs in the Three.js-based 3D canvas mode. See [basic anim parameters](./core-anims.md#basic-anim-parameters) for properties every anim shares.

These are the 3D counterparts to [move](./core-anims.md#move) and [rotate](./core-anims.md#rotate). They are registered separately from the 2D animation set — `move3d`/`rotate3d` only become available once a scene's canvas is running in 3D mode — so a 2D-only page never pulls in Three.js code.

## move3d

Moves a 3D object based on independent x/y/z velocity.

### Parameters for move3d

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- vx / dx (int): x velocity (pixels per second)
- vy / dy (int): y velocity (pixels per second)
- vz / dz (int): z velocity (pixels per second)
- target / t (string): ID of another 3D object to move instead of the object this anim is attached to (default: the attached object)
- duration / dur (int): duration in milliseconds

### Example: move3d

```script
Box3D(id=cube x=0 y=0 z=0 w=60 h=60 d=60 color=#4ecdc4
  move3d(vx=20 inf)
)
```

```script
Sphere3D(id=ball x=150 z=0 r=30 color=#ff6b6b
  lerp(scale=2 alpha=0 dur=5000 des)
  move3d(vx=-50 inf)
)
```

## rotate3d

Rotates a 3D object with an independent angular velocity (degrees per second) per axis, instead of the single scalar `rotate` uses in 2D.

### Parameters for rotate3d

- All [basic anim parameters](./core-anims.md#basic-anim-parameters)
- velx (int): x-axis (pitch) rotation velocity (default: 0)
- vely (int): y-axis (yaw) rotation velocity (default: 0)
- velz (int): z-axis (roll) rotation velocity (default: 0)
- velocity / vel (int): shorthand for `velz` — roll is the closest 3D analog to 2D `rotate`'s single-axis `vel`
- target / t (string): ID of another 3D object to rotate instead of the object this anim is attached to (default: the attached object)
- duration / dur (int): duration in milliseconds

### Example: rotate3d

```script
Box3D(id=cube color=blue
  rotate3d(vely=90 inf)
)
```

```script
_3D(id=spinner x=-200
  Box3D(r=20 x=100 color=red)
  Box3D(r=20 x=-100 color=blue
    rotate3d(vely=90 inf)
  )
  rotate3d(velx=90 inf)
)
```

## Last Updated: 2026-09-12
