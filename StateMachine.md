# StateMachine(initial_state, [state_name, state_struct])
_Type : Constructor_

Handles the state machine for each instance.

| Argument | Type | Description |
| --- | --- | --- |
| initial_state | String | Initial state for the state machine |
| state_name | String | Name for the state |
| state_struct | Struct | [State Struct](https://github.com/sohomsahaun/SnowState/wiki/State-Struct) containing the state events |

**Example:**
```gml
state = new StateMachine("idle");
```
This creates a new state machine for the calling instance with the default state being "idle".

You can define the states when creating the `StateMachine` as well.

**Example:**
```gml
// This is the state machine for oTreasure in the demo

state = new StateMachine("closed",

  // Closed state
  "closed", {
    enter: function() {
      image_index = 0;
    },
    draw: function() {
      if (place_meeting(x, y, oPlayer)) {
        draw_sprite(sTreasureArrow, arrowImg, x, y-20);
        arrowImg += arrowImgSpd;
      } else arrowImg = 0;
        draw_self();
      }
  },

  // Opened state
  "opened", {
    enter: function() {
      image_index = 1;	
    },
    draw: function() {
      if (place_meeting(x, y, oPlayer)) {
        draw_sprite(sTreasureArrow, arrowImg, x, y-20);
        arrowImg += arrowImgSpd;
      } else arrowImg = 0;
      draw_self();
    }
  },

  // Empty state
  "empty", {
    enter: function() {
      image_index = 2;
    }
  }
);
```
This creates a new state machine for the calling instance with the default state being "closed", and defines the states "closed", "opened" and "empty".
Creating states like this is the **better practice** for SnowState.

&nbsp;

## Methods

### add(state, state_struct)

Adds a new state to the state machine.

**Returns:** N/A

| Argument | Type | Description |
| --- | --- | --- |
| state | String | Name for the state |
| state_struct | Struct | [State Struct](https://github.com/sohomsahaun/SnowState/wiki/State-Struct) containing the state events |

**Example:**
```gml
state.add("idle", {
  enter: function() {
    sprite_index = sPlayerIdle;
  }
});
```
This adds a new state called "idle" in the state machine.

&nbsp;

### enter()

Executes the function defined for the `enter` event of the state.

**Returns:** N/A

**Example:**

```gml
state.enter();
```

&nbsp;


### step()

Executes the function defined for the `step` event of the state. This should be called in the Step event of an instance to execute the step event of the states.

**Returns:** N/A

**Example:**

```gml
state.step();
```

&nbsp;

### draw()

Executes the function defined for the `draw` event of the state. This should be called in the Draw event of an instance to execute the draw event of the states.

**Returns:** N/A

**Example:**

```gml
state.draw();
```

&nbsp;


### leave()

Executes the function defined for the `leave` event of the state.

**Returns:** N/A

**Example:**

```gml
state.leave();
```

&nbsp;


### get_time()

Returns the number of steps the current state has been running for

**Returns:** Real

**Example:**
```gml
time = state.get_time();
```
This gets the time the current state has been running for, and stores in a variable `time`.

&nbsp;

### get_current()

Returns the current state the system is in

**Returns:** String

**Example:**
```gml
if (state.get_current() == "opened") {
  state_switch("closed");
}
```
This checks if the current state of the calling state is "opened"; if so, it switches to the "closed" state.

&nbsp;

### get_previous()

Returns the previous state the system was in

**Returns:** String

**Example:**
```gml
if (state.get_previous() == "idle") {
  state_switch("idle");
}
```
This checks if the calling state was in "idle" state just before the current state; if so, it switches to the "idle" state.
