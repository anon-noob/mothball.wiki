# Calculators
These functions do things more than just calculating minecraft movement, they actually do math and are probably the most powerful functions Mothball has to offer.

## Repeat
```py
# Other Aliases: rep, r
repeat(
  sequence: str = "",
  count: int = 1
)
```

Executes `sequence` `count` times. For example, `r(sj(2) outz,3)` is equivalent to `sj(2) outz sj(2) outz sj(2) outz`

> ### Limitations
> Because this is a discord bot, `print` cannot be used inside the `repeat` function no more than 100 times in one simulation. It is up to whoever hosting the bot to determine if and where massive print operations can occur. Links will not be printed, and pings will not ping the target.

## Z_bwmm
```py
# Other Aliases: zbwmm, bwmm
z_bwmm(
  mm: float = 1.0,
  strat: str = "sj45(12)"
)
```

Performs `strat` with an initial speed such that `mm` blocks of momentum is covered while performing it.

If the strat runs into inertia while being performed with the optimal speed, then the distance will be incorrect.

Outputs the speed required and the resulting distance.

By default, it assumes the player starts on the ground. Prefix it with the desired movement function to indicate the starting conditions. For example, use `sta` to indicate that the speed found must be done in air. The simulation is therefore: `sta bwmm(2, sj(12))`

## X_bwmm
```py
# Other Aliases: xbwmm
x_bwmm(
  mm: float = 1.0,
  strat: str = "sj45(12)"
)
```

The X axis version of `z_bwmm`.

## xz_bwmm
```py
# Other Aliases: xzbwmm
xz_bwmm(
  xmm: float = 1.0,
  zmm: float = 1.0,
  strat: str = "sj45(12)"
)
```

The 2-axis version of the `bwmm` functions.

## Z_inv
```py
# Other Aliases: zinv, inv
z_inv(
  dist: float = 1.6,
  strat: str = "sj45(12)"
)
```

Performs `strat` with an initial speed such that the player's resulting displacement is `dist`.

If the strat runs into inertia while being performed with the optimal speed, then the distance will be incorrect.

Outputs the speed required and the resulting distance.

By default, it assumes the player starts on the ground. Prefix it with the desired movement function to indicate the starting conditions. For example, use `st[block]` to indicate that the speed found must be done on the ground while sword blocking. The simulation is therefore: `st[block] inv(2, sj(12))`. I am not sure when this specific initial condition is actually useful though...

## X_inv
```py
# Other Aliases: xinv
z_inv(
  dist: float = 1.6,
  strat: str = "sj45(12)"
)
```

The X axis version of `z_inv`.

## xz_inv
```py
# Other Aliases: xzinv
xz_inv(
  x: float = 1.6,
  z: float = 1.6,
  strat: str = "sj45(12)"
)
```

The 2-axis version of the `inv` functions.

## Z_speedreq
```py
# Other Aliases: zspeedreq, speedreq
z_speedreq(
  blocks: float = 5.0,
  strat: str = "sj45(12)"
)
```

Performs `strat` with an initial speed such that the player travels `blocks` blocks.

If the strat runs into inertia while being performed with the optimal speed, then the distance will be incorrect.

Outputs the speed required and the resulting distance.

By default, it assumes the player starts on the ground. Prefix it with the desired movement function to indicate the starting conditions. For example, use `sa[water]` to indicate that the optimal speed must be done inside water. The simulation is as follows: `sa[water] speedreq(4.125, sj45(11))`.

## X_speedreq
```py
# Other Aliases: xspeedreq
x_speedreq(
  dist: float = 5.0,
  strat: str = "sj45(12)"
)
```

The X axis version of `z_speedreq`.

## xz_speedreq
```py
# Other Aliases: xzspeedreq
xz_speedreq(
  xb: float = 3.0,
  zb: float = 4.0,
  strat: str = "sj45(12)"
)
```

The 2-axis version of the `speedreq` functions.

## Jump Info
```py
# Other aliases: ji
jumpinfo(
  x: float = 4,
  z: float = 3,
)
```

Displays information about an `x` by `z` jump, including its absolute distance, and optimal angle.

## Blip
```py
# No other alias
blip(
  num_blips: int = 1,
  blip_height: float = 0.0625,
  init_height: float = 0.0625,
  *,
  init_vy: float = 0.42,
  inertia: float = 0.005,
  jump_boost: int = 0
)
```

