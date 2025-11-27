# Setters
Setters are functions that quite literally set things for you. Using setters *will* update the default attributes of the simulation.

## Rotation (Facing)
```py
# Other Aliases: facing, face, f
rotation(
  angle: float = 0
)
```

Sets the player's default facing to `angle`.

## Turn
```py
# No Other Alias
turn(
  angle: float = 0
)
```

Turn the player `angle` degrees AND set that new facing to be default.

## Anglequeue
```py
# Other Aliases: aq, qa
anglequeue(
  *angles: float
)
```

This function takes as many angles as you wish separated by commas. This queues up angles to turn to for each subsequent movement tick AND sets those new angles as the default.

For example, `aq(1,2,3,4) s(6)` is equivalent to `f(1) s f(2) s f(3) s f(4) s(3)`.

> On this version of Mothball, if a movement function is given a `rotation` argument, it uses that `rotation` argument and the `anglequeue` is paused. That means doing `aq(1,2,3) s s(1,10) s` is equivalent to `f(1) s s(1,10) f(2) s`, with `3` not being used in this sequence.

## Turnqueue
```py
# Other Aliases: tq, qt
turnqueue(
  *angles: float
)
```

This function takes as many angles as you wish separated by commas. This queues up angles for the player to turn for each subsequent movement tick AND sets the resulting new angles as the default.

For example, `tq(1,2,3,4) s(6)` is equivalent to `turn(1) s turn(2) s turn(3) s turn(4) s(3)`, which is equivalent to `aq(1,3,6,10) s(6)`.

> `anglequeue` and `turnqueue` are separate queues which will be used whenenver available. To avoid confusion, please try to not use both on the same tick.

## Setposz
```py
# Other Aliases: posz, z
setposz(
  z: float = 0
)
```

Sets the player's Z position.

## Addx
```
# No Other Alias
addx(
  x: float = 0
)
```

Add to the player's X position.

## Addz
```
# No Other Alias
addz(
  z: float = 0
)
```

Add to the player's Z position.

## Setposx
```py
# Other Aliases: posx, x
setposx(
  x: float = 0
)
```

Sets the player's X position.

## Setpos and `|`
```py
# Other Aliases: pos, xz
setpos(
  x: float = 0,
  z: float = 0
)
```

Sets the player's X and Z position. `|` is an alias of `setpos(x=0,z=0)`

## Setvz
```py
# Other Aliases: vz
setvz(
  speed: float = 0
```

Sets the player's Z velocity.

## Setvx
```py
# Other Aliases: vx
setvx(
  speed: float = 0
```

Sets the player's X velocity.

## Setv
```py
# Other Aliases: vel
setv(
  vx: float = 0,
  vz: float = 0
)
```

Sets the player's X and Z velocities.

## Air Sprint Delay
```py
# Main function: air_sprint_delay
# Other Aliases: sprintdelay, sdel
air_sprint_delay(
  sprint_delay: bool = True
)
```

Change the air sprint delay, which is present in 1.19.3-

If air sprint delay is toggled on, activating and deactivating sprint in midair is 1 tick delayed.

## Sneak Delay
```py
# Other Aliases: sndel
sneakdelay(
  sn_delay: bool = True
)
```

Change the sneak delay, which is present in 1.20+.

If sneak delay is toggled on, activating and deactivating sneak is 1 tick delayed.

## Inertia
```py
# No Other Alias
inertia(
  value: float = 0.005
)
```

Sets the inertia threshold. In 1.8 and below, it is `0.005` and on later versions, it is `0.003`. Mothball inertia is set to `0.005` by default.

## Version
```py
# Other Aliases: ver, v
version(
  string: str = "1.8"
)
```

Sets the simulation's version and appropiately handles `air_sprint_delay` and `inertia`. See those functions for details on their functionality.

The version should be either in the form `major.minor` or `major.minor.patch`. For example, `1.21.2`.

## Setprecision
```py
# Other Aliases: precision, pre
setprecision(
  precision: int = 6
)
```

Sets the simulation's output decimal precision (default 6 decimal places).

## Setslip
```py
# Other Aliases: slip
setslip(
  value: float = 0.6
)
```

Sets the simulation's default GROUND slipperiness (default 0.6). Below are some common in game slip values.

|block|slip value|
|-|-|
|normal|0.6|
|slime|0.8|
|ice/packed ice|0.98|
|blue ice|0.989|

## Speed
```py
# No Other Aliases
speed(
  amplifier: int = 0
)
```

Sets the player's speed potion effect, ranging from 0 to 255.

## Slowness
```py
# Other Aliases: slow
slowness(
  amplifier: int = 0
)
```

Sets the player's slowness potion effect, ranging from 0 to 255. Slowness 7 and beyond are equivalent, even with speed. Futher explanation on the [mcpk wiki status effects page](<https://www.mcpk.wiki/wiki/Status_Effects>)

## Var
```py
# No Other Alias
var(
  name: str = "",
  input: Any = ""
)
```

Assign a new variable named `name` to the value `input`. Mothball will automatically detect if `input` is a number or a string. For example, calling `var(m, 2 + 4)` assigns `m` to the value `6`. Variables persist across discord servers and channels until Mothball restarts.

## Define
```py
# Other Aliases: def
define(
  name: str = "",
  sequence: str = "",
  *args: str = ""
)
```

Create a new function called `name`, which when called will execute `sequence` with `*args`. The argument `*args` are all comma separated. Custom defined functions  persist across discord servers and channels until Mothball restarts.

For example, 
```py
def(
  3bcbwmm, 
  f(angle) -wj(duration) -w | sj(duration), 
  duration, angle
)
```

- `3bcbwmm` is the name
- `f(angle) -wj(duration) -w | sj(duration)` is the sequence, with `angle` and `duration` which will be our custom arguments.
- `duration` and `angle` are our arguments, which will be numbers.

Calling `3bcbwmm(2, 11)` is equivalent to `f(2) -wj(11) -w | sj(11)`

### Limitations
> This version of Mothball does not allow users to provide a default value for arguments in a user-defined functions. In the previous example, calling `3bcbwmm(3)` would raise an error.
> 
> Additionally, the user cannot provide a docstring to give information about the user-defined function.