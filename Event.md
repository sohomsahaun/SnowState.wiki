_Type : Function_

&nbsp;

Events are functions that define the sets of behavior for each state. Events are declared in the [state struct](https://github.com/sohomsahaun/SnowState/wiki/Anonymous-State-Struct) for each state.

Conceptually, events can be seen as GameMaker events (e.g. Create, Clean Up, Step, Draw GUI End), except user-defined events in SnowState needs to be called manually. Built-in events execute automatically, but you can choose to manually execute them or not execute them at all.

As you might already guess, there are two types of events:
1. [Built-in Events](https://github.com/sohomsahaun/SnowState/wiki/Event#built-in-events)
2. [User-defined Events](https://github.com/sohomsahaun/SnowState/wiki/Event#user-defined-events)

Other concept(s):
- [Arguments in Event Functions](https://github.com/sohomsahaun/SnowState/wiki/Event#arguments-in-event-functions)
- [Default Event Functions](https://github.com/sohomsahaun/SnowState/wiki/Event#default-event-functions)

&nbsp;

> **NOTE:** <br />
  The following examples use manual state changing. You can read more about it in [Organizing States](https://github.com/sohomsahaun/SnowState/wiki/Organizing-States).

&nbsp;

## Built-in Events

There are two built-in events:
1. `enter`: Executes upon entering a state. Can be thought of as the "Create" event for a state.
2. `leave`: Executes upon leaving a state. Can be thought of as the "Destroy" event for a state.

&nbsp;

Built-in events execute automatically in two cases:

&nbsp;

1. After defining the initial state using [SnowState.add](https://github.com/sohomsahaun/SnowState/wiki/SnowState#addstate_name-state_struct).

```gml
fsm = new SnowState("idle");
fsm.add("idle", {
  enter: function() {
    show_debug_message("Hello!")
  }
}); // "Hello!"
```

You can choose to not execute that automatically using the optional second argument in the [SnowState](https://github.com/sohomsahaun/SnowState/wiki/SnowState#snowstateinitial_state-execute_enter) constructor.

```gml
fsm = new SnowState("idle", false);
fsm.add("idle", {
  enter: function() {
    show_debug_message("Hello!")
  }
});
```

And of course, the `enter` event can be invoked manually.

```gml
fsm.enter();  // "Hello!"
```

&nbsp;

2. Upon changing the state using [SnowState.change](https://github.com/sohomsahaun/SnowState/wiki/SnowState#changestate_name-leave_func-enter_func).

```gml
fsm.change("yeet");
```

This executes the `leave` event of the current state, changes the state to "yeet", and executes the `enter` event of the "yeet" state.
You can override both of these events using the optional arguments in the method.

```gml
fsm.change("yeet", function() {
  dead = true;
});
```

This overrides the default `leave` event of the current state and executes a different function, setting a variable `dead` to true. The default `enter` event of the "yeet" state is executed.

```gml
fsm.change("yeet", undefined, function() {
  yeetLevel = 99;
});
```

This executes the default `leave` event of the current state, but overrides the default `enter` event of the "yeet" state and executes a different function, setting a variable `yeetLevel` to 99.

```gml
fsm.change("yeet", function() {}, function() {});
```

This does not execute any of the `enter` and `leave` events.

&nbsp;

## User-defined Events
You can define your own events which need to be called manually. The event names could not be similar to the built-in members of [SnowState](https://github.com/sohomsahaun/SnowState/wiki/SnowState). It will throw an error if you try to do so.

The intended use for events is to organize what will happen in a GameMaker object event.

```gml
/// Create
fsm = new SnowState("idle");

fsm.add("idle", {
  enter: function() {
    color = c_blue;
  },
  step: function() {
    angle = point_direction(x, y, mouse_x, mouse_y);
    if (player_has_moved) fsm.change("walk");
  },
  draw: function() {
    draw_sprite_ext(sprite_index, image_index, 0, 0, 1, 1, angle, color, image_alpha);
  }
});

fsm.add("walk", {
  step: function() {
    angle = point_direction(x, y, mouse_x, mouse_y);
    if (!player_has_moved) fsm.change("idle");
  },
  end_step: function() {
    x = player.x;
    y = player.y;
  },
  draw: function() {
    draw_sprite_ext(sprite_index, image_index, 0, 0, 1, 1, angle, color, image_alpha);
  },
  leave: function() {
    color = c_white;
  },
});
```

`step`, `end_step` and `draw` are user-defined events, so those have to be executed manually. In the actual GameMaker events in the object, we call the events:

```gml
/// Step
fsm.step();

/// End Step
fsm.end_step();

/// Draw
fsm.draw();
```

Note that:

- You do not need to declare the events in every state. It's enough to declare the events in the states where you need them. For example, `end_step` and `leave` events are not declared in the "idle" state, and `enter` event is not declared in the "walk" state.

- You do not need to name the events the same as the GameMaker events. You don't even need actual events to execute the events!
```gml
/// Create
fsm = new SnowState("idle");

fsm.add("idle", {
  enter: function() {
    color = c_blue;
  },
  whatever: function() {
    angle = point_direction(x, y, mouse_x, mouse_y);
    if (angle == 60) fsm.something_weird();
    if (player_has_moved) fsm.change("walk");
  },
  something_weird: function() {
    show_debug_message("Woah!");
  }
  name_it: function() {
    draw_sprite_ext(sprite_index, image_index, 0, 0, 1, 1, angle, color, image_alpha);
  }
});

fsm.add("walk", {
  whatever: function() {
    angle = point_direction(x, y, mouse_x, mouse_y);
    if (!player_has_moved) fsm.change("idle");
  },
  i_want_to: function() {
    x = player.x;
    y = player.y;
  },
  name_it: function() {
    draw_sprite_ext(sprite_index, image_index, 0, 0, 1, 1, angle, color, image_alpha);
  },
  leave: function() {
    color = c_white;
  },
});

/// Step
fsm.whatever();

/// End Step
fsm.i_want_to();

/// Draw
fsm.name_it();
```

&nbsp;

## Arguments in Event Functions
You can pass arguments in event functions!
```gml
fsm.add("count_up", {
  count: function(_something) {
    show_debug_message(_something);
  }
});
```
```gml
/// Step event
fsm.count(counter++);
```
This will show the value of counter increasing in the output log when the system is in "count_up" state.

&nbsp;

## Default Event Functions
Notice the first example in the previous section. We used the same `draw` event for all the states. That's a bit redundant, right? No worries, we can fix this.

Introducing... [SnowState.event_set_default_function](https://github.com/sohomsahaun/SnowState/wiki/SnowState#event_set_default_functionevent-function)!

The example can be updated to:

```gml
fsm = new SnowState("idle");

fsm.event_set_default_function("draw", function() {
    draw_sprite_ext(sprite_index, image_index, 0, 0, 1, 1, angle, color, image_alpha);
});

fsm.add("idle", {
  enter: function() {
    color = c_blue;
  },
  step: function() {
    angle = point_direction(x, y, mouse_x, mouse_y);
    if (player_has_moved) fsm.change("walk");
  }
});

fsm.add("walk", {
  step: function() {
    angle = point_direction(x, y, mouse_x, mouse_y);
    if (!player_has_moved) fsm.change("idle");
  },
  end_step: function() {
    x = player.x;
    y = player.y;
  },
  leave: function() {
    color = c_white;
  }
});
```

You can also override the default function.
```gml
fsm.add("invisible", {
  draw: function() {}
});
```

This will not draw anything in the "invisible" state.