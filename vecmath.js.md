This is tutorial on functions available in `vecmath.js`, that can be used when the library is included into a js script.

It is located in `bin/lib` folder.

## Vec2

### `Vec2.get(obj, index)`
**Description:** Retrieves the `x` or `y` component of a vector based on an index.

**Parameters:**
- `obj` *(Vec2)*: The vector object.
- `index` *(number)*: `0` for `x`, `1` for `y`.

**Returns:** The corresponding component value or `NaN` if the index is invalid.

***
### `Vec2.set(obj, index, val)`
**Description:** Sets the `x` or `y` component of a vector.

**Parameters:**
- `obj` *(Vec2)*: The vector object.
- `index` *(number)*: `0` for `x`, `1` for `y`.
- `val` *(number)*: The new value to assign.

**Returns:** The modified vector object.

***
### `Vec2.setAll(obj, x, y)`
**Description:** Sets both `x` and `y` components of a vector.

**Parameters:**
- `obj` *(Vec2)*: The vector object.
- `x` *(number)*: New `x` value.
- `y` *(number)*: New `y` value.

**Returns:** The modified vector object.

***
### `Vec2.neg(obj, result)`
**Description:** Negates the components of a vector.

**Parameters:**
- `obj` *(Vec2)*: The input vector.
- `result` *(Vec2, optional)*: A vector to store the result. If omitted, a new vector is returned.

**Returns:** The negated vector.

***
### `Vec2.add(obj1, obj2, result)`
**Description:** Adds two vectors component-wise.

**Parameters:**
- `obj1` *(Vec2)*: The first vector.
- `obj2` *(Vec2)*: The second vector.
- `result` *(Vec2, optional)*: A vector to store the result. If omitted, a new vector is returned.

**Returns:** The resulting vector after addition.

***
### `Vec2.sub(obj1, obj2, result)`
**Description:** Subtracts one vector from another component-wise.

**Parameters:**
- `obj1` *(Vec2)*: The first vector.
- `obj2` *(Vec2)*: The second vector.
- `result` *(Vec2, optional)*: A vector to store the result. If omitted, a new vector is returned.

**Returns:** The resulting vector after subtraction.

***
### `Vec2.mul(obj1, obj2, result)`
**Description:** Multiplies two vectors component-wise.

**Parameters:**
- `obj1` *(Vec2)*: The first vector.
- `obj2` *(Vec2)*: The second vector.
- `result` *(Vec2, optional)*: A vector to store the result. If omitted, a new vector is returned.

**Returns:** The resulting vector after multiplication.


***
### `Vec2.scale(obj, scalar, result)`
**Description:** Scales a vector by a scalar value.

**Parameters:**
- `obj` *(Vec2)*: The vector object.
- `scalar` *(number)*: The scaling factor.
- `result` *(Vec2, optional)*: A vector to store the result. If omitted, a new vector is returned.

**Returns:** The scaled vector.

***
### `Vec2.dot(obj1, obj2)`
**Description:** Computes the dot product of two vectors.

**Parameters:**
- `obj1` *(Vec2)*: The first vector.
- `obj2` *(Vec2)*: The second vector.

**Returns:** The dot product of the two vectors.

***

### `Vec2.div(obj1, obj2, result)`
**Description:** Divides one vector by another component-wise.

**Parameters:**
- `obj1` *(Vec2)*: The numerator vector.
- `obj2` *(Vec2)*: The denominator vector.
- `result` *(Vec2, optional)*: Optional vector to store the result.

**Returns:** The resulting vector after division.

***
### `Vec2.swizzle(obj, index1, index2, result)`
**Description:** Retrieves selected components of a vector in a different order.

**Parameters:**
- `obj` *(Vec2)*: The source vector.
- `index1` *(number)*: Index of the first component.
- `index2` *(number)*: Index of the second component.
- `result` *(Vec2, optional)*: Optional vector to store the result.

**Returns:** Resulting vector.

***
### `Vec2.clamp(obj, lowerLimit, upperLimit, result)`
**Description:** Clamps a vector's components within a given range.

**Parameters:**
- `obj` *(Vec2)*: The vector to clamp.
- `lowerLimit` *(Vec2)*: The lower limit vector.
- `upperLimit` *(Vec2)*: The upper limit vector.
- `result` *(Vec2, optional)*: Optional vector to store the result.

**Returns:** Clamped vector.

***
### `Vec2.getLength(obj)`
**Description:** Computes the magnitude (length) of a vector.

**Parameters:**
- `obj` *(Vec2)*: The vector.

**Returns:** The length of the vector.

***
### `Vec2.sign(obj, result)`
**Description:** Returns the sign of each component of a vector.

**Parameters:**
- `obj` *(Vec2)*: The input vector.
- `result` *(Vec2, optional)*: Optional vector to store the result.

**Returns:** Sign of each component of a vector.

***
### `Vec2.abs(obj, result)`
**Description:** Returns the absolute values of a vector's components.

**Parameters:**
- `obj` *(Vec2)*: The input vector.
- `result` *(Vec2, optional)*: Optional vector to store the result.

**Returns:** Absolute vector.

***
### `Vec2.distance(obj1, obj2)`
**Description:** Computes the Euclidean distance between two vectors.

**Parameters:**
- `obj1` *(Vec2)*: The first vector.
- `obj2` *(Vec2)*: The second vector.

**Returns:** The distance between the two vectors.

***
### `Vec2.normalize(obj, result)`
**Description:** Returns the normalized (unit-length) version of a vector.

**Parameters:**
- `obj` *(Vec2)*: The vector to normalize.
- `result` *(Vec2, optional)*: Optional vector to store the result.

**Returns:** Normalized vector.

***
### `Vec2.equals(obj1, obj2, eps)`
**Description:** Checks if two vectors are approximately equal within a small tolerance.

**Parameters:**
- `obj1` *(Vec2)*: The first vector.
- `obj2` *(Vec2)*: The second vector.
- `eps` *(number, optional)*: The tolerance value. Defaults to 0.000001.

**Returns:** `true` if the vectors are equal within the tolerance, otherwise `false`.

***
### `Vec2.copy(obj, result)`
**Description:** Copies a vector.

**Parameters:**
- `obj` *(Vec2)*: The vector to copy.
- `result` *(Vec2, optional)*: Optional vector to store the result.

**Returns:** Copied vector.



