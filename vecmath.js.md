This is tutorial on functions available in `vecmath.js`, that can be used when the library is included into a js script.

It is located in `bin/lib` folder.

## Vec2 functions

### `Vec2.get(obj, index)`
**Description:** Retrieves the `x` or `y` component of a vector based on an index.

**Parameters:**
- `obj` *(Vec2)*: The vector object.
- `index` *(number)*: The index (0 = x, 1 = y).

**Returns:** The corresponding component value or `NaN` if the index is invalid.

***
### `Vec2.set(obj, index, val)`
**Description:** Sets the `x` or `y` component of a vector.

**Parameters:**
- `obj` *(Vec2)*: The vector object.
- `index` *(number)*: The index (0 = x, 1 = y).
- `val` *(number)*: The new value to assign.

**Returns:** The modified vector.

***
### `Vec2.setAll(obj, x, y)`
**Description:** Sets all components of the vector.

**Parameters:**
- `obj` *(Vec2)*: The vector object.
- `x` *(number)*: New `x` value.
- `y` *(number)*: New `y` value.

**Returns:** The modified vector.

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

## Vec3 functions

### `Vec3.get(obj, index)`
**Description:** Retrieves the `x`, `y` or `z` component of a vector based on the index.

**Parameters:**
- `obj` *(Vec3)*: The vector object.
- `index` *(number)*: The index (0 = x, 1 = y, 2 = z).

**Returns:** The corresponding component value or `NaN` if the index is invalid.

***
### `Vec3.set(obj, index, val)`
**Description:** Sets the `x`, `y` or `z` component of the vector.

**Parameters:**
- `obj` *(Vec3)*: The vector object.
- `index` *(number)*: The index (0 = x, 1 = y, 2 = z).
- `val` *(number)*: The new value to assign.

**Returns:** The modified vector object.

***
### `Vec3.setAll(obj, x, y, z)`
**Description:** Sets all components of the vector.

**Parameters:**
- `obj` *(Vec3)*: The vector object.
- `x` *(number)*: New `x` value.
- `y` *(number)*: New `y` value.
- `z` *(number)*: New `z` value.

**Returns:** The modified vector object.

***
### `Vec3.neg(obj, result)`
**Description:** Negates the components of a vector.

**Parameters:**
- `obj` *(Vec3)*: The input vector.
- `result` *(Vec3, optional)*: A vector to store the result. If omitted, a new vector is returned.

**Returns:** The negated vector.


***
### `Vec3.add(obj1, obj2, result)`
**Description:** Adds two vectors.

**Parameters:**
- `obj1` *(Vec3)*: The first vector.
- `obj2` *(Vec3)*: The second vector.
- `result` *(Vec3, optional)*: A vector to store the result. If omitted, a new vector is returned.

**Returns:** The resulting vector after addition.

***
### `Vec3.sub(obj1, obj2, result)`
**Description:** Subtracts one vector from another.

**Parameters:**
- `obj1` *(Vec3)*: The first vector.
- `obj2` *(Vec3)*: The second vector.
- `result` *(Vec3, optional)*: A vector to store the result. If omitted, a new vector is returned.

**Returns:** The resulting vector after subtraction.

***
### `Vec3.mul(obj1, obj2, result)`
**Description:** Multiplies two vectors.

**Parameters:**
- `obj1` *(Vec3)*: The first vector.
- `obj2` *(Vec3)*: The second vector.
- `result` *(Vec3, optional)*: A vector to store the result. If omitted, a new vector is returned.

**Returns:** The resulting vector after multiplication.

***

### `Vec3.cross(obj1, obj2, result)`
**Description:** Computes the cross product of two vectors, returning a vector perpendicular to both.

**Parameters:**
- `obj1` *(Vec3)*: The first vector.
- `obj2` *(Vec3)*: The second vector.
- `result` *(Vec3, optional)*: A vector to store the result. If omitted, a new vector is returned.

**Returns:** The cross product vector.

***

