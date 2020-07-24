# get_previous_state(id)
_Type : Function_

Returns the previous state an instance was in (if applicable), "undefined" otherwise.

**Returns:** String / undefined

| Argument | Type | Description |
| --- | --- | --- |
| id | Instance ID | Instance to get the previous state of |

&nbsp;

**Example:**

```gml
var _inst = instance_place(x, y, oTreasure);
if (_inst != noone) {
  if (get_previous_state(_inst) == "closed") {
    state_switch("interacting");
  }
}
```
This checks if there is an instance of `oTreasure` in collision. If there is and it's previous state was "closed", state of the calling instance is switched to "interacting".