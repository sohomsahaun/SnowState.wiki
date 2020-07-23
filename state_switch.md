# state_switch(state, [perf, leave_func, enter_func])
_Type : Function_

Switches the state, performing the leave event for the current state and enter event for the next state by default. You can override the declared functions or have them not perform at all.

**Returns:** N/A

| Argument | Type | Description |
| --- | --- | --- |
| state | String | State to switch to |
| [perf] | Boolean | Whether leave/enter events should be performed or not <br /> **Default:** true |
| [leave_func] | Function | Custom leave event for the state <br /> For the default event, set it to -1 <br /> **Default:** Leave event for the state (if any) defined in the [State Struct](https://github.com/sohomsahaun/SnowState/wiki/State-Struct) |
| [enter_func] | Function | Custom enter event for the next state <br /> For the default event, set it to -1 <br /> **Default:** Enter event for the state (if any) defined in the [State Struct](https://github.com/sohomsahaun/SnowState/wiki/State-Struct) |

&nbsp;

**Examples:**

```gml
if (keyboard_check_pressed(vk_space)) {
  state_switch("attack");
}
```
This switches the state to "attack" if the Space key is pressed, performing the `leave` event for the current state and the `enter` event for the "attack" state. 


```gml
if (keyboard_check_pressed(vk_space)) {
  state_switch("attack", true, -1, function() {
    show_debug_message("Overridden enter event for the attack state");
  });
}
```
This switches the state to "attack" if the Space key is pressed, performing the `leave` event for the current state and overriding the `enter` event for the "attack" state. 