### `Vec3.cross2(obj1, obj2, fallback)`
**Description:** Computes a normalized cross product, using a fallback if vectors are nearly parallel.

**Parameters:**
- `obj1` *(Vec3)*: The first vector.
- `obj2` *(Vec3)*: The second vector.
- `result` *(Vec3, optional)*: Vector used when inputs are nearly parallel.

**Returns:** A perpendicular vector or fallback if needed.

***

### `Vec3.scale(obj, scalar, result)`
**Description:** Scales a vector by a scalar value.

**Parameters:**
- `obj` *(Vec3)*: The vector object.
- `scalar` *(number)*: The scaling factor.
- `result` *(Vec3, optional)*: A vector to store the result. If omitted, a new vector is returned.

**Returns:** The scaled vector.

***
### `Vec3.dot(obj1, obj2)`
**Description:** Computes the dot product of two vectors.

**Parameters:**
- `obj1` *(Vec3)*: The first vector.
- `obj2` *(Vec3)*: The second vector.

**Returns:** The dot product of the two vectors.

***


### `Vec3.angle(obj1, obj2, upVector)`
**Description:** Finds the angle (radians) between two vectors. Returns a signed angle if 'upVector' is given.

**Parameters:**
- `obj1` *(Vec3)*: The first vector.
- `obj2` *(Vec3)*: The second vector.
- `upVector` *(Vec3, optional)*: Defines orientation for signed angles.

**Returns:** The angle in radians.

***

### `Vec3.div(obj1, obj2, result)`
**Description:** Divides one vector by another.

**Parameters:**
- `obj1` *(Vec3)*: The numerator vector.
- `obj2` *(Vec3)*: The denominator vector.
- `result` *(Vec3, optional)*: Optional vector to store the result.

**Returns:** Vector after division.

***
### `Vec3.swizzle(obj, index1, index2, index3, result)`
**Description:** Retrieves selected components of a vector in a different order.

**Parameters:**
- `obj` *(Vec3)*: The source vector.
- `index1` *(number)*: Index of the first component.
- `index2` *(number)*: Index of the second component.
- `index3` *(number)*: Index of the third component.
- `result` *(Vec3, optional)*: Optional vector to store the result.

**Returns:** Selected components of a vector in a different order.

***
### `Vec3.clamp(obj, lowerLimit, upperLimit, result)`
**Description:** Clamps a vector's components within a given range.

**Parameters:**
- `obj` *(Vec3)*: The vector to clamp.
- `lowerLimit` *(Vec3)*: The lower limit vector.
- `upperLimit` *(Vec3)*: The upper limit vector.
- `result` *(Vec3, optional)*: Optional vector to store the result.

**Returns:** Clamped vector.

***

### `Vec3.lerp(fromObj, toObj, t, result)`
**Description:** Performs linear interpolation (LERP) between two vectors based on 't'.

**Parameters:**
- `fromObj` *(Vec3)*: Start vector.
- `toObj ` *(Vec3)*: End vector.
- `t` *(number)*: Interpolation factor (0 to 1).
- `result` *(Vec3, optional)*: Stores the result if provided.

**Returns:** An interpolated vector.

***

### `Vec3.applyQuaternion(obj, q, result)`
**Description:** Rotates a vector using a quaternion.

**Parameters:**
- `obj` *(Vec3)*:  Vector to rotate.
- `q` *(Quaternion)*: Rotation quaternion.
- `result` *(Vec3, optional)*: Stores the result if provided.

**Returns:** The rotated vector.

***

### `Vec3.min(vectors)`
**Description:** Finds the smallest vector based on length.

**Parameters:**
- `vectors` *(Vec3[])*: List of vectors.

**Returns:** The shortest vector.

***

### `Vec3.max(vectors)`
**Description:** Finds the largest vector based on length.

**Parameters:**
- `obj` *(vectors[])*: List of vectors.

**Returns:** The longest vector.

***

### `Vec3.getLength(obj)`
**Description:** Computes the magnitude (length) of a vector.

**Parameters:**
- `obj` *(Vec3)*: The vector.

