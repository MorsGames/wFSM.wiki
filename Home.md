# WalrusFSM API Reference

## Constructors

### State()
A state that can be added to a StateMachine.

&nbsp;

### StateMachine()
A finite state machine.

&nbsp;

## Static Methods for State

### on_enter()
The function that gets called when the machine enters the current state.

&nbsp;

### on_leave()
The function that gets called when the machine leaves the current state.

&nbsp;

### update()
The function that gets called when the "update" fuction of the state machine is called.

&nbsp;

### draw()
The function that gets called when the "draw" fuction of the state machine is called.

&nbsp;

## Static Methods for StateMachine

### add(index, state)
Adds a state to the finite state machine.

|Param|Type|Description|
|---|---|---|
|index|anything|The unique index varable used to keep track of the state. Using enums is recommended, but you can also use strings if you really want to.|
|state|State|The state to be added.|

&nbsp;

### remove(index)
Removes a state from the finite state machine.

|Param|Type|Description|
|---|---|---|
|index|anything|Index of the state that's going to be removed.|

&nbsp;

### change(index)
Changes the current state of StateMachine to the provided index.

|Param|Type|Description|
|---|---|---|
|index|anything|Index of the state that's going to be set as the new one.|

&nbsp;

### next()
Changes the current state of the current StateMachine to the next one.

&nbsp;

### reset()
Works similarly to "change(index)" but it will "change" to the state that is already running, essentially resetting the current state.

&nbsp;

### get() ⇒ <code>real</code>
Returns the current state index of the current StateMachine.

**Returns:** The current state index of the current StateMachine.

&nbsp;

### count() ⇒ <code>real</code>
Returns the number of states within the current StateMachine.

**Returns:** The number of states within the current StateMachine.

&nbsp;

### timer() ⇒ <code>real</code>
Returns the number of frames that have passed since the State has been initialized.

**Returns:** The number of frames that have passed since the State has been initialized.

&nbsp;

### clear()
Clears all the states from the current StateMachine.

&nbsp;

### destroy()
Destroys the current StateMachine to free the memory.

&nbsp;

### update()
Executes the "update" function of the current State.

&nbsp;

### draw()
Executes the "draw" function of the current State.