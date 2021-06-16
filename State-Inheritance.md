# State Inheritance

The concept of state inheritance is similar to GameMaker's object inheritance.

You need to define the parent state first, and then the child state. The child state inherits all the events from the parent event.

**Example:**
```gml
/// Create
state = new SnowState("walk_but_faster");
state
  .add("walk", {
    enter: function() {
      spd = 3;
      sprite_index = sWalk;
    },
    step: function() {
      shaun_spalding_collision_code();
    }
  })
  .add_child("walk", "walk_but_faster", {});

/// Step
state.step();
```
This creates "walk" state, which is a parent of the "walk_but_faster" state.
In the Step event, the `step` event of "walk_but_faster" state is called.


&nbsp;

Desc

**Example:**
```gml

```
Notes