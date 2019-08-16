# How to use TileableNoise.js

***

## Syntax
```
new TileableNoise(r, fromX, toX, [fromY], [toY])
```
- **r**: The radius of the circle from where the noise is taken. It represents the noise scale.
- **fromX**, **toX**: Represents, respectively, the start and the end of loop that creates the noise, basically when the input value is either *fromX* or *toX*, the output value will be the same (loops over). They're represent the only axis when using .eval1D, and the *X* axis when using *.eval2D*.
- **[fromY]**, **[toY]**: If not passed in, will be set equal to *fromX* and *toX* respectively. They're only used for *.eval2D* as the *Y* axis.

***

## Methods

- **.eval1D(x, [t])**: Evaluates the noise at values *(x, t)*. The input *t* can be used to make animations. If undefined, *t* is set to 0. The resulting value is always in the range between 0 and 1.
- **.eval2D(x, y, [t])**: Evaluates the noise at values *(x, y)* according to the value *t*. The resulting value is always in the range between 0 and 1.
- **.newSeed([value])**: Sets the seed of the internal simplex noise object as value. If value in not passed in, a random seed is selected.

***

## Properties

- **fromX**: Stores the start of the *X* axis.
- **toX**: Stores the end of the *X* axis.
- **fromY**: Stores the start of the *Y* axis.
- **toY**: Stores the end of the *Y* axis.
- **error**: Equals *true* if the object was initialized incorrectly.
- **r1**: Stores the radius associated with the *X* axis.
- **r2**: Stores the radius associated with the *Y* axis.
- **seed**: Stores the current seed of the object.
- **simplexNoise**: Stores the Simplex Noise object by @jwagner.

***