Attempt to do `num_blips` blips, terminating early if a blip fails. The `blip_height` represents the elevation difference between the two blocks used for blipping. `init_height` represents which of the two block to start on. `init_vy` provides the initial player's y velocity, default 0.42, which is the initial y velocity of a normal jump. If inertia is not provided, it will use the current inertia threshold. The `jump_boost` keyword argument represents the player's jump boost potion amplifier, which is an integer from 0 (no effect) to 256 (max effect). Values above 127 do not accurately represent in game results.

This function displays information on each blip.

For an example of usage, consider a blip using a block and a carpet. The elevation difference is `0.0625`, so `blip_height = 0.0625`. If we want to start the blip from the carpet, then `init_height = 0.0625`. If we want to start from the block instead, then `init_height = 0`.

## Height
```py
# No other alias
height(
  after_num_ticks: int = 12,
  ceiling: float = None,
  *,
  inertia: float = 0.005,
  jump_boost: int = 0
)
```

Calculate the player's y position `after_num_ticks` after a jump. A ceiling can be provided (example, 3 block ceiling); default no ceiling. If inertia is not provided, it will use the current inertia threshold. The `jump_boost` keyword argument represents the player's jump boost potion amplifier, which is an integer from 0 (no effect) to 256 (max effect). Values above 127 do not accurately represent in game results.


## Possibilities
```py
# Other Aliases: zposs, poss
possibilities(
  sequence: str = "sj45(100)"
  mindistance: float = 0.01
  offset: float32 = 0.6
  miss: float = None
)
```

Performs `sequence` and displays ticks where z is within `mindistance` above a pixel. Below are some helpful offsets.

|block|offsets|
|-|-|
|Blocks|0.6|
|Water/Web|0.599|
|Slime/Ladder|0.3|
|Avoid|0.0|
|Neo|-0.6|

The `mindistance` must be less than a pixel (0.0625).

If `miss` is a nonzero number, displays ticks where x is within `miss` below a pixel.

## XPossibilities
```py
# Other Aliases: xposs
xpossibilities(
  sequence: str = "sj45(100)"
  mindistance: float = 0.01
  offset: float32 = 0.6
  miss: float = None
)
```

The X axis version of `zpossibilities`.

## XZpossibilities
```
coming soon!
```

## Z inertia listener
```py
# Other aliases: zil
zinertialistener(
  inputs: str = "sj45(12)",
  tolerance: float = 0.002
)
```

While executing `inputs`, display the velocity on ticks where the z speed hits or almost hits inertia with the tolerance. That is, display z speed if $|0.91 \times S \times Vz| < \text{inertia threshold} + |\text{tolerance}|$ where $S$ is the slipperiness, and $Vz$ is the z speed.

## X inertia listener
```py
# Other aliases: xil
xinertialistener(
  inputs: str = "sj45(12)",
  tolerance: float = 0.002
)
```

While executing `inputs`, display the velocity on ticks where the x speed hits or almost hits inertia with the tolerance. That is, display x speed if $|0.91 \times S \times Vx| < \text{inertia threshold} + |\text{tolerance}|$ where $S$ is the slipperiness, and $Vx$ is the x speed.

## Taps
```
# No Other Alias
taps(
  sequence_or_number: str | int = ""
)
```

Syntax: `taps(seq1[, count1], seq2[, count2], ...)`

Runs each sequence until the player fully stops **on the ground**, or based on the last executed movement function.
    
Sequences can be provided as standalone arguments which will run once, or it can have a number following it, indicating how many times to execute it.

**NOTE 1:** Sneak delay is toggled off while executing taps.

**NOTE 2:** To do air taps, provide all necessary air ticks, for example `taps(stj sa sta(10))` is not the same as `taps(sa)`

Example: `taps(sneak, 3)`. Execute `sneak` and stop moving until the player is stationary, for a total of 3 times. In parkour notation, this is equivalent to "3st W" or "3 shift tap W"

Example: `taps(walk, stj sneakair sta(10), 2)` executes `walk` once and `stj sneakair sta(10)` twice. In parkour notation, "1ut W 2ast W".

Example: `taps(walk[water](5))` walk while in water for 5t, then stops in water since the player was in water.