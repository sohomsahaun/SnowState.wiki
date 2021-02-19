# Anonymous State Struct
_Type : Struct_

Contains the events for states.

**Note:** You do not need to define all the events when passing a state struct into [StateMachine](https://github.com/sohomsahaun/SnowState/wiki/StateMachine) or [StateMachine.add](https://github.com/sohomsahaun/SnowState/wiki/StateMachine#addstate-state_struct).

| Event | Description |
| --- |  --- |
| enter | Executes on entering the state |
| step | Executes every step of the state, should be used as the Step event |
| draw | Executes every step of the state, should be used as the Draw event |
| leave| Executes on leaving the state |

&nbsp;

**Example:**
```gml
// This is the "hit" state for oSnake in the demo

state.add("hit", {
  enter: function() {
    sprite_index = sSnakeHit;
    image_index = 0;
    hspd = spd*hitDir;
  },
  step: function() {
    if (hspd != 0) hspd = approach(hspd, 0, hitAcc);
      else state_switch("walk");
    if (place_meeting(x+hspd, y, oWall)) flip();
    move_and_collide();
  },
  draw: function() {
    var _ww = 6, _hh = 24, _height = 2;
    draw_healthbar(x-_ww, y-_hh, x+_ww, y-_hh+_height, (hp/hpMax)*100, c_black, c_red, c_green, 0, true, true);
    draw_self();
  }
});
```
This adds a "hit" state to `state`, an instance of StateMachine created previously.
