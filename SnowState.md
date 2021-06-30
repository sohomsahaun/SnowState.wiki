# SnowState(initial_state, [execute_enter])
_Type : Constructor_

| Argument | Type | Description |
| --- | --- | --- |
| initial_state | String | Initial state for the state machine |
| [execute_enter] | Boolean | Whether to execute the "enter" event for the initial state (true) or not (false) <br /> **Default:** true |

**Example:**
```gml
state = new SnowState("idle");
state.add("idle", {
    enter: function() {
      sprite_index = sPlayerIdle;
    },
    step: function() {
      if (keyboard_check(vk_right) || keyboard_check(vk_left)) {
        state.change("walk");
      }
    },
    draw: function() {
      draw_self();
    }
  });
```
This creates a new state machine with the default state being "idle" and stores it in a variable called `state`. The `enter` event of "idle" state is called.
If you do not want to call the `enter` event right away, you need to use the optional argument in the constructor.
```gml
state = new SnowState("idle", false);
```

&nbsp;

## Methods
1. [Basics](https://github.com/sohomsahaun/SnowState/wiki/SnowState#basics)
    * [add(state_name, [state_struct])](https://github.com/sohomsahaun/SnowState/wiki/SnowState#addstate_name-state_struct)
    * [change(state_name, [leave_func], [enter_func])](https://github.com/sohomsahaun/SnowState/wiki/SnowState#changestate_name-leave_func-enter_func)
    * [state_is(state_name, [state_to_check])](https://github.com/sohomsahaun/SnowState/wiki/SnowState#state_isstate_name-state_to_check)
    * [get_states()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#get_states)
    * [get_current_state()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#get_current_state)
    * [get_previous_state()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#get_previous_state)
    * [get_time([seconds])](https://github.com/sohomsahaun/SnowState/wiki/SnowState#get_timeseconds)
2. [Inheritance](https://github.com/sohomsahaun/SnowState/wiki/SnowState#inheritance)
    * [add_child(parent_state_name, state_name, [state_struct])](https://github.com/sohomsahaun/SnowState/wiki/SnowState#add_childparent_state_name-state_name-state_struct)
    * [inherit()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#inherit)
3. [Events](https://github.com/sohomsahaun/SnowState/wiki/SnowState#events)
    * [event_set_default_function(event, function)](https://github.com/sohomsahaun/SnowState/wiki/SnowState#event_set_default_functionevent-function)
    * [event_exists(event)](https://github.com/sohomsahaun/SnowState/wiki/SnowState#event_existsevent)
    * [enter()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#enter)
    * [leave()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#leave)
4. [History](https://github.com/sohomsahaun/SnowState/wiki/SnowState#history)
    * [history_enable()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#history_enable)
    * [history_disable()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#history_disable)
    * [history_is_enabled()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#history_is_enabled)
    * [set_history_max_size(size)](https://github.com/sohomsahaun/SnowState/wiki/SnowState#set_history_max_sizesize)
    * [get_history_max_size()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#get_history_max_size)
    * [get_history()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#get_history)

&nbsp;

## Basics
### add(state_name, [state_struct])

Adds a new state to the state machine.

**Returns:** N/A

| Argument | Type | Description |
| --- | --- | --- |
| state_name | String | Name for the state |
| [state_struct] | Struct | [State Struct](https://github.com/sohomsahaun/SnowState/wiki/State-Struct) containing the state events <br /> **Default:** {} |

**Example:**
```gml
state = new SnowState("idle")
state.add("idle", {
    enter: function() {
      sprite_index = sPlayerIdle;
    },
    step: function() {
      if (keyboard_check(vk_right) || keyboard_check(vk_left)) {
        state.change("walk");
      }
    },
    draw: function() {
      draw_self();
    }
  });
```
This adds a new state called "idle" in the state machine.

&nbsp;
### change(state_name, [leave_func], [enter_func])
Changes the state, performing the leave event for the current state and enter event for the next state by default. You can override the declared functions.

**Returns:** SnowState

| Argument | Type | Description |
| --- | --- | --- |
| state_name | String | State to switch to |
| [leave_func] | Function | Custom leave event for the state <br /> For the default event, set it to -1 <br /> **Default:** Leave event for the state (if any) defined in the [State Struct](https://github.com/sohomsahaun/SnowState/wiki/Anonymous-State-Struct) |
| [enter_func] | Function | Custom enter event for the next state <br /> For the default event, set it to -1 <br /> **Default:** Enter event for the state (if any) defined in the [State Struct](https://github.com/sohomsahaun/SnowState/wiki/Anonymous-State-Struct) |

&nbsp;

**Examples:**

```gml
if (keyboard_check_pressed(vk_space)) {
  state.change("attack");
}
```
This changes the state to "attack" if the Space key is pressed, performing the `leave` event for the current state and the `enter` event for the "attack" state. 


```gml
if (keyboard_check_pressed(vk_space)) {
  state.change("attack", -1, function() {
    show_debug_message("Overridden enter event for the attack state");
  });
}
```
This changes the state to "attack" if the Space key is pressed, performing the `leave` event for the current state and overriding the `enter` event for the "attack" state. 

&nbsp;


### state_is(state_name, [state_to_check])

Returns `true` if state_name is the current state or a parent of the current state, and `false` otherwise.

**Returns:** Boolean

| Argument | Type | Description |
| --- | --- | --- |
| state_name | String | State check against |
| [state_to_check] | String | State to check if it is state_name or a child of state_name <br/> **Default:** Current state |

**Example:**
```gml
if (state.state_is("opened")) {
  state.change("closed");
}
```
This checks if the current state of the state machine is "opened"; if so, it switches to the "closed" state.

&nbsp;


### get_states()

Returns the states defined in the state machine.

**Returns:** Array

**Example:**
```gml
statesArray = state.get_states();
```
This saves the states defined in the state machine in a variable.

&nbsp;


### get_current_state()

Returns the current state the system is in.

**Returns:** String (or `undefined`)

**Example:**
```gml
if (state.get_current_state() == "opened") {
  state.change("closed");
}
```
This checks if the current state of the state machine is "opened"; if so, it switches to the "closed" state.

&nbsp;


### get_previous_state()

Returns the previous state the system was in.

**Returns:** String (or `undefined`)

**Example:**
```gml
if (state.get_previous_state() == "idle") {
  state.change("run");
}
```
This checks if the state machine was in "idle" state just before the current state; if so, it switches to the "run" state.

&nbsp;


### get_time([seconds])

Returns the number of steps (or seconds) the current state has been running for.

**Returns:** Real

| Argument | Type | Description |
| --- | --- | --- |
| [seconds] | Boolean | Whether to return the time in seconds (true) or steps (false) <br /> **Default:** false |

**Example:**
```gml
time = state.get_time(true);
```
This gets the time (in seconds) the current state has been running for, and stores in a variable `time`.

&nbsp;


## Inheritance
### add_child(parent_state_name, state_name, [state_struct])

Adds a new state to the state machine, as a child to the parent state.

**Returns:** SnowState

| Argument | Type | Description |
| --- | --- | --- |
| parent_state_name | String | Name for the parent state |
| state_name | String | Name for the child state |
| [state_struct] | Struct | [State Struct](https://github.com/sohomsahaun/SnowState/wiki/State-Struct) containing the state events <br /> **Default:** {} |

**Example:**

```gml
state.add_child("walk", "walk_faster", {
  enter: function() {
    state.inherit();
    spd = 6;
  }
});
```
This creates a new state "walk_faster", and inherits all the events from the parent state "walk".
The `enter` event is overridden.

&nbsp;


### inherit()

Executes the current event of the parent state. The functionality is similar to GameMaker's built-in `event_inhertied()`.

**Returns:** SnowState

**Example:**

```gml
state.add_child("walk", "walk_faster", {
  enter: function() {
    state.inherit();
    spd = 6;
  }
});
```
This executes the `enter` event of the "walk" state in the `enter` event of the "walk_faster" state.

&nbsp;



## Events
### event_set_default_function(event, function)

Sets the default function of an event for all states. This method should be called before defining any state.

**Returns:** SnowState

| Argument | Type | Description |
| --- | --- | --- |
| event | String | [Event](https://github.com/sohomsahaun/SnowState/wiki/Event) to set the default function of |
| function | Function | Default function for the event |

**Example:**

```gml
state.event_set_default_function("draw", function() {
  draw_self();
});
```

&nbsp;


### event_exists(event)

Checks if an event exists for the current state. If it does, the method returns information about how the event has been defined.

**Returns:** `SNOWSTATE_EVENT`

| Argument | Type | Description |
| --- | --- | --- |
| event | String | [Event](https://github.com/sohomsahaun/SnowState/wiki/Event) to check|

**Example:**

```gml
if (state.event_exists("step")) {
  state.step();
}
```
This checks if the `step` event has been defined in the current event. If so, the event is executed.
Note that you do not need the check if `step` event is defined in any state in the state machine.

`SNOWSTATE_EVENT` members:
| Name | Description | Boolean Context |
| --- | --- | --- |
| `.NOT_DEFINED` | The event is not defined for the current state | False |
| `.DEFINED` | The event is defined for the current state | True |
| `.INHERITED` | The event is not directly defined for the current state, but inherited from the parent state | True |
| `.DEFAULT` | The event is not directly defined for the current state, but defined using [event_set_default_function](https://github.com/sohomsahaun/SnowState/wiki/SnowState#event_set_default_functionevent-function) | True |

&nbsp;


### enter()

Executes the function defined for the `enter` event of the state. This event is built-in.

**Returns:** SnowState

**Example:**

```gml
state.enter();
```

&nbsp;


### leave()

Executes the function defined for the `leave` event of the state. This event is built-in.

**Returns:** SnowState

**Example:**

```gml
state.leave();
```

&nbsp;


## History

### history_enable()

Enables history tracking.

**Returns:** SnowState

**Example:**

```gml
state.history_enable();
```

&nbsp;

### history_disable()

Disables history tracking.

**Returns:** SnowState

**Example:**

```gml
state.history_disable();
```

&nbsp;
### history_is_enabled()

Checks if history is being tracked or not.

**Returns:** Boolean

**Example:**

```gml
if (state.history_is_enabled()) {
  var _history = state.get_history();
  show_debug_message(_history);
}
```
This checks if history is getting tracked for `state`. If so, it logs the history in the Output log.

&nbsp;

### set_history_max_size(size)

Sets the maximum storage capacity of state history.

`size` needs to be at least 1. If a lesser value is passed, the size is set to 1.

**Returns:** SnowState

**Example:**

```gml
state.set_history_max_size(10);
```

&nbsp;

### get_history_max_size()

Returns the maximum storage capacity of state history.

**Returns:** Real

**Example:**

```gml
var _size = state.get_history_max_size();
```

&nbsp;

### get_history()

Returns an array filled with the state history.

**Returns:** Array

**Example:**

```gml
if (state.history_is_enabled()) {
  var _history = state.get_history();
  show_debug_message(_history);
}
```
This checks if history is getting tracked for `state`. If so, it logs the history in the Output log.