We can change the state of a SnowState instance using the [.change()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#changestate_name-leave_func-enter_func) method.

&nbsp;

> **NOTE:** <br />
The following examples assume that the system **fsm** is in state **A**, and we are changing that to state **B**.

&nbsp;

Calling `fsm.change()` changes the state immediately, but it still runs the rest of the event. To prevent the event from running any following code, you can end the event immediately when changing the state.
```gml
// In state "A"
if (some_condition) {
  fsm.change("B");
  return;
}
```
or simply:
```gml
// In state "A"
if (some_condition) return fsm.change("B");
```

&nbsp;

When changing a state, we can:
- [Use a state's leave/enter event](https://github.com/sohomsahaun/SnowState/wiki/Changing-States#using-a-states-leaveenter-event)
- [Use custom leave/enter event](https://github.com/sohomsahaun/SnowState/wiki/Changing-States#using-custom-leaveenter-event)
- [Extend a state's leave/enter event](https://github.com/sohomsahaun/SnowState/wiki/Changing-States#extending-a-states-leaveenter-event)

&nbsp;

## Using a state's leave/enter event
The default leave/enter events (defined in the states themselves) are executed when we do not use the optional arguments in the `.change()` method.
Obviously, this is the default behavior.

&nbsp;

**Example:**
```gml
// In state "A"
fsm.change("B",
  undefined,
  undefined
);
```
or simply
```gml
// In state "A"
fsm.change("B");
```

This does the following things (in order):
1. Executes the leave event of state **A**
2. Changes the state of `fsm` from **A** to **B**
3. Executes the enter event of state **B**

&nbsp;

## Using custom leave/enter event
We can choose to execute custom leave/enter events by overriding the default ones. This is done using the two optional arguments in the `.change()` method.
<br />`leave_func` lets us execute a custom function instead of the leave event of state **A**.
<br />`enter_func` lets us execute a custom function instead of the enter event of state **B**.

**Example:**
```gml
// In state "A"
fsm.change("B",
  undefined,
  function() {
    do_something();
  }
);
```

This does the following things (in order):
1. Executes the leave event of state **A**
2. Changes the state of `fsm` from **A** to **B**
3. Executes a function, which:
    1. Executes a function `do_something`

**Example:**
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

This does the following things (in order):
1. Executes a function, which:
    1. Executes a function `do_something`
2. Changes the state of `fsm` from **A** to **B**
3. Executes a function, which:
    1. Executes a function `do_something_else`

Overriding can also be used to skip a state's leave/enter event. We can pass an empty function.

**Example:**
```gml
// In state "A"
fsm.change("B",
  undefined,
  function() {}
);
```

This skips the enter event of state **B**.

&nbsp;

## Extending a state's leave/enter event
Sometimes, we want to execute some code on top of a state's leave/enter event. To do so, we need to fetch the state's leave/enter event using the [.event_get_current_function()](https://github.com/sohomsahaun/SnowState/wiki/SnowState#event_get_current_function) method, and then we can call it wherever we want in the function. <br />
Calling `.leave()` or `.enter()` doesn't work here since these are overridden already!

**Example:**
```gml
// In state "A"
fsm.change("B",
  undefined,
  function() {
    var _func = event_get_current_function();
    do_something_before_enter();
    _func();
    do_something_after_enter();
  }
);
```

This does the following things (in order):
1. Executes the leave event for state **A**
2. Changes the state of `fsm` from **A** to **B**
3. Executes a function, which:
    1. Gets the enter event of state **B** and stores it in a local variable `_func`
    2. Executes a function `do_something_before_enter`
    3. Executes the enter event of state **B**
    4. Executes a function `do_something_after_enter`