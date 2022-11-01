# Create  
`hutao_lib.vector(x, y, z)`  
Create a vector  
    
| Name | Type | Description |
| :----- |  :------ | :----- |
| x | number | x coordinate |
| y | number | y coordinate |
| z | number | Optional, so that if you don't fill this in, it will become a 2d vector |
    
Example:  
```lua
local new_vector = hutao_lib.vector(10, 10, 10)
```

# Other  
Can do a little simple math  
  
```lua
local new_vector = hutao_lib.vector(10, 10, 10)

local vector_add = new_vector + vector(10, 10, 10) -- return x = 20 y = 20 z = 20
local vector_sub = new_vector - vector(10, 10, 10) -- return x = 0 y = 0 z = 0
local vector_sub = new_vector / vector(10, 10, 10) -- return x = 1 y = 1 z = 1
local vector_sub = new_vector * vector(10, 10, 10) -- return x = 100 y = 100 z = 100

-- Compare if the same
local new_vector2 = hutao_lib.vector(10, 10, 10)
print(new_vector == new_vector2) -- return true

local new_vector_num = -new_vector

print(tostring(vector_sub)) -- return "( x = 20 y = 20 z = 20 )"

```
    
# :Get
`vector_c:get()`  
**Return Type:** `table (x: number, y: number, z: number)`  
Create vector values  
    
Example:  
```lua
local new_vector = hutao_lib.vector(10, 10, 10)
print(new_vector:get().x)
print(new_vector:get().y)
print(new_vector:get().z)
    
--But you can also just do this
print(new_vector.x)
print(new_vector.y)
print(new_vector.z)
```
    
# :Set
`vector_c:set(x, y, z)`  
Set vector value  
    
| Name | Type | Description |
| :----- |  :------ | :----- |
| x | number | x coordinate |
| y | number | y coordinate |
| z | number | Optional, so that if you don't fill this in, it will become a 2d vector |
    
Example:  
```lua
local new_vector = hutao_lib.vector(10, 10, 10)
new_vector:set(20, 20, 20)
```
    
# :to_screen  
`vector_c:set(x, y, z)`   
**Return Type:** `table (x: number, y: number, z: number)`  
Returns a vector containing the coordinates where the specified position vector appears on the screen.  

Example:  
```lua
local new_vector = hutao_lib.vector(10, 10, 10)
local vector_to_screen = new_vector:to_screen()
print(vector_to_screen.x)
print(vector_to_screen.y)
```
    
# :unpack  
`vector_c:unpack(x, y, z)`   
**Return Type:** `number, number, number`  
Returns the x, y, and z coordinates of the vector. Note that these fields can be accessed by indexing x, y, and z.  

Example:  
```lua
local new_vector = hutao_lib.vector(10, 10, 10)
local v_unpack_1, v_unpack_2, v_unpack_3 = new_vector:unpack()
print(v_unpack_1)
```
    
# :length    
`vector_c:length()`  
**Return Type:** `number`  
Returns the Euclidean length of the vector.  
    
# :length2d    
`vector_c:length2d()`  
**Return Type:** `number`  
Returns the length of the vector in two dimensions, without the Z axis.  

# :length2dsqr    
`vector_c:length2dsqr()`  
**Return Type:** `number`  
Returns the squared length of the vectors x and y value.  
    
# :lengthsqr    
`vector_c:lengthsqr()`  
**Return Type:** `number`  
Returns the squared length of the vector.  

# :normalize  
`vector_c:normalize()`  
**Return Type:** `number`  
Normalizes the vector and returns the length of the vector.  
  
# :normalize_no_len
`vector_c:normalize_no_len()`  
**Return Type:** `number`  
If the length is 0, then he returns the nil value  

# :normalized
`vector_c:normalized()`  
**Return Type:** `table (x: number, y: number, z: number)`  
Returns a vector with the same direction as the specified vector, but with a length of one.

# :dot
`vector_c:dot(other)`  
**Return Type:** `number`  
Returns the dot product of the two given vectors.
    
| Name | Type | Description |
| :----- |  :------ | :----- |
| other | vector_c | The vector to calculate the dot product with |

# :cross
`vector_c:cross(other)`  
**Return Type:** `number`  
Returns the cross product of two given vectors.  
    
| Name | Type | Description |  
| :----- |  :------ | :----- |  
| other | vector_c | The vector to calculate the cross product with |  

# :dist
`vector_c:dist(other)`: number  
Returns the Euclidean distance between the two given vectors.
    
| Name | Type | Description |  
| :----- |  :------ | :----- |  
| other | vector_c | The vector to get the distance to |  
    
# :is_zero  
`vector_c:is_zero(tolerance)`: number   
Returns whether the vector is zero  
    
| Name | Type | Description |  
| :----- |  :------ | :----- |  
| tolerance | number | tolerance value, can pass no arg if desired |   
    
# :clear()   
`vector_c:clear()`   
**Return Type:** `table (x: number, y: number, z: number)`    
Clear all your vectors to 0  
