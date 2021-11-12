The following concepts have been discussed:
- [Changing States](https://github.com/sohomsahaun/SnowState/wiki/Organizing-States#changing-states)
- [Execution Flow](https://github.com/sohomsahaun/SnowState/wiki/Organizing-States#execution-flow)

&nbsp;

> **NOTE:** <br />
The following examples assume that the system **fsm** has been defined beforehand. States **A** and **B** are defined even if they're not mentioned explicitly. The examples show changing the state from **A** to **B**.

&nbsp;

## Changing States
We can change states in two ways:
1. [Manually](https://github.com/sohomsahaun/SnowState/wiki/Organizing-States#changing-states-manually)
2. [Using Triggered Transitions](https://github.com/sohomsahaun/SnowState/wiki/Organizing-States#changing-states-using-triggered-transitions)

&nbsp;

### Changing States Manually
We can change the state of a SnowState instance manually using the [.change()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#changestate_name-leave_func-enter_func) method.

**Example:**
```gml
fsm.add("A", {
  /* State Struct for A */
  some_event: function() {
    if (some_condition) fsm.change("B");
  }
});
```

&nbsp;

Thing(s) to keep in mind:
1. Calling `fsm.change()` changes the state immediately, but it still runs the rest of the event. To prevent the event from running any following code, you can end the event immediately when changing the state.
```gml
fsm.add("A", {
  some_event: function() {
    if (some_condition) {
      fsm.change("B");
      return;
    }
  }
}
```
or simply
```gml
fsm.add("A", {
  some_event: function() {
    if (some_condition) return fsm.change("B");
  }
}
```

&nbsp;

### Changing States Using Triggered Transitions
We can define transitions using [.add_transition()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#add_transitiontransition_name-source_state-dest_state-condition-leave_func-enter_func). A transition defines rules which can allow changing from a state (or multiple states) to a new state, if it passes a condition.

Transitions are not executed automatically. We have to trigger a transition using [.trigger()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#triggertransition_name), which will attempt to execute the transition.

**Example:**
```gml
fsm.add_transition("t_example", "A", "B", function() { return some_condition; });
```
and later, somewhere, we say:
```gml
fsm.trigger("t_example");
```
If the system is in state "A", triggering the transition "t_example" will change the state to "B" if `some_condition` is true.

&nbsp;

Thing(s) to keep in mind:
1. Triggers are executed according to the order they are defined.
2. When using inheritance, transitions defined in the state are prioritized. Then comes the parent's transitions, then the grandparent's transitions... and so on.

&nbsp;

![Comparison](https://user-images.githubusercontent.com/27750907/141503609-e3ff503b-faa7-4989-a507-575f9b0743c6.png)
<p align="center"><i>Simple comparsion between two ways of changing states</i></p>

&nbsp;


## Execution Flow
When changing a state, we can:
- [Use a state's leave/enter event](https://github.com/sohomsahaun/SnowState/wiki/Organizing-States#using-a-states-leaveenter-event)
- [Use custom leave/enter event](https://github.com/sohomsahaun/SnowState/wiki/Organizing-States#using-custom-leaveenter-event)
- [Extend a state's leave/enter event](https://github.com/sohomsahaun/SnowState/wiki/Organizing-States#extending-a-states-leaveenter-event)

&nbsp;

### Using a state's leave/enter event
The default leave/enter events (defined in the states themselves) are executed when we do not use the optional arguments in the `.change()` method.
Obviously, this is the default behavior.

&nbsp;

**Example (Manual):**
```gml
// In state "A"
fsm.change("B", undefined, undefined);
```
or simply
```gml
// In state "A"
fsm.change("B");
```
**Example (Triggered Transition):**
```gml
fsm.add_transition("t_example", "A", "B", function() { return true; }, undefined, undefined);
fsm.trigger("t_example");
```
or simply
```gml
fsm.add_transition("t_example", "A", "B");
fsm.trigger("t_example");
```

This does the following things (in order):
1. Executes the leave event of state **A**
2. Changes the state of `fsm` from **A** to **B**
3. Executes the enter event of state **B**

&nbsp;

### Using custom leave/enter event
We can choose to execute custom leave/enter events by overriding the default ones. This is done using the two optional arguments in the `.change()` method.
<br />`leave_func` lets us execute a custom function instead of the leave event of state **A**.
<br />`enter_func` lets us execute a custom function instead of the enter event of state **B**.

**Example (Manual):**
```gml
// In state "A"
fsm.change("B",
  undefined,
  function() {
    do_something();
  }
);
```
**Example (Triggered Transition):**
```gml
fsm.add_transition("t_example", "A", "B", undefined,
  undefined,
  function() {
    do_something();
  }
);
fsm.trigger("t_example");
```

This does the following things (in order):
1. Executes the leave event of state **A**
2. Changes the state of `fsm` from **A** to **B**
3. Executes a function, which:
    1. Executes a function `do_something`

**Example (Manual):**
```gml
// In state "A"
fsm.change("B",
  function() {
    do_something();
  },
  function() {
    do_something_else();
  }
);
```
**Example (Triggered Transition):**
```gml
fsm.add_transition("t_example", "A", "B", undefined,
  function() {
    do_something();
  },
  function() {
    do_something_else();
  }
);
fsm.trigger("t_example");
```

This does the following things (in order):
1. Executes a function, which:
    1. Executes a function `do_something`
2. Changes the state of `fsm` from **A** to **B**
3. Executes a function, which:
    1. Executes a function `do_something_else`

Overriding can also be used to skip a state's leave/enter event. We can pass an empty function.

**Example (Manual):**
```gml
// In state "A"
fsm.change("B",
  undefined,
  function() {}
);
```
**Example (Triggered Transition):**
```gml
fsm.add_transition("t_example", "A", "B", undefined,
  undefined,
  function() {}
);
fsm.trigger("t_example");
```

This skips the enter event of state **B**.

&nbsp;

### Extending a state's leave/enter event
Sometimes, we want to execute some code on top of a state's leave/enter event. To do so, we need to fetch the state's leave/enter event using the [.event_get_current_function()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#event_get_current_function) method, and then we can call it wherever we want in the function. <br />
Calling `.leave()` or `.enter()` doesn't work here since these are overridden already!

**Example (Manual):**
```gml
// In state "A"
fsm.change("B",
  undefined,
  function() {
    var _func = fsm.event_get_current_function();
    do_something_before_enter();
    _func();
    do_something_after_enter();
  }
);
```
**Example (Triggered Transition):**
```gml
fsm.add_transition("t_example", "A", "B", undefined,
  undefined,
  function() {
    var _func = fsm.event_get_current_function();
    do_something_before_enter();
    _func();
    do_something_after_enter();
  }
);
fsm.trigger("t_example");
```

This does the following things (in order):
1. Executes the leave event for state **A**
2. Changes the state of `fsm` from **A** to **B**
3. Executes a function, which:
    1. Gets the enter event of state **B** and stores it in a local variable `_func`
    2. Executes a function `do_something_before_enter`
    3. Executes the enter event of state **B**
    4. Executes a function `do_something_after_enter`