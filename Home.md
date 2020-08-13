## About
SnowState is a robust finite state machine for GameMaker Studio 2.3+. It's easy to set up and keeps the code neat and organized.

## Documentation
Structs
* [StateMachine](https://github.com/sohomsahaun/SnowState/wiki/StateMachine)
* [State Struct](https://github.com/sohomsahaun/SnowState/wiki/State-Struct)

Functions
* [state_switch](https://github.com/sohomsahaun/SnowState/wiki/state_switch)
* [get_current_state](https://github.com/sohomsahaun/SnowState/wiki/get_current_state)
* [get_previous_state](https://github.com/sohomsahaun/SnowState/wiki/get_previous_state)

**Note:**

As of now, the IDE can not detect optional arguments in functions unless the argument array is used (or mentioned) in the function.

`if (0) return argument[0];` is a hacky way to let the IDE know that we are using optional arguments in the function. Otherwise, you will get some annoying IDE warnings, but the game would compile fine.

## Author
SnowState is written and maintained by [@sohomsahaun](https://twitter.com/sohomsahaun). If you face any issues or have a feature request, please create a [New Issue](https://github.com/sohomsahaun/SnowState/issues)!