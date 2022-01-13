## Index ##
**Basic Methods**
+ [.exists()](#exists)
+ [.clear()](#clear)
+ [.destroy()](#destroy)

**Properties**
+ [.alpha(alpha1, [alpha2], [alpha3])](#alpha-alpha1-alpha2-alpha3)**\***
+ [.blend(additive)](#blend-additive)**\***
+ [.color(color1, [color2], [color3])](#color-color1-color2-color3) / [colour(colour1, [colour2], [colour3])](#colour-colour1-colour2-colour3)**\***
+ [.direction(min, max, [increase], [wiggle]](#direction-min-max-increase-wiggle)**\***
+ [.gravity(amount, direction)](#gravity-amount-direction)**\***
+ [.life(min, max)](#life-min-max)**\***
+ [.orientation(min, max, [increase], [wiggle], [relative])](#orientation-min-max-increase-wiggle-relative)**\***
+ [.scale(xscale, yscale)](#scale-xscale-yscale)**\***
+ [.shape(shape)](#shape-shape)**\***
+ [.size(min, max, [increase], [wiggle])](#size-min-max-increase-wiggle)**\***
+ [.speed(min, max, [increase], [wiggle])](#speed-min-max-increase-wiggle)**\***
+ [.sprite(sprite, anim, stretch, random)](#sprite-sprite-anim-stretch-random)**\***

**Stream/Burst**
+ [.step(type, num)](#step-type-num)**\***
+ [.death(type, num)](#death-type-num)**\***

---
## Basic Methods ##

### `exists()` ###

**Returns:** *Boolean*

Returns whether this ParticleType exists.

### `clear()` ###

**Returns:** N/A

Reset ParticleType properties to their 'default' values.

### `destroy()` ###

**Returns:** N/A

Removes ParticleType from memory.

## Properties ##

### `alpha( alpha1, [alpha2], [alpha3])` ###

**Returns:** *self*

Set up to 3 alpha values for the ParticleType to blend through its lifetime.

### `blend( additive)` ###

**Returns:** *self*

Toggle **additive blendmode** when drawing this ParticleType.

### `color( color1, [color2], [color3])` ###

**Returns:** *self*

Set up to 3 color values for the ParticleType to blend through its lifetime.

### `colour( colour1, [colour2], [colour3])` ###

**Returns:** *self*

See [color()](#color-color1-color2-color3).

### `direction( min, max, [increase], [wiggle]` ###

**Returns:** *self*

Set the movement direction of the ParticleType.

### `gravity( amount, direction)` ###

**Returns:** *self*

Set the gravity strength/direction that affects the ParticleType during its lifetime.

### `life( min, max)` ###

**Returns:** *self*

Set the minimum/maximum lifespan of new instances of this ParticleType.

### `orientation( min, max, [increase], [wiggle], [relative])` ###

**Returns:** *self*

Set 'image_angle' properties of the associated sprite of this ParticleType.

### `scale( xscale, yscale)` ###

**Returns:** *self*

Set initial values for both 'image_xscale'/'image_yscale' of the associated sprite of this ParticleType.

### `shape( shape)` ###

**Returns:** *self*

Use a built-in GameMaker particle sprite on this ParticleType.

### `size( min, max, [increase], [wiggle])` ###

**Returns:** *self*

Set `size` properties of the associated sprite of this ParticleType.

### `speed( min, max, [increase], [wiggle])` ###

**Returns:** *self*

Set the movement speed of the ParticleType.

### `sprite( sprite, anim, stretch, random)` ###

**Returns:** *self*

Set up a custom sprite to use on this ParticleType.

## Stream/Burst ##

> **Note:** The following functions allow you to define a **ParticleType** to stream or burst *another* **ParticleType**, essentially creating an *emitter* on every new particle that is created. Use these functions *with caution*, as they can exponentially increase the amount of particles that are generated, which can significantly impact performance.

### `step( type, num)` ###

**Returns:** N/A

Set this ParticleType to stream another ParticleType on itself during its lifetime.

### `death( type, num)` ###

**Returns:** N/A

Set this ParticleType to 'burst' another ParticleType on itself at the end of its lifetime.