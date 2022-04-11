# SnowState(initial_state, [execute_enter])
_Type : Constructor_

| Argument | Type | Description |
| --- | --- | --- |
| initial_state | String | Initial state for the state machine |
| [execute_enter] | Boolean | Whether to execute the "enter" event for the initial state (true) or not (false) <br /> **Default:** true |

**Example:**
```gml
fsm = new SnowState("idle");
fsm.add("idle", {
    enter: function() {
      sprite_index = sPlayerIdle;
    },
    step: function() {
      if (keyboard_check(vk_right) || keyboard_check(vk_left)) {
        fsm.change("walk");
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
fsm = new SnowState("idle", false);
```

&nbsp;

## Methods
1. [Basics](https://github.com/sohomsahaun/SnowState/wiki/SnowState#basics)
    * [.add(state_name, [state_struct])](https://github.com/sohomsahaun/SnowState/wiki/SnowState#addstate_name-state_struct)
    * [.change(state_name, [leave_func], [enter_func], [data])](https://github.com/sohomsahaun/SnowState/wiki/SnowState#changestate_name-leave_func-enter_func-data)
    * [.state_is(state_name, [state_to_check])](https://github.com/sohomsahaun/SnowState/wiki/SnowState#state_isstate_name-state_to_check)
    * [.state_exists(state_name)](https://github.com/sohomsahaun/SnowState/wiki/SnowState#state_existsstate_name)
    * [.get_states()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#get_states)
    * [.get_current_state()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#get_current_state)
    * [.get_previous_state()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#get_previous_state)
    * [.get_time([in_microseconds])](https://github.com/sohomsahaun/SnowState/wiki/SnowState#get_timein_microseconds)
    * [.set_time(time, [in_microseconds])](https://github.com/sohomsahaun/SnowState/wiki/SnowState#set_timetime-in_microseconds)
    * [.on(event, callback, [context])](https://github.com/sohomsahaun/SnowState/wiki/SnowState#onevent-callback-context)
2. [Inheritance](https://github.com/sohomsahaun/SnowState/wiki/SnowState#inheritance)
    * [.add_child(parent_state_name, state_name, [state_struct])](https://github.com/sohomsahaun/SnowState/wiki/SnowState#add_childparent_state_name-state_name-state_struct)
    * [.inherit()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#inherit)
3. [Events](https://github.com/sohomsahaun/SnowState/wiki/SnowState#events)
    * [.event_set_default_function(event, function)](https://github.com/sohomsahaun/SnowState/wiki/SnowState#event_set_default_functionevent-function)
    * [.event_get_current_function()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#event_get_current_function)
    * [.event_exists(event)](https://github.com/sohomsahaun/SnowState/wiki/SnowState#event_existsevent)
    * [.enter()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#enter)
    * [.leave()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#leave)
4. [Triggered Transitions](https://github.com/sohomsahaun/SnowState/wiki/SnowState#triggered-transitions)
    * [.add_transition(transition_name, source_state, dest_state, [condition], [leave_func], [enter_func])](https://github.com/sohomsahaun/SnowState/wiki/SnowState#add_transitiontransition_name-source_state-dest_state-condition-leave_func-enter_func)
    * [.add_wildcard_transition(transition_name, dest_state, [condition], [leave_func], [enter_func])](https://github.com/sohomsahaun/SnowState/wiki/SnowState#add_wildcard_transitiontransition_name-dest_state-condition-leave_func-enter_func)
    * [.add_reflexive_transition(transition_name, source_state, [condition], [leave_func], [enter_func])](https://github.com/sohomsahaun/SnowState/wiki/SnowState#add_reflexive_transitiontransition_name-source_state-condition-leave_func-enter_func)
    * [.transition_exists(transition_name, source_state)](https://github.com/sohomsahaun/SnowState/wiki/SnowState#transition_existstransition_name-source_state)
    * [.trigger(transition_name, [data])](https://github.com/sohomsahaun/SnowState/wiki/SnowState#triggertransition_name-data)
5. [History](https://github.com/sohomsahaun/SnowState/wiki/SnowState#history)
    * [.history_enable()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#history_enable)
    * [.history_disable()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#history_disable)
    * [.history_is_enabled()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#history_is_enabled)
    * [.history_set_max_size(size)](https://github.com/sohomsahaun/SnowState/wiki/SnowState#history_set_max_sizesize)
    * [.history_get_max_size()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#history_get_max_size)
    * [.history_get()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#history_get)

&nbsp;


## Basics
### .add(state_name, [state_struct])

Adds a new state to the state machine.

**Returns:** SnowState

| Argument | Type | Description |
| --- | --- | --- |
| state_name | String | Name for the state |
| [state_struct] | Struct | [State Struct](https://github.com/sohomsahaun/SnowState/wiki/State-Struct) containing the state events <br /> **Default:** {} |

**Example:**
```gml
fsm = new SnowState("idle")
fsm.add("idle", {
    enter: function() {
      sprite_index = sPlayerIdle;
    },
    step: function() {
      if (keyboard_check(vk_right) || keyboard_check(vk_left)) {
        fsm.change("walk");
      }
    },
    draw: function() {
      draw_self();
    }
  });
```
This adds a new state called "idle" in the state machine.

&nbsp;
### .change(state_name, [leave_func], [enter_func], [data])
Changes the state, performing the `leave` event for the current state and `enter` event for the next state by default. You can override the declared functions. For more information, you can read an in-depth discussion about [Organizing States](https://github.com/sohomsahaun/SnowState/wiki/Organizing-States).

**Returns:** SnowState

| Argument | Type | Description |
| --- | --- | --- |
| state_name | String | State to switch to |
| [leave_func] | Function | Custom leave event for the current state <br /> For the default event, set it to `undefined` <br /> **Default:** Leave event for the state (if any) defined in the [State Struct](https://github.com/sohomsahaun/SnowState/wiki/State-Struct) |
| [enter_func] | Function | Custom enter event for the next state <br /> For the default event, set it to `undefined` <br /> **Default:** Enter event for the state (if any) defined in the [State Struct](https://github.com/sohomsahaun/SnowState/wiki/State-Struct) |
| [data] | Struct | Data that can be passed as an argument in the custom leave and enter event functions <br /> **Default:** undefined |

&nbsp;

**Examples:**

```gml
if (keyboard_check_pressed(vk_space)) {
  fsm.change("attack");
}
```
This changes the state to "attack" if the Space key is pressed, performing the `leave` event for the current state and the `enter` event for the "attack" state.


```gml
if (keyboard_check_pressed(vk_space)) {
  fsm.change("attack", undefined, function() {
    show_debug_message("Overridden enter event for the attack state");
  });
}
```
This changes the state to "attack" if the Space key is pressed, performing the `leave` event for the current state and overriding the `enter` event for the "attack" state. 

If you want to call the state's leave/enter event function in the overriding function, you need to use the [.event_get_current_function()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#event_get_current_function) method.

&nbsp;


### .state_is(state_name, [state_to_check])

Returns `true` if state_name is state_to_check or a parent of state_to_check, and `false` otherwise.

**Returns:** Boolean

| Argument | Type | Description |
| --- | --- | --- |
| state_name | String | State to check against |
| [state_to_check] | String | State to check if it is state_name or a child of state_name <br/> **Default:** Current state |

**Example:**
```gml
if (fsm.state_is("opened")) {
  fsm.change("closed");
}
```
This checks if the current state of the state machine is "opened"; if so, it switches to the "closed" state.

&nbsp;


### .state_exists(state_name)

Returns `true` if state_name is defined as a state, and `false` otherwise.

**Returns:** Boolean

| Argument | Type | Description |
| --- | --- | --- |
| state_name | String | State to check for |

**Example:**
```gml
if (fsm.state_exists("somersault")) {
  fsm.change("somersault");
}
```
This checks if the "somersault" state is defined; if so, it switches to that state.

&nbsp;


### .get_states()

Returns the states defined in the state machine.

**Returns:** Array

**Example:**
```gml
statesArray = fsm.get_states();
```
This saves the states defined in the state machine in a variable.

&nbsp;


### .get_current_state()

Returns the current state the system is in.

**Returns:** String (or `undefined`)

**Example:**
```gml
if (fsm.get_current_state() == "opened") {
  fsm.change("closed");
}
```
This checks if the current state of the state machine is "opened"; if so, it switches to the "closed" state.

&nbsp;


### .get_previous_state()

Returns the previous state the system was in.

**Returns:** String (or `undefined`)

**Example:**
```gml
if (fsm.get_previous_state() == "idle") {
  fsm.change("run");
}
```
This checks if the state machine was in "idle" state just before the current state; if so, it switches to the "run" state.

&nbsp;


### .get_time([in_microseconds])

Returns the number of microseconds (or steps) the current state has been running for.

**Returns:** Real

| Argument | Type | Description |
| --- | --- | --- |
| [in_microseconds] | Boolean | Whether to return the time in microseconds (true) or steps (false) <br /> **Default:** true |

**Example:**
```gml
time = fsm.get_time(true);
```
This gets the time (in microseconds) the current state has been running for, and stores in a variable `time`.

&nbsp;


### .set_time(time, [in_microseconds])

Sets the number of microseconds (or steps) the current state has been running for.

**Returns:** SnowState

| Argument | Type | Description |
| --- | --- | --- |
| time | Real | Duration the current state has been running for |
| [in_microseconds] | Boolean | Whether to set the time in microseconds (true) or steps (false) <br /> **Default:** true |

**Example:**
```gml
fsm.set_time(0);
```
This resets the current state duration.

&nbsp;


### .on(event, callback, [context])

Executes a callback when a certain event occurs. (Listed below)

**Returns:** SnowState

| Argument | Type | Description |
| --- | --- | --- |
| event | String | Event to check for |
| callback | Function | Callback function to execute when the event occurs |
| [context] | Struct | Context of the callback function <br /> **Default:** noone (Uses the function's context) |

**Example:**
```gml
fsm.on("state changed", function(_source_state, _dest_state) {
  show_debug_message("State has changed from " + _dest_state + " to " + _source_state);
});
```
This shows a debug message every time the state changes.

Built-in events:
<table>
<thead>
  <tr>
    <th rowspan="2">Event</th>
    <th colspan="3">Callback Arguments</th>
  </tr>
  <tr>
    <th>Argument</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="3">state changed</td>
    <td>dest_state</td>
    <td>String</td>
    <td>State it has switched to</td>
  </tr>
  <tr>
    <td>source_state</td>
    <td>String</td>
    <td>State it has switched from</td>
  </tr>
  <tr>
    <td>transition_name</td>
    <td>String</td>
    <td>The transition which was triggered for the state change (<code>undefined</code> if not applicable)</td>
  </tr>
</tbody>
</table>

&nbsp;


## Inheritance
### .add_child(parent_state_name, state_name, [state_struct])

Adds a new state to the state machine, as a child to the parent state.

**Returns:** SnowState

| Argument | Type | Description |
| --- | --- | --- |
| parent_state_name | String | Name for the parent state |
| state_name | String | Name for the child state |
| [state_struct] | Struct | [State Struct](https://github.com/sohomsahaun/SnowState/wiki/State-Struct) containing the state events <br /> **Default:** {} |

**Example:**

```gml
fsm.add_child("walk", "walk_faster", {
  enter: function() {
    fsm.inherit();
    spd = 6;
  }
});
```
This creates a new state "walk_faster", and inherits all the events from the parent state "walk".
The `enter` event is overridden.

&nbsp;


### .inherit()

Executes the current event of the parent state. The functionality is similar to GameMaker's built-in `event_inherited()`.

**Returns:** SnowState

**Example:**

```gml
fsm.add_child("walk", "walk_faster", {
  enter: function() {
    fsm.inherit();
    spd = 6;
  }
});
```
This executes the `enter` event of the "walk" state in the `enter` event of the "walk_faster" state.

&nbsp;


## Events
### .event_set_default_function(event, function)

Sets the default function of an event for all states. This method should be called before defining any state.

**Returns:** SnowState

| Argument | Type | Description |
| --- | --- | --- |
| event | String | [Event](https://github.com/sohomsahaun/SnowState/wiki/Event) to set the default function of |
| function | Function | Default function for the event |

**Example:**

```gml
fsm.event_set_default_function("draw", function() {
  draw_self();
});
```

&nbsp;

### .event_get_current_function()

> **NOTE:** <br /> This function is meant to be used only when the default leave/enter events are overridden in the [.change()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#changestate_name-leave_func-enter_func) method.

Returns the event function defined for the leave event of the current state (when overriding the leave event) or the enter event of the next state (when overriding the enter event). For more information, you can read an in-depth discussion about [Organizing States](https://github.com/sohomsahaun/SnowState/wiki/Organizing-States).

**Returns:** Function

**Example:**

```gml
fsm.change("run", undefined, function() {
  (fsm.event_get_current_function())();  // Enter event for the "run" state
  do_something_after_entering_run_state();
});
```

&nbsp;


### .event_exists(event)

Checks if an event exists for the current state. If it does, the method returns information about how the event has been defined.

**Returns:** `SNOWSTATE_EVENT`

| Argument | Type | Description |
| --- | --- | --- |
| event | String | [Event](https://github.com/sohomsahaun/SnowState/wiki/Event) to check|

**Example:**

```gml
if (fsm.event_exists("step")) {
  fsm.step();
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


### .enter([args])

Executes the function defined for the `enter` event of the state. This event is built-in. You can read more about it in [Event](https://github.com/sohomsahaun/SnowState/wiki/Event).

**Returns:** SnowState

**Example:**

```gml
fsm.enter();
```

&nbsp;


### .leave([args])

Executes the function defined for the `leave` event of the state. This event is built-in. You can read more about it in [Event](https://github.com/sohomsahaun/SnowState/wiki/Event).

**Returns:** SnowState

**Example:**

```gml
fsm.leave();
```

&nbsp;


## Triggered Transitions
### .add_transition(transition_name, source_state, dest_state, [condition], [leave_func], [enter_func])

Adds a transition, which can be triggered to change the state under a given condition. Similar to [.change()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#changestate_name-leave_func-enter_func), it performs the leave and enter events, which can be overridden.

**Returns:** SnowState

| Argument | Type | Description |
| --- | --- | --- |
| transition_name | String | Name of the transition |
| source_state | String | State to switch from |
| dest_state | String | State to switch to |
| [condition] | Function | Condition for the transition <br /> **Default:** `function() { return true; }` |
| [leave_func] | Function | Custom leave event for the current state <br /> For the default event, set it to `undefined` <br /> **Default:** Leave event for the state (if any) defined in the [State Struct](https://github.com/sohomsahaun/SnowState/wiki/State-Struct) |
| [enter_func] | Function | Custom enter event for the next state <br /> For the default event, set it to `undefined` <br /> **Default:** Enter event for the state (if any) defined in the [State Struct](https://github.com/sohomsahaun/SnowState/wiki/State-Struct) |

**Example:**

```gml
fsm.add_transition("t_attack", "idle", "attack", function() { return hasSword; });
```
This adds a transition named "t_attack". Once triggered, if the system is in the "idle" state, it checks if the character has a sword. If they do, the state is changed to "attack", performing the `leave` event for the "idle" state and the `enter` event for the "attack" state.

&nbsp;

The condition function provides some optional arguments:
| Argument | Type | Description |
| --- | --- | --- |
| transition_name | String | Name of the transition triggered |
| source_state | String | State the trigger is switching from |
| dest_state | String | State the trigger is switching to |

**Example:**

```gml
fsm.add_transition("t_attack", ["idle", "run"], "attack",
  function(_transition, _source, _dest) {
    if (fsm.state_is("idle", _source)) {
      // Switching from "idle"
    } else {
      // Switching from "run"
    }
  }
);
```

&nbsp;

### .add_wildcard_transition(transition_name, dest_state, [condition], [leave_func], [enter_func])

Adds a wildcard transition, which can be triggered to change the state under a given condition. Similar to [.change()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#changestate_name-leave_func-enter_func), it performs the leave and enter events, which can be overridden.

This is just a shortcut for:
```gml
.add_transition(transition_name, SNOWSTATE_WILDCARD_TRANSITION_NAME, dest_state,
                [condition], [leave_func], [enter_func])
```
Also See: [.add_transition()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#add_transitiontransition_name-source_state-dest_state-condition-leave_func-enter_func)

**Returns:** SnowState

| Argument | Type | Description |
| --- | --- | --- |
| transition_name | String | Name of the transition |
| dest_state | String | State to switch to |
| [condition] | Function | Condition for the transition <br /> **Default:** `function() { return true; }` |
| [leave_func] | Function | Custom leave event for the current state <br /> For the default event, set it to `undefined` <br /> **Default:** Leave event for the state (if any) defined in the [State Struct](https://github.com/sohomsahaun/SnowState/wiki/State-Struct) |
| [enter_func] | Function | Custom enter event for the next state <br /> For the default event, set it to `undefined` <br /> **Default:** Enter event for the state (if any) defined in the [State Struct](https://github.com/sohomsahaun/SnowState/wiki/State-Struct) |

**Example:**

```gml
fsm.add_wildcard_transition("stop", "idle");
```
This adds a transition named "stop". Once triggered, no matter what state the system is in, it changes to the "idle" state, performing the `leave` event for the current state and the `enter` event for the "idle" state.

&nbsp;

### .add_reflexive_transition(transition_name, source_state, [condition], [leave_func], [enter_func])

Adds a reflexive transition, which can be triggered to change the state under a given condition. Similar to [.change()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#changestate_name-leave_func-enter_func), it performs the leave and enter events, which can be overridden.

This is just a shortcut for:
```gml
.add_transition(transition_name, source_state, SNOWSTATE_REFLEXIVE_TRANSITION_NAME,
                [condition], [leave_func], [enter_func])
```
Also See: [.add_transition()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#add_transitiontransition_name-source_state-dest_state-condition-leave_func-enter_func)

**Returns:** SnowState

| Argument | Type | Description |
| --- | --- | --- |
| transition_name | String | Name of the transition |
| source_state | String | State to switch from |
| [condition] | Function | Condition for the transition <br /> **Default:** `function() { return true; }` |
| [leave_func] | Function | Custom leave event for the current state <br /> For the default event, set it to `undefined` <br /> **Default:** Leave event for the state (if any) defined in the [State Struct](https://github.com/sohomsahaun/SnowState/wiki/State-Struct) |
| [enter_func] | Function | Custom enter event for the next state <br /> For the default event, set it to `undefined` <br /> **Default:** Enter event for the state (if any) defined in the [State Struct](https://github.com/sohomsahaun/SnowState/wiki/State-Struct) |

**Example:**

```gml
fsm.add_reflexive_transition("reset", ["idle", "running"]);
```
This adds a transition named "reset". Once triggered, if the system is in "idle" or "running" state, it changes the state to itself, that is, resets the state, performing the `leave` and `enter` events for the current state.

&nbsp;

### .transition_exists(transition_name, source_state)

Checks if a transition exists from a state.

**Returns:** `SNOWSTATE_TRIGGER`

| Argument | Type | Description |
| --- | --- | --- |
| transition_name | String | Name of the transition |
| source_state | String | State to check transition from |

**Example:**

```gml
if (fsm.transition_exists("reset", "idle")) {
  fsm.trigger("reset");
}
```
This checks if the system can perform a "reset" transition from the "idle" state. If so, it triggers the "reset" transition.

`SNOWSTATE_TRIGGER` members:
| Name | Description | Boolean Context |
| --- | --- | --- |
| `.NOT_DEFINED` | The transition is not defined for the state | False |
| `.DEFINED` | The transition is defined for the state | True |
| `.INHERITED` | The transition is not directly defined for the state, but inherited from an ancestor state | True |

&nbsp;

### .trigger(transition_name, [data])

Triggers a transition. Returns if the transition has been successfully triggered or not.

**Returns:** Boolean

| Argument | Type | Description |
| --- | --- | --- |
| transition | String/Array | Name of the transition or an array containing names of multiple transitions |
| [data] | Struct | Data that can be passed as an argument in the function arguments of methods for adding transition <br /> **Default:** undefined |

**Example:**

```gml
if (fsm.transition_exists("reset", "idle")) {
  fsm.trigger("reset");
}
```
This checks if the system can perform a "reset" transition from the "idle" state. If so, it triggers the "reset" transition.

&nbsp;


## History

### .history_enable()

Enables history tracking.

**Returns:** SnowState

**Example:**

```gml
fsm.history_enable();
```

&nbsp;

### .history_disable()

Disables history tracking.

**Returns:** SnowState

**Example:**

```gml
fsm.history_disable();
```

&nbsp;

### .history_is_enabled()

Checks if history is being tracked or not.

**Returns:** Boolean

**Example:**

```gml
if (fsm.history_is_enabled()) {
  var _history = fsm.history_get();
  show_debug_message(_history);
}
```
This checks if history is getting tracked for `state`. If so, it logs the history in the Output log.

&nbsp;

### .history_set_max_size(size)

Sets the maximum storage capacity of state history.

| Argument | Type | Description |
| --- | --- | --- |
| size | Real | Maximum size |

`size` needs to be at least 0. If a lesser value is passed, the maximum size is set to 0.

**Returns:** SnowState

**Example:**

```gml
fsm.history_set_max_size(10);
```

&nbsp;

### .history_get_max_size()

Returns the maximum storage capacity of state history.

**Returns:** Real

**Example:**

```gml
var _size = fsm.history_get_max_size();
```

&nbsp;

### .history_get()

Returns an array filled with the state history.

**Returns:** Array

**Example:**

```gml
if (fsm.history_is_enabled()) {
  var _history = fsm.history_get();
  show_debug_message(_history);
}
```
This checks if history is getting tracked for `state`. If so, it logs the history in the Output log.