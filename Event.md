# Event
_Type : Function_

&nbsp;

Events are functions that define the sets of behavior for each state. Events are declared in the [state struct](https://github.com/sohomsahaun/SnowState/wiki/Anonymous-State-Struct) for each state.

Conceptually, events can be seen as GameMaker events (e.g. Create, Clean Up, Step, Draw GUI End), except user-defined events in SnowState needs to be called manually. Built-in events execute automatically, but you can choose to manually execute them or not execute them at all.

&nbsp;

**Built-in Events:**

| Event | Description |
| --- |  --- |
| enter | Executes on entering a state |
| leave | Executes on leaving a state |

&nbsp;

Built-in events execute automatically in two cases:

&nbsp;

1. After defining the initial state using [SnowState.add](https://github.com/sohomsahaun/SnowState/wiki/SnowState#addstate_name-state_struct).

```gml
state = new SnowState("idle");
state.add("idle", {
  enter: function() {
    show_debug_message("Hello!")
  }
}); // "Hello!"
```

You can choose to not execute that automatically using the optional second argument in the [SnowState](https://github.com/sohomsahaun/SnowState/wiki/SnowState#snowstateinitial_state-execute_enter) constructor.

```gml
state = new SnowState("idle", false);
state.add("idle", {
  enter: function() {
    show_debug_message("Hello!")
  }
});
```

And of course, the `enter` event can be invoked manually.

```gml
state.enter();  // "Hello!"
```

&nbsp;

2. Upon changing the state using [SnowState.change](https://github.com/sohomsahaun/SnowState/wiki/SnowState#changestate_name-leave_func-enter_func).

```gml
state.change("yeet");
```

This executes the `leave` event of the current state, changes the state to "yeet", and executes the `enter` event of the "yeet" state.
You can override both of these events using the optional arguments in the method.

```gml
state.change("yeet", function() {
  dead = true;
});
```

This overrides the default `leave` event of the current state and executes a different function, setting a variable `dead` to true. The default `enter` event of the "yeet" state is executed.

```gml
state.change("yeet", -1, function() {
  yeetLevel = 99;
});
```

This executes the default `leave` event of the current state, but overrides the default `enter` event of the "yeet" state and executes a different function, setting a variable `yeetLevel` to 99.

```gml
state.change("yeet", function() {}, function() {});
```

This does not execute any of the `enter` and `leave` events.