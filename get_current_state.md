# get_current_state(id)
_Type : Function_

Returns the current state an instance is in (if applicable), "undefined" otherwise.

**Returns:** String / undefined

| Argument | Type | Description |
| --- | --- | --- |
| id | Instance ID | Instance to get the current state of |

&nbsp;

**Example:**

```gml
var _inst = instance_place(x, y, oTreasure);
if (_inst != noone) {
  if (get_current_state(_inst) == "opened") {
    state_switch("looting");
  }
}
```
This checks if there is an instance of `oTreasure` in collision. If there is and it's state is "opened", state of the calling instance is switched to "looting".