**Returns:** The length of the vector.

***
### `Vec3.sign(obj, result)`
**Description:** Returns the sign of each component of a vector.

**Parameters:**
- `obj` *(Vec3)*: The input vector.
- `result` *(Vec3, optional)*: Optional vector to store the result.

**Returns:** Sign of each component of a vector.

***
### `Vec3.abs(obj, result)`
**Description:** Returns the absolute values of a vector's components.

**Parameters:**
- `obj` *(Vec3)*: The input vector.
- `result` *(Vec3, optional)*: Optional vector to store the result.

**Returns:** Absolute vector.

***
### `Vec3.normalize(obj, result)`
**Description:** Returns the normalized (unit-length) version of a vector.

**Parameters:**
- `obj` *(Vec3)*: The vector to normalize.
- `result` *(Vec3, optional)*: Optional vector to store the result.

**Returns:** Normalized vector.


***
### `Vec3.distance(obj1, obj2)`
**Description:** Computes the Euclidean distance between two vectors.

**Parameters:**
- `obj1` *(Vec3)*: The first vector.
- `obj2` *(Vec3)*: The second vector.

**Returns:** The distance between the two vectors.


***
### `Vec3.equals(obj1, obj2, eps)`
**Description:** Checks if two vectors are approximately equal within a small tolerance.

**Parameters:**
- `obj1` *(Vec3)*: The first vector.
- `obj2` *(Vec3)*: The second vector.
- `eps` *(number, optional)*: The tolerance value. Defaults to 0.000001.

**Returns:** `true` if the vectors are equal within the tolerance, otherwise `false`.

***
### `Vec3.copy(obj, result)`
**Description:** Copies a vector.

**Parameters:**
- `obj` *(Vec3)*: The vector to copy.
- `result` *(Vec3, optional)*: Optional vector to store the result.

**Returns:** Copied vector.


## Vec4 functions

### `Vec4.get(obj, index)`
**Description:** Retrieves the `x`, `y`, `z` or `w` component of a vector based on the index.

**Parameters:**
- `obj` *(Vec4)*: The vector object.
- `index` *(Number)*: The index (0 = x, 1 = y, 2 = z, 3 = w).

**Returns:** The corresponding component value or `NaN` if the index is invalid.

***
### `Vec4.set(obj, index, val)`
**Description:** Sets the `x`, `y`, `z` or `w` component of a vector.

**Parameters:**
- `obj` *(Vec4)*: The vector object.
- `index` *(Number)*: The index (0 = x, 1 = y, 2 = z, 3 = w).
- `val` *(Number)*: The new value.

**Returns:** The modified vector.

***
### `Vec4.setAll(obj, x, y, z, w)`
**Description:** Sets all four components of the vector.

**Parameters:**
- `obj` *(Vec4)*: The vector to modify.
- `index` *(Number)*: The index (0 = x, 1 = y, 2 = z, 3 = w).
- `val` *(Number)*: The new value.

**Returns:** The modified vector.


***
### `Vec4.neg(obj, result)`
**Description:** Negates the components of a vector.

**Parameters:**
- `obj` *(Vec4)*: The input vector.
- `result` *(Vec4, optional)*: A vector to store the result. If omitted, a new vector is returned.

**Returns:** The negated vector.


***
### `Vec4.add(obj1, obj2, result)`
**Description:** Adds two vectors.

**Parameters:**
- `obj1` *(Vec4)*: The first vector.
- `obj2` *(Vec4)*: The second vector.
- `result` *(Vec4, optional)*: A vector to store the result. If omitted, a new vector is returned.

**Returns:** The resulting vector after addition.


***
### Vec4.sub(obj1, obj2, result)`
**Description:** Subtracts one vector from another.

**Parameters:**
- `obj1` *(Vec4)*: The first vector.
- `obj2` *(Vec4)*: The second vector.
- `result` *(Vec4, optional)*: A vector to store the result. If omitted, a new vector is returned.

**Returns:** The resulting vector after subtraction.


