# State Machines and Behavior Trees

The **State** object is a special type of object used to create state machine and behavior tree constructs.  

## State Machine Construct

A state machine is a construct that applies certain behavior to an object based on its current state.  When the state changes, the behavior changes.

Every object maintains a list of anims that are updated each animation frame. The State object is an invisible object that defers its anim's effects to its parent object.  Only one of the State objects contained by a parent object is active at a time. By changing state, a different set of anims will affect the parent object.

State is changed by setting the state property in the parent object to the ID of the new state. The first state will run by default.  

In this example, notice that the color change is performed once when a state changes, but the rotate action runs indefinitely until the state is changed again.  Both are important qualities of state machines: transitioning between states and animating in a state until it changes.  In games, it can bring a character to life and give it varied abilites.

```script
// state machine construct: rotating rectangle
Rect(
    // default state
    State(id=clockwise
        // change the parent rectangle to green
        update(color=green)

        // rotate the parent clockwise 
        rotate(velocity=45 infinite) 

        // after 5 secs, change to the counter-clockwise state
        update(wait=5000 state=counterClockwise)
    )

    // counter-clockwise state
    State(id=counterClockwise
        // change the parent rectangle to red
        update(color=red)

        // rotate the parent counter-clockwise 
        rotate(velocity=-45 infinite) 

        // after 5 secs, change to the clockwise state
        update(wait=5000 state=clockwise)
    )
)

```

A state can also be a step that takes time. A blocking anim holds back the `update(state=...)` after it, so this orbiter makes four moves in a loop with no events (`public/debug/learn/origin-moving-shapes.txt`):

```script
Rect(id=orbiter x=150 y=0 width=24 height=24 color=white
  State(id=leg1 lerp(x=0 y=150 dur=800 block) update(state=leg2))
  State(id=leg2 lerp(x=-150 y=0 dur=800 block) update(state=leg3))
  State(id=leg3 lerp(x=0 y=-150 dur=800 block) update(state=leg4))
  State(id=leg4 lerp(x=150 y=0 dur=800 block) update(state=leg1))
)
```

### Changing state

`state` is an object property, and every anim also has a [`state` base property](./core-anims.md#state) that switches state when the anim completes:

- From inside the machine: `update(state=next)`.
- From another object or an event: prefix the object id, `update(state=machine.next)`, for example `_(update(in=newPrompt state=machine.start reset))`. `update(target=machine state=next)` does not work: `state` always goes to the base property, not to the target.
- To pick the state by a test: `compare(target=machine ... then=stateA else=stateB)`.

The value is a state id, or a state's index (0 for the first).

Setting the state restarts that state's anims from the top, even when it is already the current state. So setting the current state again runs its step again. With `resume` set on the parent, a state continues where it left off instead (source: `AnimList.restartState`, not yet covered by a lesson).

### State machines in prototype copies

A prototype can hold a State machine, and each copy gets its own machine and current state. Give each copy its own event names with `<<p_id>>` (filled in when the copy is made): `update(in=<<p_id>>.go state=busy)`. In a headless probe with copies `a` and `b`, firing `a.go` moved only `a`. A State's `local` vars are its owner's, so each copy's machine keeps its own data (see [vars.md](./vars.md#local-vars-in-states-and-prototype-copies)).

### Switching state cancels async work

When the state changes, the old state's anims are skipped, and any async work they started is cancelled (`AnimList.restartState` calls `cancel()` on the old state, which reaches every anim and nested object in it). A late result writes nothing:

- `prompt`: the request is aborted. Its `response=` var, `llm.error` and `fallback=` are never written.
- `memory`: an embedding still in flight is dropped, so it writes no globals and nothing to the memory graph.
- `load`: a file still loading is dropped, so it never sets `key=` or runs the loaded script. A `watch` poller stops.

Going back into the state restarts it, and the step runs again from the top with a fresh request. With `resume` set, the step runs its work again instead of waiting on the cancelled one. Destroying the object also cancels all three, and restarting a `prompt` or `load` (`reset`) cancels its own work.

## Behavior Tree Construct

A behavior tree is an animated decision tree that uses a "blackboard" associated with an object to check for changes in conditions.  The tree will follow the same decision path each animation frame until conditions change.

The [if anim](./anims.md#if--compare) is used to monitor conditions and change state as needed.  This creates a behavior tree construct that checks conditions each animation frame.

In this example, the **if** anim is checking the value of a local variable called "status".  It is necessary to use local variables as a "blackboard" so that each object holds its own unique state.  The **if** anim's **reset** flag is set so that the anim will reset when done and continue to monitor for the variable to change again.  See [vars.md](./vars.md) for the full local-variable reference.

The default idle state does nothing so the **if** anim can decide the initial state.

```script
// behavior tree construct: patrolling oval
Oval(id=testobj local='status=normal' w=50 h=70
    // when status changes to normal, home state is set
    // when status changes to a value other than normal, alert state is set
    if('status=normal' true=home false=alert reset local)

    // default state
    State(id=idle)

    // resets to home position
    State(id=home 
        // set the parent oval green
        update(color=green)

        // go to the home position
        lerp(x=0 y=0 h=70 dur=2000 block)

        // change to the patrol state when done resetting
        update(state=patrol) 
    )

    // patrols the area
    State(id=patrol 
        // move back and forth once
        lerp(x=300 dur=3000 count=2 osc block) 

        // change to the rest state when done patroling
        update(state=rest) 
    )

    // resting
    State(id=rest 
        // simulate breathing
        lerp(h=100 count=4 osc block)

        // change to the patrol state when done reseting
        update(state=patrol) 
    )

    // alert (bounce)
    State(id=alert 
        // set the parent oval red
        update(color=red)

        // bounce up and down until the state is changed 
        lerp(y=-50 dur=250 inf osc easing=out) 
    )
)

// test buttons
// using the special "local." variable prefix to access
// the test object's local variables (see vars.md)

Text("alert" id=alert y=200 w=150 bg=#200
    // set the test object's status to "alert"
    set(in=click.alert local.testobj.status=alert reset)
)

Text("normal" id=normal y=250 w=150 bg=#020
    // set the test object's status to "normal"
    set(in=click.normal local.testobj.status=normal reset)
)
```

### If Anim

The **if** anim has multiple uses including setting state.  The **if** anim can also be used to [make prototypes](./prototypes.md#if-anim).