***
### `Vec4.mul(obj1, obj2, result)`
**Description:** Multiplies two vectors.

**Parameters:**
- `obj1` *(Vec4)*: The first vector.
- `obj2` *(Vec4)*: The second vector.
- `result` *(Vec4, optional)*: A vector to store the result. If omitted, a new vector is returned.

**Returns:** The resulting vector after multiplication.


***
### `Vec4.scale(obj, scalar, result)`
**Description:** Scales a vector by a scalar value.

**Parameters:**
- `obj` *(Vec4)*: The vector object.
- `scalar` *(number)*: The scaling factor.
- `result` *(Vec4, optional)*: A vector to store the result. If omitted, a new vector is returned.

**Returns:** The scaled vector.


***
### `Vec4.dot(obj1, obj2)`
**Description:** Computes the dot product of two vectors.

**Parameters:**
- `obj1` *(Vec4)*: The first vector.
- `obj2` *(Vec4)*: The second vector.

**Returns:** The dot product of the two vectors.


***
### `Vec4.div(obj1, obj2, result)`
**Description:** Divides one vector by another.

**Parameters:**
- `obj1` *(Vec4)*: The numerator vector.
- `obj2` *(Vec4)*: The denominator vector.
- `result` *(Vec4, optional)*: Optional vector to store the result.

**Returns:** Vector after division.


***
### `Vec4.swizzle(obj, index1, index2, index3, index4, result)`
**Description:** Retrieves selected components of a vector in a different order.

**Parameters:**
- `obj` *(Vec4)*: The source vector.
- `index1` *(number)*: Index of the first component.
- `index2` *(number)*: Index of the second component.
- `index3` *(number)*: Index of the third component.
- `index4` *(number)*: Index of the fourth component.
- `result` *(Vec4, optional)*: Optional vector to store the result.

**Returns:** Selected components of a vector in a different order.


***
### `Vec4.clamp(obj, lowerLimit, upperLimit, result)`
**Description:** Clamps a vector's components within a given range.

**Parameters:**
- `obj` *(Vec4)*: The vector to clamp.
- `lowerLimit` *(Vec4)*: The lower limit vector.
- `upperLimit` *(Vec4)*: The upper limit vector.
- `result` *(Vec4, optional)*: Optional vector to store the result.

**Returns:** Clamped vector.

***
### `Vec4.getLength(obj)`
**Description:** Computes the magnitude (length) of a vector.

**Parameters:**
- `obj` *(Vec4)*: The vector.

**Returns:** The length of the vector.


***
### `Vec4.abs(obj, result)`
**Description:** Returns the absolute values of a vector's components.

**Parameters:**
- `obj` *(Vec4)*: The input vector.
- `result` *(Vec4, optional)*: Optional vector to store the result.

**Returns:** Absolute vector.


***
### `Vec4.normalize(obj, result)`
**Description:** Returns the normalized (unit-length) version of a vector.

**Parameters:**
- `obj` *(Vec4)*: The vector to normalize.
- `result` *(Vec4, optional)*: Optional vector to store the result.

**Returns:** Normalized vector.


***
### `Vec4.distance(obj1, obj2)`
**Description:** Computes the Euclidean distance between two vectors.

**Parameters:**
- `obj1` *(Vec4)*: The first vector.
- `obj2` *(Vec4)*: The second vector.

**Returns:** The distance between the two vectors.


***
### `Vec4.equals(obj1, obj2, eps)`
**Description:** Checks if two vectors are approximately equal within a small tolerance.

**Parameters:**
- `obj1` *(Vec4)*: The first vector.
- `obj2` *(Vec4)*: The second vector.
- `eps` *(number, optional)*: The tolerance value. Defaults to 0.000001.

**Returns:** `true` if the vectors are equal within the tolerance, otherwise `false`.

***
### `Vec4.copy(obj, result)`
**Description:** Copies a vector.

**Parameters:**
- `obj` *(Vec4)*: The vector to copy.
- `result` *(Vec4, optional)*: Optional vector to store the result.

**Returns:** Copied vector.
